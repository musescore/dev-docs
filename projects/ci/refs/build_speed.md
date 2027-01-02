# Build speed options

Catalog of ways to shorten CI builds and waits. Ordered from simple to complex.

Status: open catalog from the research in [ci-build-time.md](../research/ci-build-time.md). These options are unaccepted.

Difficulty is a 1–10 estimate of implementation and operating cost:

| Score | Meaning |
| --- | --- |
| 1–2 | Workflow, setting, or measurement. Little product-code change. |
| 3–4 | CI design change, or a contained build-system change. |
| 5–6 | New artifacts, machines, or selective rebuild logic. Needs owners and measurement. |
| 7–8 | Deep build-system or toolchain change across platforms. |
| 9–10 | Architecture change of the applications. |

Effect is also an estimate. Two different numbers matter:

- **Wait.** Wall-clock time until the slowest required pull-request job finishes.
- **Load.** How many runners a pull request occupies, and how often a revision is rebuilt.

Baseline for MuseScore Studio, one successful pull request on 28 December 2026: Windows x64 about 61 min, unit tests about 43 min, macOS universal about 28 min, Linux x64 about 16 min, visual tests about 16 min. The wait is the slowest job. Dropping a job that already finishes earlier than Windows x64 frees runners and leaves that wait in place.

Audacity pull requests also build three macOS architectures: universal, ARM64, and x86_64.

## Options

| Difficulty | Option | Estimated effect | Notes |
| --- | --- | --- | --- |
| 1 | Collect job-duration and ccache hit/miss statistics | No direct speedup. Shows which job is the real wait and whether the cache is warm. | Asked for in the discussion. Needed before choosing machines or dropping jobs. |
| 1 | Buy NN GB of GitHub Actions cache | No compile speedup by itself. Stops eviction of Qt and ccache once the repository is over 10 GB. | On 29 December 2026 MuseScore Studio was at 10.5 GB of the default 10 GB, and Audacity at 9.77 GB. NN is unmeasured. Usage above 10 GB is $0.07 per GB-month. Do this together with the Qt cache fix and a larger ccache `max_size`. |
| 2 | Fix Qt caching so pull requests restore one cache per platform from the default branch | Frees several GB of the repository cache. On 29 December 2026 MuseScore Studio held 20 pull-request Qt copies, about 6.5 GB together. Jobs also skip a fresh Qt install after a miss. | `install-qt-action` keys the cache on `os.release()`, so a runner kernel change misses. Pull requests then save a private copy. The hourly cleanup deletes only `-ccache-` keys. |
| 2 | Raise ccache `max_size` from 1G to NN GB | A warm rebuild can keep more objects, including a second variant after a wide header change. Current snapshots are already about 0.5–0.9 GB compressed. | `setup_ccache_config.sh` still writes `max_size = 1G`. ccache's default is 5GiB. NN is unmeasured. Needs the Qt fix and a larger GitHub cache limit so the extra objects stay. |
| 2 | Skip heavy jobs when only translations, documentation, or similar non-code files change | Those pull requests drop from a ~61 min wait to the light checks, about 4 min. Load falls by the whole build set. | Current `pull_request` triggers have no path filter. Translation pull requests already queue the full set. |
| 2 | Skip visual tests when `engraving` did not change | Saves about 16 min and one Linux runner on those pull requests. MuseScore Studio wait stays on Windows x64 unless that job also moves. | Visual tests run on every pull request today. |
| 2 | On Audacity pull requests, build one macOS architecture | Frees two of the three `xcode-27` jobs. Helps the macOS queue. Wait falls only when macOS is the slowest Audacity job. | Dmitry suggested dropping x86 and universal for pull requests. Nightly can keep the full set. |
| 2 | On MuseScore Studio pull requests, build only one macOS architecture | Shortens the macOS job. On 21–25 December 2026 that job averaged 39.3 min, and the Build step averaged 34.6 min. An arm64-only MuseScore Studio time is unmeasured. Muse Framework package builds took 16.4 min universal and 7.1 min for one architecture. Wait falls only when macOS is the slowest job. | Pull requests currently run one `macos_universal` job with `CMAKE_OSX_ARCHITECTURES="arm64;x86_64"`. Nightly and release can keep the universal package. A pull-request package would then run on the remaining architecture. Job times: [mss_pr_job_times.md](mss_pr_job_times.md). |
| 2 | Produce packages for manual testing only on request | Small compile saving if the job still builds and only packaging is skipped. Larger if the platform job itself becomes on-demand. | Igor: about half of pull requests are technical and are not tested by hand. Linux Testflow still needs a package. |
| 3 | Drop Linux ARM64 and Windows ARM64 from every pull request | Frees two runners per MuseScore Studio pull request. Wait stays about 61 min, because Windows x64 is longer than Windows ARM64 at about 31 min. | Jobs run in parallel. The gain is capacity and queue time. |
| 3 | Require approval before heavy jobs on contributor fork pull requests | Unreviewed fork revisions stop occupying the build set. First-time Muse Framework pull requests already wait in `action_required`. | GitHub setting, plus a project rule if every external contributor should wait. MuseScore Studio fork [PR 36249](https://github.com/musescore/MuseScore/pull/36249) ran the full set. |
| 3 | Start heavy jobs only after Codestyle, Submodules, and CodeRabbit | A revision that fails style or review no longer spends 40–60 min of build time. The first accepted revision waits a few extra minutes for the light checks. | Codestyle on one MuseScore Studio pull request took about 4 min. CodeRabbit currently runs in parallel with the builds. |
| 3 | Repair ccache: separate keys, MSVC `/Z7`, debug info only when symbols are uploaded | Warm rebuild after a one-file change can fall sharply. Audacity measurement: Linux x64 41.7 → 2.5 min, Windows x64 49.0 → 6.8 min. A change in a wide header still misses. | MuseScore Studio already drops debug info on pull requests. Audacity [PR 13165](https://github.com/audacity/audacity/pull/13165) is open. MuseScore Studio pull-request jobs restore the cache and do not save it. Raising `max_size` is listed above as its own step. |
| 3 | On Linux pull requests, compile with Clang instead of GCC | Can shorten Linux compile jobs, including unit tests. On 21–25 December 2026 unit tests averaged 40.0 min and Linux x64 averaged 29.5 min. The Clang gain on current CI is unmeasured. Wait falls when unit tests are the slowest job. | Igor builds locally with Clang and finds it faster. Linux CI still defaults to GCC 14. `setup.sh` already accepts `--compiler clang`. Visual tests used Clang after [PR 21855](https://github.com/musescore/MuseScore/pull/21855) and returned to GCC in [d703fd1](https://github.com/musescore/MuseScore/commit/d703fd1d2fe060fbe2daa568b39c3a28b4eb5267). The rollback reason is unknown. A compiler change starts those jobs from a cold ccache. Nightly can stay on GCC. |
| 3 | Stop building Muse Framework unit tests inside MuseScore Studio and Audacity | Shortens the unit-test job by the framework-test share of the ~36 min build. That share is still unmeasured. | Framework tests already run in the framework repository. Application unit-test builds currently turn `MUSE_ENABLE_UNIT_TESTS` on. |
| 3 | Use larger GitHub-hosted runners | Wall-clock falls if the job is CPU-bound. Needs a paid plan. Quotas can still run out. | Anton: a typical personal machine builds much faster than the hosted runners. On XTZ the macOS quota vanished quickly. |
| 4 | Start heavy jobs only on an explicit `/build` | Load falls to the pull requests someone chooses to build. Wait becomes review time plus one build. Translation and draft revisions can skip the compile. | Muse Framework already dispatches Audacity and MuseScore Studio builds this way. Unit tests on Muse Framework still start automatically. |
| 4 | Build macOS on pull requests only on request | Frees scarce macOS runners. MuseScore Studio wait stays on Windows x64. Audacity wait falls when its three macOS jobs are the bottleneck. | Anton: 2027 goals include automatic checks at a higher level, so dropping macOS entirely is a product decision. |
| 4 | Deliver a ccache snapshot for each Muse Framework commit through a release or package | Pull requests keep a warm cache after a framework header change, including before the next nightly save. | Dmitry's proposal. Needs a store, a key, and a size budget. The default GitHub cache is 10 GB per repository. |
| 5 | Download a prebuilt Muse Framework in application CI | Audacity one-run measurement: Linux x86_64 −18.8 min, Windows x86_64 −23.7 min. ARM savings were smaller. MuseScore Studio is unmeasured. | Local builds should still compile the submodule from source. Packages were about 300–380 MB compressed. macOS was not measured. |
| 5 | Move the longest job to a self-hosted runner, then the next longest | Job time falls if the machine is faster than the hosted runner. One Mac leaves the MuseScore Studio wait on Windows x64 and unit tests. | Needs count, size, admin, incident owner, and disk. Mac mini experience elsewhere: admins own the machine; incident reaction time is currently unknown. |
| 5 | Turn on shared libraries for the Debug unit-test build | Shortens the link step of the ~43 min unit-test job. Compile time stays. The link share is unmeasured. | `MUSE_COMPILE_USE_SHARED_LIBS_IN_DEBUG` already exists and is off. Linux unit tests currently compile with GCC, so the switch can apply there. |
| 5 | Refresh the PCH list and cut wide includes with forward declarations | Helps cold compiles and the blast radius of a header change. Size of the gain is unmeasured. The last include-count pass was 3–4 years ago. | Forward declarations are already a coding-guideline rule. Unity and PCH are already on. |
| 6 | Run a self-hosted pool with a large local ccache | Repeated pull-request builds after review can stay warm. Dmitry guessed about three machines and about 200 GB of cache. | Persistent disk keeps objects across jobs. Hosted pull-request jobs restore a snapshot and do not write it back. Administration and incidents become project work. |
| 6 | Build and run unit tests only for modules that changed | Unit-test time falls toward the changed modules and their dependents. A change in a widely used module still builds a large set. | Needs a module dependency map and a rule for shared headers. |
| 7 | Cache built modules of the whole application | Unchanged modules download as libraries. A public-header change still rebuilds every dependent module. | Same idea as prebuilt Muse Framework, applied to every module. Needs a reuse key, storage, and a local from-source mode. |
| 7 | Compile one build across several runners | One job can finish sooner if it is CPU-bound. Network can become the limit. Unmeasured. | Igor asked whether the limit is CPU or network, and about borrowing runners past 20. |
| 7 | Use shared libraries for package builds | Shortens the link of Linux, macOS, and Windows jobs. Compile time stays. Earlier trial pitfalls still need to be written down. | Current package builds are static. `BUILD_SHARED_LIBS` is off. |
| 8 | Move the C++ code to C++ modules | Compile speed can rise. Anton does not treat this as a silver bullet. Apple Clang and CMake limits were raised; LLVM Clang on macOS is untried here. | `CMAKE_CXX_SCAN_FOR_MODULES` is already off in the MuseScore Studio tree, with a comment about future C++20 modules. |
| 9 | Version modules and let them talk through commands | Half the modules can go years without a change and still be rebuilt today. Command-only traffic would make skipping those modules safer. | Needs architecture work. The command project is already moving module traffic toward commands. |
| 9 | Split View / ViewModel from Domain / Service | Each module can rebuild as two smaller parts. The gain depends on how often each part changes. | Igor tied this to MCP and to MuseScore Studio as an engine. |
| 10 | Write product features as JS/TS/QML or HTML extensions | A feature pull request can skip a C++ application rebuild. Platform and engine changes still compile. | Applications become platforms for extensions. Igor used this shape in an earlier C++/Qt project. |

## Already in place

These already reduce work. They are listed as completed items.

| Item | Effect already taken |
| --- | --- |
| Unity builds and precompiled headers | On by default. Unity batch size 12. |
| MuseScore Studio pull requests drop debug info when symbols are not uploaded | Cold Linux x64 fell from 38.8 min to 32.1 min after [PR 36189](https://github.com/musescore/MuseScore/pull/36189). Windows pull requests also set `--debug_info OFF` when symbols are not uploaded. |
| Pull-request jobs restore ccache and do not save it | Avoids filling the 10 GB repository cache with pull-request snapshots. |
| Wasm is off for pull requests | One heavy job is already on-demand. |
| Windows portable is skipped on pull requests | One Windows job is already off the pull-request set. |
| Concurrency cancels an older run of the same pull request | A new push stops the previous set. Cancellation takes time; one Windows run was cancelled after 11 min. |

## Dropped in the discussion

| Item | Reason recorded |
| --- | --- |
| Rewrite in another language | Mentioned and dropped. Igor has heard that Rust builds take longer than C++. |
| Attach personal machines as runners | Dmitry offered. Igor declined. |

## How to read combinations

Load cuts and wait cuts add in different ways. Skipping ARM jobs, visual tests, or macOS reduces load. Building one macOS architecture shortens that job and frees the Mac runner sooner. The MuseScore Studio wait moves only when Windows x64 or the unit-test job gets shorter, or when those jobs start later and the developer is waiting on something else.

A warm ccache, a prebuilt framework, and a faster machine all shorten the same compile. Doing all three overlaps, so the savings add only in part.

The Qt cache fix, a larger GitHub cache limit, and a larger ccache `max_size` also belong together. The Qt fix frees room. The bought gigabytes keep that room. The larger `max_size` uses it.

Starting builds later, or only on `/build`, reduces wasted rebuilds. The remaining compile keeps its current duration.

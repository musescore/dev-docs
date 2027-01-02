# CI build time

Status: open. This note records a discussion. It is not an accepted decision.

Date: 28–31 December 2026

Participants: Igor Korsukov, Anton Shpakovskiy, Dmitry Makarenko. Elnur Ismailzada was in the channel. Igor later asked Alexandr Popov about a self-hosted Mac mini in another project.

Related:

- [MSS workflows](../refs/mss_workflows.md)
- [Build speed options](../refs/build_speed.md)
- [ADR 00001 Core Architecture: Modularity](../../../adr/00001-CoreArch-Modularity.md)
- [ADR 00004 Core Architecture: MVVM](../../../adr/00004-CoreArch-MVVM.md)
- [ADR 00102 Extensions: Adding support for native code plugins](../../../adr/00102-Extensions-Adding-support-for-native-code-plugins.md)
- [Code guidelines, includes](../../../CodeGuidelines.md#includes)
- [Audacity PR 13165, CI: make ccache hit on PR builds](https://github.com/audacity/audacity/pull/13165)
- [MuseScore PR 36189, CI: build without debug info on Linux and macOS when not uploading symbols](https://github.com/musescore/MuseScore/pull/36189)
- [Muse Framework `/build` dispatch](https://github.com/musescore/muse_framework/blob/main/.github/workflows/pr_dispatch.yml)
- [ccache manual](https://ccache.dev/manual/latest.html)
- [GitHub Actions dependency caching](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching)
- [MuseScore Studio Actions caches](https://github.com/musescore/MuseScore/actions/caches)
- [install-qt-action cache key](https://github.com/jurplel/install-qt-action/blob/v4/action/src/main.ts)
- [MuseScore Studio pull-request job times](../refs/mss_pr_job_times.md)
- [MuseScore PR 21855, vtest change compiler to clang](https://github.com/musescore/MuseScore/pull/21855)
- [Commit d703fd1, fixed build vtests on CI](https://github.com/musescore/MuseScore/commit/d703fd1d2fe060fbe2daa568b39c3a28b4eb5267)
- [Managing GitHub Actions settings for a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository)

## Question

With agent-assisted development, CI build time is becoming the bottleneck, at least in MuseScore Studio. An agent can finish a task in 5–10 minutes. CI then takes 40–50 minutes, and the developer waits.

The gap will grow. Agents can add many unit tests, and those tests also have to be built.

How should this be solved?

Igor opened with a first list of ideas:

- Try C++ modules. They are said to give a good build-speed gain.
- Build packages for manual testing only on request. About half of pull requests are technical and are not tested by hand.
- Stop building every platform on every pull request, for example Windows ARM and Linux ARM. Those jobs run in parallel, but they occupy available workers.
- Stop rebuilding Muse Framework. A prebuilt copy should exist somewhere, because each framework build already saves itself somewhere.
- Skip visual tests when the `engraving` module did not change.
- Skip building and running unit tests for modules that did not change.

## Current CI shape

CI is GitHub Actions. Muse Framework is the `muse` submodule of both MuseScore Studio and Audacity, and every application build currently compiles that submodule from source.

A MuseScore Studio pull request starts, among other checks:

| Workflow | What it builds | Runner |
| --- | --- | --- |
| Build: Linux | AppImage, x86_64 and ARM64 | `ubuntu-24.04`, `ubuntu-24.04-arm` |
| Build: macOS | Universal app | `xcode-27` |
| Build: Windows | x64 and ARM64 installers. Portable is skipped on pull requests. | `windows-2025`, `windows-11-arm` |
| Build: Without Qt | Configuration without Qt | `ubuntu-24.04` |
| Check: Unit Tests | Debug unit tests, then run them | `ubuntu-24.04` |
| Check: Visual Tests | Current and reference revisions, then PNG compare | `ubuntu-24.04` |

Visual tests always run on a pull request. There is no path filter for `engraving`. The same `pull_request` trigger, with no path filter, starts Linux, macOS, Windows, Without Qt, unit tests, and visual tests together with the light checks.

Unit tests are a separate Linux Debug job. They exist so AddressSanitizer can run and so asserts fire. The assert is a project macro.

ccache is restored on pull-request jobs. Pull-request jobs do not save ccache. Only non-pull-request runs save it, and symbol-upload builds also skip the save. The shared ccache config sets `max_size = 1G`. An hourly cleanup keeps the newest ccache entry per ref and cache type, and deletes caches of closed pull requests.

Unity builds and precompiled headers are on by default. The unity batch size is 12. The PCH holds frequently used standard and Qt headers, collected earlier with an include-count tool. The PCH file says to keep that list to the most common includes.

Audacity pull requests build with the pinned Muse Framework commit. Audacity nightly builds check out Muse Framework `main`, so framework breakage shows up as early as possible. MuseScore Studio pull requests and nightlies use the pinned submodule unless a caller overrides `framework_ref`.

Public-repository GitHub-hosted runners for the labels used here are 4 CPU / 16 GB on Linux and Windows, and 3-core M1 / 7 GB on `xcode-27`. Standard macOS concurrency is 5 jobs on Free, Team, and Pro plans. The default GitHub Actions cache limit is 10 GB per repository. On 29 December 2026 MuseScore Studio was at 10.5 GB of that limit, and Audacity was at 9.77 GB.

## What a recent MuseScore Studio pull request actually waited for

These times are from one successful pull request on 28 December 2026, [Fix Jianpu octave dots](https://github.com/musescore/MuseScore/actions?query=branch%3Ajianpu-octave-dot-B). They are wall-clock job times from a single run.

| Job | Build step | Job duration |
| --- | --- | --- |
| Windows x64 | 58.0 min | 60.9 min |
| Unit tests | 36.1 min build, 5.2 min run | 43.1 min |
| Windows ARM64 | 27.2 min | 31.1 min |
| macOS universal | 22.9 min | 27.5 min |
| Linux x64 | 13.3 min | 15.9 min, then Testflow |
| Linux ARM64 | 10.6 min | 14.0 min |
| Visual tests | two builds | 15.7 min |
| Without Qt | — | 9.7 min |

The pull-request wait is the slowest job, here Windows x64 at about 61 minutes. Unit tests are the next longest job. Linux is already much shorter than the 40–50 minute figure from the discussion, after the recent debug-info and cache-size work on Linux. Windows x64 and the unit-test job remain the critical path.

Igor's figures from the discussion, taken from unit-test builds and a screenshot of one run:

- Unit-test build about 43 minutes, test run about 7 minutes. Building and running unit tests is already the longest action he was looking at.
- Muse Framework itself is about 20 minutes on Linux, a bit less after subtracting the tests, and longer on the other platforms.
- One MuseScore Studio build directory is about 16 GB. That figure is the build tree.

Those screenshots were not in the saved conversation. The job times above are the independent check.

## Why ccache is a weak bet

Igor does not want to stake the plan on ccache.

The cache is easy to invalidate:

- A change in a widely included header rebuilds the project. Examples named in the discussion: `ret.h`, `TranslatableString`, `ioc.h`, `asyncable.h`. Dmitry said a dozen such headers exist. Anton first looked at proxy headers that had not changed for months; Dmitry pointed at the real `framework/global/modularity/ioc.h`.
- Unity builds rebuild a unity translation unit when a file is added or removed, and that invalidates the cache for the whole unity group.
- Precompiled headers have the same kind of blast radius when a header inside the PCH changes.
- On Audacity, Windows hits were zero because of `/Zi`. The three macOS jobs shared one cache key and overwrote each other. Debug info filled the 1 GB ccache and the 10 GB repository cache, so master entries were evicted and pull requests started cold.

Dmitry described the pull-request loop that follows from eviction:

1. Open a pull request. The first build runs.
2. CodeRabbit reports something.
3. The fix starts a new build, and the cache is already gone.
4. Repeat.

Anton is less sure that ccache has been exhausted. His open Audacity pull request [13165](https://github.com/audacity/audacity/pull/13165) stops pull-request cache saves, puts the macOS architecture in the cache key, switches MSVC to `/Z7` when ccache is used, drops debug info when symbols are not uploaded, and raises the unit-test ccache limit to 3 GB. His measurements on that pull request, one file changed, warm cache:

| Job | Before | Warm, 1 file changed |
| --- | --- | --- |
| Linux x64 | 41.7 min | 2.5 min |
| Windows x64 | 49.0 min | 6.8 min |
| Unit tests | 59.3 min | pending at the time of the PR |

MuseScore Studio already has the matching debug-info change on Linux and macOS in [PR 36189](https://github.com/musescore/MuseScore/pull/36189), merged 23 December 2026. Cold Linux x64 fell from 38.8 min to 32.1 min, and the saved Linux cache from about 763 MB to 94 MB. macOS CI builds Release, so the RelWithDebInfo flag change does not affect the macOS compile.

Dmitry suggested using releases or packages to deliver a cache for every Muse Framework commit, because nightly-only cache updates still miss pull requests whenever a base framework header changes. He also asked for cache hit/miss statistics. Igor asked for the same.

Header-change frequency is mixed. `asyncable.h` last changed in May 2026. `ioc.h` changed several times in February–March 2026 and again in May 2026. `ret.h` changed on 24 December 2026. A header that is quiet for months can still force a full rebuild on the day it changes.

## Sharing one ccache across pull requests

On 29 December 2026 Igor asked how to keep a shared cache intact when different pull requests build on the same cache.

Dmitry's position: on one runner, caches from different runs do not interfere. ccache indexes by compilation settings and similar inputs, roughly a hash of the source plus a hash of the compile keys. Matching hashes reuse the cache. He measured one build cache at 570 MB, and said a configured maximum of 100 GB would be enough for everyone. A later build with the original `ret.h` would sit beside the object compiled from the changed `ret.h`. ccache, in his view, stores compilation results by content hash and does not key on the file path.

Igor's concern: switching pull requests with git changes the source tree, so the cache will be invalidated. He proposed a local check: switch to another branch that changes a common header, and rebuild. His scenario:

1. He changes `ret.h` and builds. The cache now holds objects for his modified `ret.h`.
2. Someone else builds a branch that still has the old `ret.h`, because Igor's change is not merged yet.
3. That build misses heavily, takes a long time, and wipes Igor's cache.
4. Igor rebuilds his branch and gets a full miss again.

Igor doubted that ccache keeps several versions of the same object files. He thought `max_size` decides whether there is an object for each source file, and that keeping several versions would need a cache per user, or simply a separate build directory. He asked to confirm whether ccache stores several object versions, how many, and what that depends on. If it does, the current CI cache size might simply need to grow.

By the end of the exchange they agreed on the input that ccache hashes: the compiler is given the preprocessed `.cpp` content, and a change in a common header such as `ret.h` changes that content. Igor still wanted the multi-version question checked.

### What ccache actually stores

The [ccache manual](https://ccache.dev/manual/latest.html) answers the open question from that thread.

ccache looks up a compilation result by a content hash. A git branch switch invalidates the translation units whose hashed inputs changed. Unchanged files still hit.

There are two lookup modes:

- Direct mode hashes the source file and compiler options, then checks a manifest of include-file paths and hashes. The manifest can hold references to compilation results from earlier builds that matched the same source and options, with different include hashes.
- Preprocessor mode hashes the preprocessor output from `cc -E`, plus compiler options that are not already reflected in that output.

In both modes, a changed `ret.h` produces a different hash for every translation unit that includes it. The new object is stored under the new hash. The object compiled from the old `ret.h` stays in the cache under the old hash. The two versions sit side by side, each under its own hash.

`max_size` is a disk budget for the whole cache directory. The default is 5GiB. When a store pushes the cache over `max_size` or `max_files`, ccache deletes entries in approximate least-recently-used order. Hits refresh the timestamp of the files they read. A large enough cache can keep both the master objects and the objects from active pull requests. A small cache fills with the latest miss-heavy build and then evicts the older variant, which is Igor's wipe scenario.

Current CI sets `max_size = 1G` in `muse/buildscripts/ci/tools/setup_ccache_config.sh`. After the debug-info change, [PR 36189](https://github.com/musescore/MuseScore/pull/36189) reported the saved Linux cache falling from about 763 MB to 94 MB. On 29 December 2026 the stored MuseScore Studio `main` snapshots were larger: Linux x64 930 MB, Linux ARM64 920 MB, Windows x64 890 MB, unit tests 830 MB, macOS 500 MB. Those GitHub sizes are the compressed archives. `max_size` is the ccache directory budget. Before save, the workflow runs `ccache --recompress 10`. The unit-test Debug cache is close to that budget: Anton's Audacity measurements put a warm unit-test cache at 805 MB. Dmitry's 570 MB figure is one build cache from this follow-up. A 100 GB local cache on a self-hosted runner is a different budget from the GitHub Actions cache that hosted jobs restore.

GitHub-hosted pull-request jobs restore a snapshot and do not write it back. A persistent self-hosted runner can keep one local ccache directory across jobs. That is the setup this follow-up is about. Concurrent jobs on the same directory are supported by ccache; the remaining limit is disk size and eviction.

The local check Igor proposed still stands: build with a changed common header, switch to a branch with the original header, rebuild, then switch back. `ccache -sv` before and after each build shows hits, misses, and cache size.

## How to increase ccache size on current CI

Open question: how can the current GitHub-hosted CI keep a larger ccache?

Two different limits sit on top of each other.

The first is ccache `max_size`. Every job that calls `setup_ccache_config.sh` writes `max_size = 1G` into `.ccache/ccache.conf`. That script lives in Muse Framework and is shared by MuseScore Studio, Audacity, and Muse Framework. Raising this number lets one job keep more objects, including a second variant after a wide header change. A pull-request job can use that extra room on the runner disk even when it does not save the cache. The next pull request still starts from the snapshot saved on the default branch. ccache's own default is 5GiB. The suffix `G` in the current config uses ccache's default unit, which is GiB.

The second is the GitHub Actions cache for the whole repository. Hosted jobs restore and save `.ccache` through `actions/cache`. The default repository limit is 10 GB for the sum of every cache entry, including Qt install caches. GitHub measures that storage in binary gigabytes. `actions/cache` stores a compressed archive, and the listed size is that archive. When the repository is over the limit, GitHub saves the new entry and evicts caches in order of last access until the total is under the limit. Caches that have not been accessed in over 7 days are also removed.

On 29 December 2026 the live totals were:

| Repository | Caches listed | Size shown by GitHub |
| --- | --- | --- |
| [musescore/MuseScore](https://github.com/musescore/MuseScore/actions/caches) | 26 | 10.5 GB of 10 GB |
| [audacity/audacity](https://github.com/audacity/audacity/actions/caches) | 23 | 9.77 GB of 10 GB |
| [musescore/muse_framework](https://github.com/musescore/muse_framework/actions/caches) | 155 | 5.06 GB |

On MuseScore Studio the 26 entries were two kinds of archive. Five were ccache snapshots on `main`: Linux x64, Linux ARM64, Windows x64, unit tests, and macOS, about 4.0 GB together. The other 21 were Qt install caches, about 6.5 GB together. Those Qt entries are the downloaded Qt 6.11.2 tree. Build jobs call `jurplel/install-qt-action@v4` with `cache: true`, so the next job can restore Qt instead of downloading it again.

Of those 21 Qt entries, 20 were scoped to a pull request. GitHub stores a cache with a git ref. A `pull_request` run writes the cache to `refs/pull/<number>/merge`. Only a later run of that same pull request can restore it. `main` and other pull requests cannot. A pull request that misses a matching Qt cache therefore saves its own copy, and that copy still counts toward the 10 GB repository limit.

The 20 pull-request Qt copies belonged to [PR 36265](https://github.com/musescore/MuseScore/pull/36265), [PR 36266](https://github.com/musescore/MuseScore/pull/36266), [PR 36267](https://github.com/musescore/MuseScore/pull/36267), [PR 36268](https://github.com/musescore/MuseScore/pull/36268), and [PR 36269](https://github.com/musescore/MuseScore/pull/36269). Pull requests 36267, 36268, and 36269 each kept separate copies for Linux x64, Linux ARM64, macOS, Windows x64, and Windows ARM64. Linux x64 was split again by runner image: `azure` and `aws`. One Qt copy was about 290–380 MB. Twenty such copies take several gigabytes of the same budget that a larger ccache would need.

The only Qt cache left on `main` was a Linux x64 install. Its key had no extra modules and a different runner image string from the pull-request build keys. Build jobs request `qt5compat qtnetworkauth qtshadertools qtwebsockets`. Translation workflows install Qt with `cache: true` and without those modules. Qt caches for macOS, Windows, and Linux ARM64 were absent from `main`. Visual-test and Windows ARM64 ccache entries were also absent.

The hourly cleanup keeps the newest ccache entry per ref and cache type, and deletes caches of closed pull requests. It skips every key that does not contain `-ccache-`, so the pull-request Qt copies stay until GitHub evicts them.

Audacity still stores pull-request ccache snapshots. Its Windows ccache entries were 10–12 KB, which matches the earlier `/Zi` miss. Muse Framework was under the 10 GB limit. Many of its listed ccache entries were about 15 KB.

Raising only `max_size` on MuseScore Studio or Audacity therefore fills each saved snapshot toward the new cap, and the repository limit then evicts other entries sooner. The two knobs that decide how large the hosted ccache can stay are:

1. `max_size` in `setup_ccache_config.sh`, for the jobs whose stored cache is already near 1 GB.
2. The repository cache size eviction limit in Settings → Actions → General → Cache settings. GitHub documents this as an opt-in setting for accounts with a payment method, Pro, Team, or Enterprise Cloud. Usage above 10 GB is billed. The published cache-storage price is $0.07 per GB-month. GitHub's own examples put 50 GB at $2.80 per month if fully used, and 200 GB at $13.30. Organization and enterprise policies can cap the repository value. The current limit configured for these repositories was not read for this note.

Other ways to free room inside the current 10 GB:

- Keep pull-request jobs from saving ccache. MuseScore Studio already does this. Audacity still saves ccache on pull requests.
- Keep one Qt cache per platform on the default branch, and stop pull requests from writing extra Qt copies.
- Store ccache outside GitHub Actions cache, for example as a release artifact keyed to a commit, which is Dmitry's earlier proposal.
- Move the cache onto a persistent self-hosted disk, where `max_size` is a local disk budget.

The remaining measurement is the `ccache -sv` size after a full nightly, compared with the compressed GitHub snapshot, and a hit/miss check after raising `max_size` while the repository limit stays at 10 GB.

### Qt cache misses on pull requests

`install-qt-action` builds its cache key from the host, `os.release()`, target, architecture, Qt version, install directory, installer versions, and modules. On Linux, `os.release()` is the runner kernel string. The keys stored on 29 December 2026 included `7.0.0-1020-azure` and `7.0.0-1018-aws` for Linux x64, `10.0.26100` and `10.0.26200` for Windows, and `27.0.0` for macOS. The restore call uses that exact key. A runner image update therefore misses the previous Qt cache.

On a miss, the action installs Qt and saves a new cache in the same `Install Qt` step. A pull-request run writes that cache to `refs/pull/<number>/merge`. The first Linux jobs of [PR 36269](https://github.com/musescore/MuseScore/pull/36269) finished `Install Qt` at 17:12:40 UTC for ARM64 and 17:15:25 UTC for x64. Those timestamps match the created times of the new pull-request Qt caches. The same pattern produced the 20 pull-request Qt copies listed above. All five of those pull requests came from forks.

The nightly [Build: All run 52438593647](https://github.com/musescore/MuseScore/actions/runs/52438593647) on `main` finished successfully at about 03:08 UTC the same day and saved ccache. By the evening, `main` still had no Qt cache for the build-job keys. The only remaining `main` Qt cache was the translation install on `ubuntu-slim`, whose key uses a different `os.release()` and no extra modules. Whether the nightly restored a build Qt cache, saved one, and later lost it to eviction was not confirmed from the job logs.

The hourly cleanup does not delete Qt keys. Pull-request Qt copies stay until GitHub evicts them. While the repository is over 10 GB, those copies occupy the budget that `main` Qt caches and ccache snapshots need.

### What looks needed

Later on 29 December 2026 the working conclusion for this cache-size question was three steps. They are still unaccepted.

1. Fix the Qt cache bug. Pull requests should restore one Qt cache per platform and runner image from `main`. They should stop writing a private Qt copy for every open pull request. The cleanup should also drop Qt caches of closed pull requests. The exact-key match on `os.release()` needs a check: a kernel bump currently creates a new key and a new 300 MB archive.
2. Buy NN GB of GitHub Actions cache. The default 10 GB is already full on MuseScore Studio and nearly full on Audacity. NN is still unmeasured. It has to cover one Qt cache per platform on the default branch, the ccache snapshots after `max_size` is raised, and a margin so GitHub does not evict them. Usage above 10 GB is billed at $0.07 per GB-month.
3. Raise ccache `max_size` from 1G to NN GB. The current stored snapshots are already about 0.5–0.9 GB compressed, close to the 1G directory budget. ccache's own default is 5GiB. The new value is still unmeasured. Raising it before the Qt copies are cleaned up, and before the repository limit is raised, fills the 10 GB budget sooner.

These three steps work as one change. The larger `max_size` needs free room in the repository cache. Until the Qt copies are gone, extra repository cache is taken by those copies.

## Prebuilt Muse Framework

Igor's preferred large-chunk approach is to treat Muse Framework like the other dependencies:

1. Muse Framework changes.
2. CI builds it and, after merge, publishes it, for example as a release.
3. Application CI downloads the prebuilt framework.
4. The application build no longer compiles the framework.

That is the same pattern already used for third-party dependencies. Igor previously used Conan for this. Audacity had Conan and dropped it, because it was another system to administer. GitHub itself can host the artifacts.

Dmitry asked how much time that would save, and then ran an informal experiment on 28 December 2026. He said the measurement was unscientific and would need several runs. The public runs are:

- Framework packages: [kryksyh/muse_framework run 52301406332](https://github.com/kryksyh/muse_framework/actions/runs/52301406332), published as [release audacity-d9586fd6b1ef-52301406332](https://github.com/kryksyh/muse_framework/releases/tag/audacity-d9586fd6b1ef-52301406332)
- Audacity baseline, framework from source: branch `ci/muse-source-baseline`
- Audacity with prebuilt framework: branch `ci/prebuilt-muse`

The framework package build used RelWithDebInfo and ccache disabled. Build-step times for the packages:

| Target | Framework package build |
| --- | --- |
| Linux x86_64 | 8.1 min |
| Linux aarch64 | 8.2 min |
| macOS x86_64 | 7.1 min |
| macOS universal | 16.4 min |
| Windows x86_64 | 16.6 min |
| Windows aarch64 | 16.8 min |
| macOS ARM64 | runner not acquired; the published ARM64 package was sliced from the universal build |

Audacity application build-step times, one run each:

| Job | Framework from source | Prebuilt framework | Saved |
| --- | --- | --- | --- |
| Linux x86_64 | 45.8 min | 27.0 min | 18.8 min |
| Linux aarch64 | 31.9 min | 26.2 min | 5.7 min |
| Windows x86_64 | 42.3 min | 18.6 min | 23.7 min |
| Windows aarch64 | 36.2 min | 27.4 min | 8.8 min |
| macOS | failed, no runner | failed, no runner | — |

On Linux x86_64 and Windows x86_64 the saving is close to Igor's 20-minute estimate. ARM savings were smaller in this single run. macOS ARM tests were missing because GitHub did not give a runner for two hours.

The published Linux packages are about 300 MB compressed. Windows packages are about 320–330 MB. macOS universal is about 380 MB.

Dmitry's constraint: CI builds and local work have to split. Local builds should stay as they are, so a developer can still edit and rebuild the framework and the application without extra steps. Anton described the same split from earlier work: a heavy library published as a versioned artifact, plus a development mode that clones the library beside the application.

Anton offered to repeat the measurement. On 29 December he had not yet done the multi-run version. Dmitry then started a macOS build on a private runner: [kryksyh/audacity run 52483953415](https://github.com/kryksyh/audacity/actions/runs/52483953415), branch `ci/macbook`. The hosted `macos-26` jobs in that workflow were skipped. The self-hosted job downloaded the prebuilt Muse package, then failed in the Audacity build step after about 9 minutes.

## Module-level cache and shared libraries

Later on 29 December 2026 Igor added two more ideas.

The first is a cache at module granularity, for the whole application. Each build would save the built modules. The next build would decide which modules can be downloaded as they are, and which modules must be rebuilt and stored again. This is the prebuilt Muse Framework idea applied to every module of MuseScore Studio and Audacity, including application modules.

The second is to switch to shared libraries. Igor expects that to save some of the link step. The project already has an option for this. The team tried it earlier. There are pitfalls, and he still thinks it may be possible.

### What the tree already has

Each framework and application module is already a CMake library. `muse_create_module` in `muse/buildscripts/cmake/DeclareModuleSetup.cmake` creates that library. `BUILD_SHARED_LIBS` chooses static or shared. `muse/buildscripts/cmake/SetupBuildEnvironment.cmake` sets `BUILD_SHARED_LIBS` to `OFF`.

The existing switch is `MUSE_COMPILE_USE_SHARED_LIBS_IN_DEBUG`, default `OFF`, declared in the MuseScore Studio and Muse Framework `CMakeLists.txt` files. When it is on, shared libraries are enabled for a Debug build with GCC or MinGW. Linux CI unit tests are a Debug GCC build, so that option could apply there. Package builds use RelWithDebInfo or Release, so the current switch leaves them as static libraries.

Modules already have a public surface: headers at the module root, with implementations under `internal/`. Other modules include those public headers. A change in a public header of module A still forces a rebuild of every module that includes it. A module-level cache therefore needs a key that covers the module's own sources, the public headers of its dependencies, compiler flags, and the toolchain. Unchanged modules can be reused when that key still matches.

This sits between ccache and the earlier architecture idea. ccache reuses object files. A module cache would reuse a whole built library. Versioning each module and talking only through commands would make that reuse safer, because fewer shared types would cross module boundaries. The module cache can be tried on the current module layout. The command split is the stronger form of the same idea.

Shared libraries change the link step. Compilation of unchanged modules is a separate saving, which the module cache is meant to provide. The two ideas can be combined: a downloaded shared module is both a compile skip and a cheaper link. The pitfalls from the earlier shared-library trial still need to be written down.

## Ideas discussed

### Compile the same code faster

**C++ modules.** Igor listed them first. Anton had already written a short research note and does not treat them as a silver bullet. The note itself was linked in the chat and is not reproduced here. CMake's Apple Clang limitation was raised. Igor said the project can use Clang from LLVM. Anton has never built a Mac application with non-Xcode Clang, and expects possible notarization or other surprises. App Store submission is not a requirement.

**PCH and includes.** Anton asked whether anyone had already done a serious pass on what belongs in the PCH. Igor said that 3–4 years ago he ran a tool that counted includes, and the PCH was built from that. The remaining problem is project headers with a huge include fan-out, not the standard library. Forward declarations are already a coding-guideline rule. Igor listed "use forward declarations everywhere" as another speed option.

**ccache.** Covered above, including the later thread on sharing one cache across pull requests. Anton thinks the Audacity cache fix is a fast win, especially for the extra pull-request builds after CodeRabbit. Igor still would not make ccache the main plan.

**Distributed compilation.** Igor asked about compiling one build across several runners, possibly borrowing runners from another organization to go past 20, and about measuring whether the limit is CPU or network.

**Shared libraries.** Igor suggested switching to shared libraries to shorten the link step. The Debug GCC/MinGW option already exists and is off by default. Details are in [Module-level cache and shared libraries](#module-level-cache-and-shared-libraries).

**Clang on Linux pull requests.** On 31 December 2026 Igor added another compile-speed idea: for Linux pull requests, switch the compiler from GCC to Clang. He once made that change and later rolled it back. He does not remember the reason. Locally Clang builds noticeably faster for him, and he moved to Clang a long time ago.

Current MuseScore Studio Linux CI still uses GCC. `buildscripts/ci/linux/setup.sh` defaults to `COMPILER="gcc"` and installs GCC 14. The Linux package jobs, unit tests, and visual tests call that script with no `--compiler` override, and they install Qt `linux_gcc_64` or `linux_gcc_arm64`. The setup script already accepts `--compiler clang` and can install Clang 20. Build: Without Qt already defaults to Clang 20.

The earlier switch is in the repository history. On 7 March 2024 Igor merged [PR 21855](https://github.com/musescore/MuseScore/pull/21855), which passed `--compiler clang` to the visual-test jobs. On 7 April 2024 commit [d703fd1](https://github.com/musescore/MuseScore/commit/d703fd1d2fe060fbe2daa568b39c3a28b4eb5267), "fixed build vtests on CI", removed that flag and left visual tests on the default GCC. The commit message does not record the failure. That matches Igor's recollection that the change was rolled back.

A Clang pull-request build would shorten Linux compile jobs if Igor's local result holds on the hosted runners. The size of that gain on current CI is unmeasured. On 21–25 December 2026 the successful pull-request averages were unit tests 40.0 min, Linux x64 29.5 min, Linux ARM64 22.7 min, and visual-test builds about 9–10 min each. Unit tests sit next to macOS on that sample, so a faster unit-test compile can move the wait when unit tests are the slowest job. A compiler change also starts those jobs from a cold ccache, because the cache keys follow the compiler. Nightly and release builds can stay on GCC. The open checks are the 2024 visual-test failure, whether the GCC Qt packages work with Clang, and a timed GCC versus Clang run of the current Linux jobs.

**Rewrite in another language.** Mentioned and dropped. Anton joked about Rust. Igor has heard that Rust builds take longer than C++.

### Build and test less

Igor's near-term cuts:

- Manual-test packages only on request.
- Fewer platforms on every pull request. Dmitry later suggested dropping x86 and universal macOS builds for pull requests. Igor later suggested that macOS need not be built for every pull request by default.
- Skip visual tests when `engraving` did not change.
- Skip unit tests for modules that did not change.
- Skip Muse Framework unit tests inside MuseScore Studio and Audacity. Those tests already run in the framework repository.
- Cache whole modules of the application: download unchanged modules, rebuild and store the rest. See [Module-level cache and shared libraries](#module-level-cache-and-shared-libraries).
- Start heavy builds only after the light checks and CodeRabbit, or only on an explicit `/build`. See [When pull-request builds start](#when-pull-request-builds-start).

Anton agrees with stopping some builds, and is unsure what can be dropped. Agent-assisted development implies many tests. Anton Belov is expected to add them in volume, as he already does on UG. Company goals for 2027 include automatic checks at a higher level, so Anton does not see a path that simply stops building macOS.

Anton also asked whether tests should run immediately after the platform build, in RelWithDebInfo, instead of as a separate Debug flow. The quality argument is that Debug tests can pass while optimized builds fail. Chrome and Firefox run tests in every configuration. Igor said Debug was chosen for ASan and asserts. ASan can run in a release-like build, but that build is no longer a real release: it is slower and can assert where a release build would continue. Igor's conclusion was that this may be acceptable for pull requests, and that it would likely increase build time, because optimized compiles take longer. Anton noted that onboarding says the team prefers "and" over "or".

### More machines

Anton proposed self-hosted runners. He has positive experience with them, and no open-source experience: the team could use them internally and leave the community on public runners. He offered to file an IT Support request. Two concerns: someone still has to administer the machines, including Xcode updates, and the size of the machines is unspecified.

Igor's objections:

- At current load, and with more agent traffic, any runner pool can be saturated. Clusters are expensive.
- GitHub-hosted runners look weak next to a typical developer machine. Anton said his average personal machine builds much faster.
- macOS can be built only on macOS.
- One self-hosted runner per platform is probably not enough. Dmitry guessed about three machines, and about 200 GB of cache for active pull requests. Igor said a per-developer runner, or a per-developer cache, would be needed if people switch branches. Dmitry thought a shared cache of that size would be enough.
- Paid GitHub larger runners need a Team or Enterprise plan, and quotas still disappear. On XTZ, a project about a quarter the size of MuseScore Studio, the macOS quota vanished quickly. XTZ uses a physical Mac mini, currently at a host in Germany. Anton mentioned MacStadium bare metal at about $120–$190 per month for M2 Pro / M4 class machines, and that UG already has office Macs.
- Dmitry offered to attach personal machines as an experiment. Igor declined. He noted that the Audacity team had recently collected machine configurations, so there is hardware to choose from.

Dmitry's view of the main pain is repeated pull-request builds after review, with the cache already evicted. Self-hosted runners with a large local cache would help that loop. Recently there were often no free macOS runners at all, or only one or two, while three were needed.

Igor first estimated that GitHub gives about 12 runners at 2 GHz and 2 cores, then corrected himself from screenshots that the allocation is larger. Those screenshots were not preserved. Dmitry added that the larger number only helps when runners are actually free.

### Self-hosted runners as a path

On 29 December 2026 a follow-up in the same discussion said that adding one macOS runner is only the start of the path. The questions that still have to be answered before self-hosted runners can count as a solution:

- How many runners, and of what kind: 3, 5, 7, or 3 powerful ones?
- Who administers them, including OS image updates?
- Who handles incidents, such as a missing network or a full disk?
- Are the runners shared between Audacity and MuseScore Studio, or does each project get its own?
- Statistics first. It may be better to start with the longest jobs. In the discussion those were Windows and the Linux unit tests. On Audacity, stop building two of the macOS architectures.
- Then replace the longest remaining job, step by step, until every job has moved or the wait is short enough.

Audacity currently builds three macOS jobs on every pull request: universal, ARM64, and x86_64, all on `xcode-27`. MuseScore Studio builds one universal macOS job. On the MuseScore Studio pull request measured above, the longest jobs were Windows x64 at about 61 minutes and Linux unit tests at about 43 minutes. macOS universal finished in about 28 minutes. Starting with one Mac therefore leaves the critical path on Windows and unit tests.

### Mac mini experience from another project

Igor asked Alexandr Popov about a self-hosted Mac mini. Igor had already noted that XTZ uses a physical Mac mini. Alexandr's answers:

- Administrators own the machine completely. SSH access used to be possible. Later they closed access to everyone except themselves.
- Tool updates such as Emscripten are done by the project through the usual bash scripts. The team does not write to the administrators for that.
- Incidents are harder. In principle the administrators should react quickly. Several times a week, work stopped because CI was down and tickets sat unanswered. When Vasya was there it was faster, because he pushed the administrators and had weight. After that it became harder.
- The last such incident was in September or October. Since then there have been no complaints. Alexandr thought that period was a human handover: an administrator responsible for the machine was leaving.
- Before September, disk space usually ran out about once a month, apparently because the UG team was also running work on the same machine.
- Whether the machine is enough, and whether it is constantly busy, was not answered as a capacity number. The current incident reaction time is unknown, because nothing has broken since September or October.

The lesson for this project: a self-hosted Mac can work, and routine toolchain updates can stay with the developers. Incident response, disk space, and sharing the machine with another team are the operational risks. Capacity and reaction time still need to be measured before the questions in the previous section can be closed.

### When pull-request builds start

Later on 29 December 2026 Igor proposed unloading CI by changing when builds start.

The current loop he described:

1. Open a pull request.
2. Builds start and occupy runners.
3. Self-review finds a problem. Fix and push again.
4. Codestyle finds a problem. Fix and push again.
5. CodeRabbit finds a problem. Fix and push again, sometimes for several rounds.

Each push starts cancellation of the in-progress runs. Cancellation takes time, and the full set then starts again. Until self-review, codestyle, and CodeRabbit comments are fixed, those builds occupy runners for a revision that is about to change.

He added two related cuts:

- Some file changes do not need a code build. Builds could stop starting automatically and start only on an explicit command, as Muse Framework does with `/build`.
- Contributor pull requests could also stop starting builds automatically, and start them after review and permission, again as in Muse Framework.

#### What starts today

MuseScore Studio pull-request workflows use a bare `pull_request` trigger, with no path filter. Opening or updating a pull request starts Check: Codestyle and Check: Submodules on `ubuntu-slim`, and at the same time starts Build: Linux, Build: macOS, Build: Windows, Build: Without Qt, Check: Unit Tests, and Check: Visual Tests. Codestyle on [PR 36269](https://github.com/musescore/MuseScore/pull/36269) finished in 3 min 55 s. The heavy jobs on that same revision were still running after that.

Audacity pull requests do the same for `[AU4] Build: Linux`, `[AU4] Build: macOS`, `[AU4] Build: Windows`, `[AU4] Check: Unit Tests`, `[AU4] Check: Codestyle`, and `[AU4] Check: Submodules`. The macOS workflow builds universal, ARM64, and x86_64.

Concurrency groups cancel an in-progress run of the same pull request when a newer push arrives. On 29 December, the first Windows run of [PR 36269](https://github.com/musescore/MuseScore/pull/36269) was cancelled after 11 min 1 s when the pull request was updated, and the full set started again. Muse Framework [PR 576](https://github.com/musescore/muse_framework/pull/576) cancelled the unit-test job twice the same evening as further pushes arrived.

CodeRabbit is configured in MuseScore Studio and Muse Framework with `auto_review.enabled: true` and `drafts: false`. It reviews when the pull request opens or updates, in parallel with the builds. Audacity has no `.coderabbit.yaml` in the repository root.

A translation-only change still matches the current triggers. MuseScore Studio [PR 36238](https://github.com/musescore/MuseScore/pull/36238) changed five files under `share/locale/` and queued all eight pull-request workflows. Those bot runs waited for approval and expired when the pull request was merged. Audacity [PR 13219](https://github.com/audacity/audacity/pull/13219) changes only `share/locale/audacity_en.ts` and queued the six AU4 pull-request workflows, which were still waiting for approval.

#### What Muse Framework already does

On a Muse Framework pull request, Codestyle and Unit Tests still start automatically. Builds of Audacity and MuseScore Studio start only when someone comments `/build`. `pr_dispatch.yml` accepts that comment from `OWNER`, `MEMBER`, or `COLLABORATOR`. The pull-request template lets the author name the consumer repository, branch, and platforms. The default consumer set is Linux x64 for each application.

That `/build` path covers consumer application builds. Framework unit tests remain automatic for authors whose workflows are allowed to run. First-time contributor pull requests on Muse Framework currently wait for approval: [PR 561](https://github.com/musescore/muse_framework/pull/561) left Codestyle and Unit Tests in `action_required`.

On MuseScore Studio, a fork pull request from an outside author can already run the full set. [PR 36249](https://github.com/musescore/MuseScore/pull/36249) started at 14:12 UTC on 28 December 2026. Codestyle finished in about 4 minutes, Without Qt in about 12 minutes, visual tests in about 27 minutes, Linux in about 29 minutes, unit tests in about 45 minutes, macOS in about 51 minutes, and Windows in about 56 minutes.

GitHub can require approval before fork workflows run. The public repository setting has three policies: first-time contributors who are new to GitHub, first-time contributors, and all external contributors. This note leaves the current setting of each repository unread. Igor's "as in Muse Framework, after review" proposal is a project rule on top of that GitHub gate: a maintainer starts the heavy builds after looking at the change.

#### What this would change

Waiting for the light checks and CodeRabbit would keep the first heavy build off a revision that still fails codestyle or still has review comments. An explicit `/build` would also skip pull requests whose files do not need a compile. Starting contributor builds only after permission would keep unreviewed fork revisions off the runner pool.

The open design points are who may start a build, whether `/build` is required for team pull requests as well as contributor pull requests, which paths can skip a compile, and how a delayed or on-demand build still meets the 2027 automatic-check goals.

### Change the architecture

Igor's longer ideas, marked by him as going deeper:

- Modules currently interact through interfaces and shared data types. If they interacted through commands, and data types were not shared except in core, each module could be versioned and only changed modules would be rebuilt. Half the modules go years without a change and are still rebuilt every time.
- Split View / ViewModel from Domain / Service. That split may happen anyway because of MCP and MuseScore Studio as an engine for web and mobile. Then each module can be cut in two, and the parts talk only through a command bus, without interfaces and without shared types.
- Stop writing product features in C++. Write them as extensions in JS/TS/QML, or HTML. That matches the goal of two weeks from idea to user: easy to implement, deliver, check, and throw away. Application releases would no longer need to ship every two weeks. The applications become platforms for extensions. Igor had this shape in a previous C++/Qt B2B mobile project.

Anton called the module-versioning idea good in a vacuum, depending on which modules and how many. Independent module updates could also ship a 5 MB fix faster. It also complicates the system, so it needs a hard look before anyone commits to it. He first compared the extension idea to a super-app with SDUI. Igor said that is a different thing: extensions would own View/ViewModel, and the domain would stay in C++ behind an API with no UI knowledge. That is closer to frontend and backend inside one application. Anton then described it as clean architecture in a more decoupled form.

The current architecture already has modules, MVVM, and an extension system with QML and JS. Native extension code was added later. The command work in the commands project is moving module traffic toward commands. None of that currently versions or prebuilds modules for CI. Igor's later module-level cache is a CI form of the same reuse: keep built modules and rebuild only the ones whose inputs changed.

## Two paths

Igor reduced the discussion to two paths:

1. Add capacity. This needs money, organization, and administration.
2. Stop building and testing what did not change. This needs restructuring and engineering time.

He thinks the first path may be cheaper today, and the second will scale better. Anton thinks capacity should first go up by a factor of 2–3, and only then should the team try to go faster inside that capacity.

## Open questions

- What is the MuseScore Studio equivalent of the Audacity prebuilt-framework experiment, including unit tests and visual tests?
- How much of the Windows x64 and unit-test critical path is Muse Framework, and how much is application code?
- What are ccache hit and miss rates on current MuseScore Studio and Audacity pull requests, after the debug-info change?
- Can pull requests restore a cache that matches the compiler flags they actually use, including Debug unit tests versus RelWithDebInfo packages?
- On a persistent runner, how large must `max_size` be to keep both master objects and the objects from active pull requests that change a widely included header?
- Does the local branch-switch rebuild that Igor proposed show hits on the unchanged files and a later hit when switching back, with the current 1 GB limit and with a larger limit?
- How can current CI increase ccache size: raise `max_size` above 1G, raise the GitHub repository cache limit above 10 GB, free Qt and pull-request cache entries, or store the cache outside GitHub Actions cache?
- Why do MuseScore Studio pull requests save their own Qt caches, and can those jobs restore one Qt cache per platform from `main`?
- After the Qt cache is fixed, how many GB of GitHub cache must be bought, and what ccache `max_size` should replace 1G?
- What is the `ccache -sv` size after a nightly, compared with the compressed GitHub snapshot, for each MuseScore Studio and Audacity job?
- Which pull-request jobs can become on-demand without missing the 2027 automatic-check goals: extra architectures, macOS, visual tests, manual-test packages?
- Should heavy pull-request builds wait until Codestyle, Submodules, and CodeRabbit have finished?
- Should heavy builds start only on an explicit `/build`, including for team pull requests?
- Which file changes can skip a code build: translations, documentation, workflow-only edits?
- Should contributor pull requests start heavy builds only after review and maintainer permission?
- Who may issue `/build`, and which platforms should a default `/build` start?
- Can Muse Framework unit tests run only in the framework repository?
- If framework packages are published, where do they live, how are they keyed to a commit, and how does a local checkout keep building the submodule from source?
- For a module-level cache of the whole application, what is the reuse key, where are the built modules stored, and how many modules actually stay unchanged on a typical pull request?
- How much of current CI time is compile, and how much is link? Would shared libraries move the critical path?
- What pitfalls from the earlier shared-library trial still apply, and can the existing Debug-only GCC/MinGW switch be widened to package builds?
- Are C++ modules worth a time-boxed experiment with LLVM Clang on macOS?
- Why did the March 2024 visual-test switch to Clang get rolled back in April 2024, and does that reason still apply?
- How much faster are current Linux pull-request jobs with Clang than with GCC, including unit tests, visual tests, and the Linux packages?
- Can Linux pull-request jobs keep the GCC Qt packages when the compiler is Clang?
- What self-hosted or hosted macOS capacity is actually available, including UG machines, and who administers it?
- How many self-hosted runners are needed, of what size, and are they shared between Audacity and MuseScore Studio?
- Who updates OS images on those runners, and who handles incidents such as a missing network or a full disk? What is the expected reaction time?
- After collecting job-duration statistics, which job should move to a self-hosted runner first: Windows, Linux unit tests, or something else?
- On Audacity, can pull requests stop building two of the three macOS architectures?
- Is distributed compilation limited by CPU or by network on the current runners?
- How far can module rebuilds be narrowed without changing module interaction from interfaces to commands?

## Follow-up already in motion

- Dmitry's prebuilt-framework experiment on Audacity, including a private macOS runner. That macOS run failed in the build step.
- Igor and Dmitry still need the local ccache branch-switch check: whether two versions of objects from a changed common header survive in one cache.
- Igor proposed a module-level cache for the whole application, and a return to shared libraries.
- Anton offered to repeat the timing measurement.
- Anton offered to request self-hosted runners from IT Support.
- A follow-up said one macOS runner is only the start. The next step named there is job-duration statistics, then replacing the longest job first.
- Igor collected Mac mini operating experience from Alexandr Popov: administrators own the machine, toolchain updates stay with the project, and incident reaction time is currently unknown.
- Igor proposed delaying heavy pull-request builds until the light checks and CodeRabbit, starting builds explicitly with `/build`, and starting contributor builds only after review and permission.
- Open question added: how to increase ccache size on current CI. `max_size` is 1G, and the GitHub repository cache is already at the default 10 GB limit. On 29 December 2026, 20 of the 26 MuseScore Studio cache entries were pull-request copies of the Qt install.
- Working conclusion for that question: fix the Qt cache bug, buy NN GB of GitHub cache, and raise ccache `max_size` from 1G to NN GB. The two NN values are still unmeasured.
- On 31 December 2026 Igor proposed switching Linux pull-request builds from GCC to Clang. He once made that change and rolled it back, and he does not remember why. Locally Clang is faster for him. The 2024 visual-test switch and the later rollback are in the repository history.
- Audacity ccache pull request 13165 is still open.
- A 2027 planning conversation on agent-assisted development and automatic checks was mentioned for the next day.

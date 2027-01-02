# MSS pull-request job times

Job durations for MuseScore Studio pull-request workflows.

Source: [MuseScore Actions](https://github.com/musescore/MuseScore/actions), collected 29 December 2026.

Sample: pull-request workflow runs created from 21 December 2026 01:43 UTC to 25 December 2026 13:20 UTC. That window has 776 workflow runs, 97 revisions, 96 commits, and 40 pull requests. Only successful jobs are counted. Cancelled, failed, and skipped jobs are left out. Time is the job duration shown on the Actions run page, in minutes. Queue time before the job starts is excluded. When the same commit ran a job twice, the latest success is kept.

| Name | Platform | Min | Max | Average | Samples |
| --- | --- | --- | --- | --- | --- |
| Check: Unit Tests | Linux x64 | 14.2 | 94.0 | 40.0 | 69 |
| Build: macOS | macOS universal | 8.8 | 66.0 | 39.3 | 72 |
| Build: Linux / linux_x64 | Linux x64 | 8.5 | 66.0 | 29.5 | 77 |
| Build: Windows / windows_x64 | Windows x64 | 7.8 | 47.4 | 25.0 | 75 |
| Build: Windows / windows_arm64 | Windows ARM64 | 10.4 | 44.2 | 22.8 | 76 |
| Build: Linux / linux_arm64 | Linux ARM64 | 7.2 | 35.4 | 22.7 | 77 |
| Build: Without Qt | Linux x64 | 8.0 | 18.5 | 13.1 | 78 |
| Check: Visual Tests / Build current | Linux x64 | 3.5 | 41.5 | 10.3 | 87 |
| Check: Visual Tests / Build reference | Linux x64 | 3.3 | 41.1 | 8.9 | 89 |
| Check: Visual Tests / Generate and Compare | Linux x64 | 2.9 | 11.5 | 4.1 | 74 |
| Build: Linux / Testflow | Linux x64 | 3.0 | 4.7 | 3.3 | 75 |
| Check: Codestyle | ubuntu-slim | 2.0 | 10.9 | 3.3 | 86 |
| Check: Submodules | ubuntu-slim | 0.3 | 1.1 | 0.5 | 87 |
| Check: Visual Tests / Setup | ubuntu-slim | 0.1 | 0.8 | 0.3 | 96 |

`windows_portable` is skipped on pull requests.

The longest success in the sample is unit tests on [PR 36187](https://github.com/musescore/MuseScore/pull/36187) at 94.0 min.

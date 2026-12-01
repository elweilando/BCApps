# Issue 13947: main port and native build report

Prepared on 2026-12-01. No branch, PR or comment was published as part of this preparation. Existing PR #14350 remains unchanged.

## Commit separation

Target: `main` at `729bec6b3caf51e75321ae2e649fc7f1fc252fcd`. Local branch: `prep/13947-main`.

| Stage | Commit | Added regression tests | Application build | Complete test-app build | New diagnostics |
| --- | --- | --- | --- | --- | --- |
| Original main baseline | `729bec6b3caf51e75321ae2e649fc7f1fc252fcd` | 0 | Passed | Passed | Reference |
| Category O rate correction | `94450b5db0e1c648d4e934c5791084bb63a9c000` | 14 | Passed | Passed | 0 |
| UBL-CR-480/481 correction | `acf2222e5089ed067d043d657037f2494a4f37db` | 4 more; 18 total | Passed | Passed | 0 |

The first commit affects the two exporters and the test codeunit. The second commit affects only the UBL exporter and the same test codeunit. The final diff contains exactly three files and two commits. Neither #13946 grouping code nor #13948 identifier code is included.

Each original 29.1 commit was ported by a clean three-way merge. The added/removed source lines are identical to the respective original commit. Test files are byte-identical to the original 14-test and 18-test versions. The target's newer changes remain intact. Post-build verification confirms that compiled changed files match the prepared commits and that target manifests are unchanged. Both commit diffs pass `git diff --check`.

## Toolchain and diagnostics

Official Microsoft artifacts: BC application `30.0.58946.0`, platform `30.0.58872.0`. Matching compiler: AL extension `30.0.3098062`, compiler `30.0.47.17964`. Runtime: .NET 10.0.15 ARM64, isolated to the local workspace. The official package/toolchain downloads and hashes were verified during #13946 preparation and the same inputs were hash-verified and reused here. An isolated dependency cache excludes the compiled #13946 app.

CodeCop was enabled for all six builds. The baseline, first-commit and final application builds each have two existing diagnostics. Their complete test-app builds each have 20 existing diagnostics. Comparing rule IDs, messages and occurrence counts finds zero new diagnostics in either stage. The added regression test codeunit has no diagnostics. No source or manifest changes were needed to make the port compile.

Detailed logs, diagnostic JSON and output hashes are included under `builds/`; exact package and compiler provenance are provided alongside this report.

## Runtime evidence and limits

The unchanged historical archive under `historical-bc29.1/` has SHA-256 `84da08ddce7f17d475f550321055fd4c6fc6a6f2750e6284d81138c814589ca8`. It preserves the 2026-11-20 BC 29.1 CRONUS evidence, including the selected #13947 exports, test records and English derived validator diagnostics. Its original README also provides the context of the combined #13946/#13947 run.

All 18 #13947 tests passed in that 75-test combined harness run, and all 20 #13947 UBL/CII outputs passed KoSIT without warnings. This preparation does not execute tests in BC 30 or generate new XML. Compilation and historical runtime evidence are deliberately separate. No tenant data was created, posted or installed.

All runtime invoice data originated in a freshly created BC 29.1 CRONUS demo environment and synthetic fixtures. No customer production data is used. Downloaded Microsoft Insider packages, compilers and the .NET runtime are not redistributed in the review ZIP.

## Microsoft approval

Microsoft [approved keeping UBL-CR-480/481 as the second commit, including category E](https://github.com/microsoft/BCApps/issues/13947#issuecomment-7311001268). The earlier scope-approval uncertainty has been removed from the PR draft. The main-target PR has not been submitted yet.

# Issue 13946: native main and 29.x compilation

All target-version application and complete test-app builds passed. No code change was required after porting. No PR was created or updated during this build task.

| Target | Official application build | Platform | AL extension from artifact | Baseline app/tests | Fixed app/tests | New diagnostics |
| --- | --- | --- | --- | --- | --- | --- |
| main | 30.0.58946.0 | 30.0.58872.0 | 30.0.3098062 | Passed / Passed | Passed / Passed | 0 / 0 |
| releases/29.x | 29.2.59184.0 | 29.0.59089.0 | 18.1.3128314 | Passed / Passed | Passed / Passed | 0 / 0 |

## Inputs and checks

The build sources are the already prepared commits, not a new patch:

- main: `a2b8ae39baafe34de094d325200141bd1470bc53`, based on `729bec6b3caf51e75321ae2e649fc7f1fc252fcd`.
- 29.x: `f08ec88a516d2d52fb3c4a36cfb354871ffd2a6e`, based on `3bad7a4e5349ac903962ce5df2d7321e00742313`.

Both exporters and the 57-test regression file were verified byte-for-byte against those commits after compilation. The original target project manifests are unchanged, including their 30.0 and 29.2 dependency requirements. `git diff --check` passes for both commits.

The symbol packages and AL compilers were downloaded from the exact official Microsoft artifacts selected by each target's AL-Go settings. German packages were used where available; shared packages and System symbols came from the corresponding platform artifact. Ready-to-run wrappers were unpacked to their unchanged embedded AL package where necessary. ZIP entry CRCs, original package hashes, extracted package hashes, identities and versions are retained in each target's `package-provenance.json` and `compiler-provenance.json`.

The compiler ran on the official .NET 10.0.15 ARM64 runtime, installed only in the working directory. Its download was verified against Microsoft's published SHA-512. No system runtime or VS Code extension was changed. The previous major-version runtime roll-forward is no longer needed.

## Diagnostics

CodeCop was enabled for all eight builds. For main, both baseline/fixed app builds have two existing diagnostics, and both baseline/fixed complete test-app builds have 20. For 29.x, the corresponding counts are 12 and 22. Comparing rule IDs, messages and occurrence counts finds zero additional diagnostics. The added grouping test file has no diagnostics in either target.

The first attempt using the previously installed AL compiler is retained separately under `installed-compiler-attempt`. It compiled 29.x, but could not read BC 30 runtime references (AL1153). The final builds use each target's own artifact-supplied compiler and all pass. Earlier missing-symbol failures (AL1022) are superseded, not erased.

## Scope and next steps

Compilation includes the complete DE test application and all 57 grouping regression tests. This does **not** mean those tests were executed in a BC 30.0 or 29.2 environment. No tenant was modified, no invoice was posted and no new XML or KoSIT runtime result was produced. Historical BC 29.1 CRONUS evidence remains separately identified in the PR drafts.

The local main preparation is now compiled and ready for the submission step, followed by Microsoft's CI and review. The 29.x backport is compiled preliminary work: after the main fix is merged, refresh it against the then-current 29.x branch and carry any accepted review changes before submission. No urgent 29.1 hotfix or delivery version is promised.

The public review package contains code patches and build evidence, not the downloaded Microsoft Insider binaries or the .NET runtime.

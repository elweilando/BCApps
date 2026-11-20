# Runtime verification — ZFX Fix Validation 1.0.0.7

Executed on 2026-11-20 in the authorized `zugferdfix` sandbox, company `CRONUS DE`, using a fresh BC 29.1 CRONUS test environment and synthetic regression fixtures. No customer production data is used. Target branch: `releases/29.1`.

## Review regressions for #13946 / PR #14349

All 75 fixed-source AL tests passed: 57 grouping tests and 18 rate/exemption-placement tests. The same run executed 24 review cases against the preserved pre-review 1.0.0.4 serializers: 18 failed as expected and six controls passed.

- S1: 16 assigned-item-charge cases reproduced incorrect exported line amounts (100 expected, 120 or 80 actual). KoSIT reports BR-E-08 and BR-Z-08; the eight CII cases additionally report BR-Z-01. The corrected exports retain distinct resolved categories and all pass.
- S2: both UBL zero-category-discount-base cases reproduced the actual “Attempted to divide by zero.” error. No XML was produced for those two failing runs. Both corrected UBL exports pass. The two CII controls pass before and after.
- All **24/24 fixed review XML** are accepted, formally conformant and warning-free: 12 UBL and 12 CII, including invoices and credit memos. All six pre-review control XML also pass. The 16 defect-reproducing pre-review XML fail as documented above.

The fixture-only corrections in 1.0.0.6/7 supply order references and complete Ship-to/Sell-to addresses. Both syntaxes now have explicit delivery-address assertions. The previously observed BR-DE-10, BR-DE-11 and PEPPOL-EN16931-R008 fixture errors are absent from all 24 corrected review outputs. Earlier evidence is preserved unchanged.

## Existing posted-document comparison

216 XML were validated: 36 posted documents × UBL/CII × installed/baseline/fixed serializers.

| Set | UBL conformant | CII conformant |
|---|---:|---:|
| Installed Microsoft | 20/36 | 12/36 |
| Unchanged source copy | 20/36 | 12/36 |
| Fixed source copy | 36/36 | 30/36 |

All accepted outputs in these counts are formally conformant. All 40 outputs assigned to #13946 and all 20 assigned to #13947 pass without warnings. The six remaining fixed CII failures belong to excluded #13948 and contain BR-O-02 only. All 36 fixed UBL outputs are warning-free, including UBL-CR-480/481.

The 72 baseline outputs are byte-identical to installed outputs; all 24 standard control outputs are unchanged by the fixes. All 216 posted-document XML files are also byte-identical to the successful 1.0.0.4 comparison. Both current ZIPs contain the same latest test run.

## Provenance and scope

KoSIT Validator 1.6.3; XRechnung 3.0.2 configuration dated 2026-09-02. XML and native validator reports are unmodified. Both syntaxes declare the XRechnung 3.0 profile; these results do not prove compliance with every ZUGFeRD profile or every possible document.

The runtime harness uses guarded source copies with #13946 and #13947 active together. It does not replace installed Microsoft exporters. The #13946 app and tests compile independently, with no additional application CodeCop diagnostics and no grouping-test diagnostics. The PTE build has no diagnostics. Each fix has not been executed independently in the Microsoft application. Review fixtures are isolated posted-record/value-entry fixtures, not sales-posting or costing tests. Full Microsoft CI, broader application integration, service-document-specific tests, PDF/XMP/PDF-A and the #13948 identifier fix are outside this run.

Microsoft-facing packages contain original XML, English derived diagnostics, selected runtime test records, patches and source provenance. Derived diagnostics are not native KoSIT reports. Native reports remain in the local evidence directories. No GitHub branch, PR or comment was changed during this verification.

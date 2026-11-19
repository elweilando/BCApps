# BC 29.1 VAT XML validation evidence

These packages accompany Microsoft/BCApps issues #13946 and #13947. All invoice data comes exclusively from a freshly created Business Central 29.1 CRONUS demo environment and synthetic test cases prepared there. No production or customer invoice data was used.

The ZIPs contain unchanged BC XML, English validation reports, AL test results and provenance. Validation used guarded source-copy exporters in the BC 29.1 sandbox. The 51-test combined run passed; all 36 fixed UBL exports were conformant without warnings. The separate #13948 identifier cases remain outside the fixes. See the package READMEs for full scope and limitations.

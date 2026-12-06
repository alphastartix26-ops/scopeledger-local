# Windows Chrome acceptance — December 6, 2026

This is a new automated browser acceptance result for the exact commercial ScopeLedger Local Review Edition v0.9.2 archive, not a new release and not a security certification.

- Archive: 75,516 bytes; SHA-256 `01485a7f389ecbdbf974c62d32cba929402febbc291680d730946f4e0741d721`.
- The locally retained seller-test-receipt copy and delivery copy both matched that fingerprint. Eight internal manifest entries matched. No new purchase was made.
- Windows, installed Chrome 158.0.8127.108, standard headless browser with an isolated profile; ordinary local file navigation, secure context and WebCrypto available. No administrator policy was disabled. Only the bundled synthetic SARIF sample and fictional asset names were used.
- Final automated run: **14/14 checks passed**. This is separate from historical engine tests and earlier evaluation-candidate UI tests.

| Check | Result |
| --- | --- |
| Archive manifest | 8/8 entries match |
| Local-file secure context and WebCrypto | Available |
| Empty workspace | EMPTY |
| Bundled SARIF import | 1 active record; source SHA-256 matches |
| Executive HTML download | 3,974 bytes; one asset alias and one evidence batch; raw asset name excluded |
| Encrypted backup download | 2,322 bytes; raw synthetic asset name absent; UNVERIFIED |
| Incorrect passphrase | Rejected |
| One-bit ciphertext alteration | Rejected |
| Read-back of saved backup | VERIFIED |
| Workspace mutation | UNVERIFIED |
| Old backup checked against changed workspace | Rejected |
| Restore saved workspace | Original asset, record count and source rows restored |
| Verify restored workspace | VERIFIED |
| Page exceptions and HTTP(S) requests during test | 0 / 0 |

The first two test-driver runs stopped on incorrect assertions about the report's intentionally redacted asset name and the ciphertext field name. These were corrected in the test driver only; the commercial application was not modified. The generated report still carries historical v0.6.1 section/version labels; this is a presentation inconsistency to clarify in a future approved release, not evidence of a different delivered ZIP.

This verifies the named synthetic workflow in one installed Chrome version, not all browser configurations. Manual visual acceptance, Edge, Firefox, Safari, mobile, real scanner executions, enterprise deployment, external audit and security certification remain unverified. Use an organization-approved browser, confirm the synthetic example and backup recovery before real data, and do not bypass security restrictions. Existing commercial terms and distribution archive remain unchanged. The product listing and embedded historical validation document may retain the more conservative November 27 statement; this dated result supplements those records.

[Current product scope and limitations](../README.md)

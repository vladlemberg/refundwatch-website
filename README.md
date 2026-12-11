# RefundWatch website

Static informational website for RefundWatch, published via GitHub Pages from `main` / root.

## Pages
- `index.html` — Home
- `privacy.html` — Privacy Policy (published; legal approval pending)
- `terms.html` — Terms of Service (published; legal approval pending)
- `support.html` — Support: refundwatch.support@gmail.com

## Legal and publication gates
- [ ] Verify the product descriptions against the deployed iOS app and backend.
- [x] Add the owner-provided support/privacy contact: refundwatch.support@gmail.com.
- [ ] Owner confirms the mailbox is monitored. Support target: initial response within 2 business days (a goal, not a guarantee).
- [x] Public operator contact (PO decision 2026-11-19): Astora LLC, Colorado, United States, and refundwatch.support@gmail.com. No residential address is published; legal sufficiency pending legal/compliance review.
- [ ] Finalize the privacy policy: legal review and App Store privacy-answer reconciliation.
- [ ] Finalize Terms of Service and obtain legal review as appropriate.
- [x] Replace placeholder brand mark with approved RefundWatch app icon (PR #2).
- [x] Draft banners removed and an effective date added (PR #2, 2026-11-20) — before legal review; see audit §13.
- [x] Confirm public HTTPS access to all four pages (HTTP 200, 2026-12-10).
- [ ] Link the pages from the app (Settings About & Legal).
- [ ] Assess the 2026-12 changes (audit §13.5): materiality, revision date, effective date, archiving of prior versions and user notification.

The legal pages are publicly served by GitHub Pages from `main`, but publication is not legal approval: no legal/compliance review or approval is recorded. Retention decisions and the deletion-marker expiry are incorporated. Third-party/App Store disclosure reconciliation, legal review and Product Owner legal approval of the displayed effective date remain open. Audit §13 records the current state.

The original legal audit reviewed iOS/backend source at `56d2672c7bdf50655015a40114551dea2beb35a7` (audit baseline). The deletion-marker expiry described in Privacy §9 comes from the later implementation at `a68891f60161edd666e141dfdf37b0232439511d` (refund-watch PR #34); see audit §12. Source inspection does not establish that every deployed component or App Store Connect disclosure matches these revisions. The PR records the technical claim verification and validation evidence.

Publication evidence: [LEGAL-PUBLICATION-AUDIT.md](LEGAL-PUBLICATION-AUDIT.md) records the November 18, 2026 source, Release-manifest and retention review. Its recommendation is **NOT READY** on legal approval. Resolve the documented owner/legal and disclosure blockers before treating Privacy Policy v1.0 or Terms of Service v1.0 as legally approved. Audit §13 records the alignment with app `main` at `51393ac69028f04691902473245132f651927ac1`.

No secrets, Plaid tokens, Firebase configuration, or user data belong in this repository.

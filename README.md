# StayNest · PG & Hostel Management

![StayNest logo](mark.svg)

Manage room capacity, reservations, resident stays, rent records, maintenance, complaints, visitor logs and notices in a clean, mobile-friendly workspace.

**[Explore StayNest live](https://vikram-pagadala.github.io/hostel-management-system/)** · **[Share ideas](https://github.com/Vikram-Pagadala/hostel-management-system/discussions)**

## Explore the workspace

1. Open the site and click **Open sample workspace**.
2. The dashboard derives bed occupancy, available/reserved beds, current monthly rent estimates and open service requests from records.
3. Under **Rooms & beds**, add a room with capacity and rent. A room cannot be reduced below existing allocations.
4. Under **Residents**, reserve a bed, check in, edit or check out; a reserved bed counts against capacity. Linked payments and visitor history prevent accidental deletion.
5. Under **Fees & payments**, record sample receipts. These are not invoices or real payments.
6. Under **Maintenance & complaints**, open and resolve requests. Record synthetic visits under **Visitor register**; prepare local notices in **Announcements**.
7. Select **WhatsApp drafts**, preview a fixed generic message, copy it or explicitly open WhatsApp. No automatic send, stored personal information, contact access or phone numbers are included in the URL.
8. Click **Guide** for an exact-control walkthrough; click the appearance button to cycle System, Light and Dark.

## Run locally

No dependencies, accounts, API keys or external scripts. Use `python -m http.server 8000` then open `http://localhost:8000` (not a file URL). With Node 18+ run `npm test`.

## Important boundaries

All records are synthetic/browser-local, not secure authentication. Never enter real resident names, contact details, payments or other private information. This is not a multiuser service or payment processor. A production deployment would need server-side authentication, authorization, validated records, auditable transactions, private data storage, backups, legal/privacy review and consent-aware messaging. WhatsApp is a separate service; selecting a recipient and sending remain manual.

## Contribute

Read [CONTRIBUTING.md](CONTRIBUTING.md). Improve accessibility, workflow validation, occupancy reporting or documentation using synthetic fixtures. MIT licensed.

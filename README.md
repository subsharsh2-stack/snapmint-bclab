# BCLAB — Snapmint Business Card Tool

Browser tool for HR to make print-ready business cards for both Snapmint entities.

| Entity | Legal name | Colour |
|---|---|---|
| SCAPL | Snapmint Credit Advisory Pvt Ltd | `#FF6F00` |
| SFSPL | Snapmint Financial Services Pvt Ltd | `#45A845` |

**Live:** https://subsharsh2-stack.github.io/snapmint-bclab/

## Versions
- `/` — latest (v2): two entities, vector logos, 2 front layouts, 3 back styles, vCard QR, bleed + crop-mark PDF, batch CSV with per-entity folders
- `/v2/` — v2 pinned
- `/v1/` — original single-entity tool (archived)

## Batch CSV
Columns: `name, designation, phone, alt_phone, email, entity, address`.
`entity` accepts SCAPL / SFSPL (or the full legal name). Blank email → `first.last@snapmint.com`. Use **CSV template** in the top bar for a sample.

## Editing entity details
Change email domain, website, colours or legal names in the `ENTITIES` block at the top of the script in `index.html`. Vector logo files live in `/logos`.

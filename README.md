# District eOffice Monitoring Dashboard (DEMO)

Static, GitHub Pages-ready dashboard for NIC Ananthapuramu district demonstration. **All included figures and office records are synthetic.** This is not an official NIC/eOffice integration.

## Quick start
1. Create a GitHub repository named `district-eoffice-dashboard`.
2. Upload the contents of this folder to the repository root.
3. Open **Settings > Pages > Build and deployment**, select **Deploy from a branch**, branch **main**, folder **/(root)**, and save.
4. Open the Pages URL GitHub provides. Alternatively, run `python3 -m http.server 8000` in the project folder and visit `http://localhost:8000`.

## Features
- District/Mandal and office filters
- Created, disposed, pending and cumulative aging KPIs
- Office-wise disposal bars and accessible table
- Local CSV import, local summary CSV download
- Responsive layout; no third-party JS/CDN dependencies

## CSV format
Header: `office,level,created,disposed,pending,pending7,pending15,pending30`

Example: `Example Mandal,Mandal,100,70,30,20,10,5`

Each row must have `created = disposed + pending` and `pending30 <= pending15 <= pending7 <= pending`. This is a simplified illustrative reporting model; align metrics with the approved eOffice MIS definitions before real use. CSV parser accepts simple comma-separated values only (no quoted commas).

## Security and deployment
**Do not commit real eOffice records, names, file numbers, personal information, or confidential MIS exports to a public repository.** Browser CSV imports remain in memory on the local device; the application does not transmit them. However, imported content is visible to anyone using that browser session. GitHub Pages has no officer authentication or server-side access controls. Use only sanitized, approved aggregate statistics for public demos. For production, deploy to an approved government infrastructure with role-based authorization, server-side API integration, audit logging, HTTPS, and security review. Never place API credentials in frontend JavaScript.

## Limitations
This demo does not include login, actual eOffice APIs, historical trends, PDF generation, or automated refresh. All sample office names and numbers are illustrative, not verified government data.

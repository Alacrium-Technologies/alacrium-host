# alacrium-host

Ledgerline's browser host app.

- Reads `platform.json`, injects native `<script type="importmap">`, and mounts `@alacrium/fe-invoices` (`/invoices`) and `@alacrium/fe-reports` (`/reports`).
- Uses `fe.json` to point at `github:Alacrium-Technologies/alacrium-platform`.
- Source links point directly to the GitHub repositories in `Alacrium-Technologies`.

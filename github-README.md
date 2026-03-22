# Post-9/11 Conflict Monitor

Live GIS map of conflict deaths and injuries since September 11, 2001.
Covers Gaza, Syria, Iraq, Yemen, Afghanistan, Pakistan, Lebanon, Ukraine, and 10+ more countries.

**[View Live Map →](https://YOUR-USERNAME.github.io/conflict-monitor)**

## Features
- Interactive canvas map — pan, zoom, hover for details
- 18+ countries tracked with per-country fatality totals
- Cause-of-death breakdown (airstrikes, drones, IEDs, ground combat...)
- Western vs Middle Eastern source comparison
- Timeline slider from Sep 2001 to present
- Auto-refreshes from ACLED API every 6 hours

## Data Sources
- **ACLED** — primary live data, all countries (acleddata.com)
- **Brown University Costs of War** — aggregate totals
- **Gaza MoH / UNRWA** — Palestinian casualties
- **Iraq Body Count** — Iraq civilian documentation
- **SATP** — Pakistan insurgency data
- **SOHR / SNHR** — Syria casualties
- **UN OCHA** — humanitarian figures

## Setup for Live Data (optional)
The map works in demo mode out of the box.
To connect live ACLED data:

1. Register free at https://acleddata.com/register
2. Deploy `backend-server.js` to Railway / Render / Fly.io
3. Add secrets to this repo (see below)
4. Enter your backend URL in the map's banner

## GitHub Secrets needed (for live backend refresh)
| Secret | Value |
|--------|-------|
| `BACKEND_URL` | Your deployed backend URL |
| `REFRESH_SECRET` | Random string matching your backend .env |

## Local Development
```bash
# Frontend only (demo mode)
open index.html

# With live backend
npm install
cp .env.example .env    # add ACLED credentials
node backend-server.js
# then enter http://localhost:3001 in the map banner
```

## Sources & Methodology
Casualty figures use body-count methodology (ACLED floor) supplemented
by survey-based estimates. All figures shown as ranges where multiple
methodologies exist. See Sources tab in the map for full details.

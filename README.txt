CYIS VERCEL PORTAL

This is a lightweight Vercel landing page that opens the existing Google Apps Script application.
It does NOT move AttendanceDashboard.html to Vercel and does NOT modify Code.gs.
This is the safe option while preserving the Apps Script project exactly as it is.

FILES
- index.html: CYIS portal page
- vercel.json: Vercel static deployment configuration

DEPLOY
1. Extract this ZIP file.
2. Open https://vercel.com and sign in.
3. Choose Add New -> Project.
4. Import the Git repository containing these two files, or use Vercel CLI from this folder.
5. Framework Preset: Other.
6. Build Command: leave empty.
7. Output Directory: .
8. Deploy.

The Dashboard button opens the original Apps Script /exec URL.
The Daily Work button opens the same deployment with ?page=dailywork.

IMPORTANT
A standalone Vercel-hosted Attendance Dashboard cannot call google.script.run. A real frontend migration requires an API bridge or another backend. This portal deliberately preserves the existing Apps Script behavior without backend edits.

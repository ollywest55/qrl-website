QUANTUM RACING LEAGUE WEBSITE
==============================

This is a free, static starter website for Quantum Racing League (QRL).
It uses a pink/black theme and includes Home, Drivers' and Constructors'
Championship placeholders, Calendar, Results, Drivers, Regulations and Discord links.

PREVIEW ON YOUR COMPUTER
1. Extract the ZIP file.
2. Open the extracted QRL_website folder.
3. Double-click index.html. It should open in your browser.
   (You do not need Python or a terminal just to preview it.)

PUBLISH FOR FREE WITH GITHUB PAGES
1. Create/sign in to a free GitHub account at https://github.com
2. Create a new public repository named qrl-website.
3. Choose "Add file" > "Upload files".
4. Upload index.html, styles.css and script.js (README is optional).
5. Commit the files.
6. Open repository Settings > Pages.
7. Under Build and deployment, choose "Deploy from a branch".
8. Choose branch "main" and folder "/ (root)", then Save.
9. Wait for GitHub Pages to publish. Your free address will look like:
   https://YOUR-GITHUB-USERNAME.github.io/qrl-website/

GOOGLE
After publishing, add the GitHub Pages address to Google Search Console:
https://search.google.com/search-console/
Verify ownership using one of the methods Google offers, then request indexing.
Google indexing can take time and is not guaranteed. A custom domain is optional
and is not needed to publish this free version.

IMPORTANT ABOUT AUTOMATIC F1 26 RESULTS
This starter site is ready for its real league data to be added, but it is NOT
connected to an official F1 26 results feed. Do not assume that F1 26 exposes a
public results API. Automatic results require a reliable data source, such as a
QRL-controlled results bot/export or a supported game telemetry/data integration.
Once the league's actual result source is known, the standings and results can be
connected and points calculated automatically. For now, the site deliberately
shows "data pending" rather than inventing drivers, teams, dates or results.

REGULATIONS
The short text on the site is generic starter guidance, not a reproduction of
the FIA rulebook and not a substitute for the league's approved regulations.
Replace it with QRL's actual rules before treating it as authoritative.

EDITING
- Change wording and page content in index.html.
- Change colours near the top of styles.css: --pink controls the accent colour.
- Change the Discord invite by searching for https://discord.gg/qFPtbB7Zu.

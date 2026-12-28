# PDF markup — research notes

Background for `data/pdf-markup.json` that the page doesn't show. Not
published (`/data` is in `.assetsignore`). Add the date to each entry.

## Mac processor support (checked 7 November 2026)

We decided **not** to show Apple Silicon / Intel on the page: the Mac cell is
a plain mark for every tool, including Layr, whose "Apple Silicon" label was
removed. This is the record in case that changes.

### Apple Silicon only

| Tool | Evidence |
|---|---|
| Layr | layrpdf.com/download: "Windows 10 / 11 and macOS Apple Silicon" |
| PlanDiFy | plandify.app/download: "Mac Apple silicon · M1 or newer · macOS 13+". The v0.14.250 release ships only `PlanDiFy-0.14.250-mac-arm64.zip` |
| Ncored | ncored.com FAQ: "built natively for Apple Silicon (M-series) … (there is no Intel Mac build)". Site metadata: "macOS 11+ (Apple Silicon)" |
| Drawboard PDF | The Mac version is the iPad app: its App Store listing (id1086503728) says "Designed for iPad. Not verified for macOS." iPad apps run only on Apple Silicon Macs. The page still shows a full Mac mark; "partly, iPad app" would be more exact |

### Intel supported — confirmed

| Tool | Evidence |
|---|---|
| Caliper | caliperapp.co: "macOS 14 Sonoma or later · Apple silicon + Intel", direct download or Mac App Store |
| Project Blueprint | blueprintformac.com: "macOS 14 or later, natively on both Apple silicon and Intel Macs" |
| redcolumn | GitHub release v0.1.18 ships `redcolumn-x64.dmg` and `redcolumn-arm64.dmg` |
| Open PDF Studio | GitHub release v2026.45.0: "`.dmg` file (universal - supports Intel and Apple Silicon)" |
| Okular | okular.kde.org/download: nightly builds for "macOS (ARM)" and "macOS (Intel)" |

### Intel supported — from general knowledge, not checked

Adobe Acrobat Pro, Foxit PDF Editor, PDF Expert, Master PDF Editor,
PDF Studio Pro, Xournal++, Preview.

### Unknown

- **PolyPDF.** The Mac App Store version (id6751167250) is the iPad app
  ("Designed for iPad"), so Apple Silicon only. The website's desktop build
  (`polypdf.com/downloads/PolyPDFMac.dmg`, about 275 MB) doesn't say which
  Macs it supports, and neither does polypdf.com/versions. Inspecting the
  binary would settle it.
- **Deta Studio** (checked 12 November 2026). deta.studio says only
  "Desktop apps for Mac and Windows", with no processor requirement.

## PlanDiFy — claims from the developer (6 November 2026)

Relayed by the developer, then added to the page:

- Linux: confirmed by the v0.14.250 release (`Linux x64 AppImage ZIP`).
- Takeoff: confirmed by the v0.14.245 release ("supports native takeoffs with
  custom columns").
- Compare revisions with overlay: the site owner found it on PlanDiFy's
  pages; we didn't locate the exact page, so the mark links to
  plandify.app/help/. Swap in a deep link when found.
- iPad: the browser app works in Safari, so the cell is "partly, in Safari",
  linking to plandify.app/app/.
- No longer in beta; maker shown as "PlanDiFy", not a personal name.

## Project Blueprint — Windows (checked 12 November 2026)

- Windows edition on sale, per the owner. Requirements on blueprintformac.com/windows: "Windows 10 (version 1809 or later) or Windows 11, 64-bit". On Arm it runs through Windows' x64 emulation; no native Arm build stated.
- Pricing: US$149 one-time per platform, two computers per licence, Mac and Windows sold separately. Introductory US$19 for the first 100 licences on each platform. The page shows a live Mac count; we don't print it.
- Earlier "US$79 for two Macs" was out of date.
- Notes no longer state macOS 14 or the Windows version; the Mac requirement is still macOS 14 or later, Apple silicon and Intel.

## PDFelement — added (checked 12 November 2026)

- Pricing from pdf.wondershare.com/store/windows-individuals.html, US prices. Each plan has a cross-platform and a single-platform (Windows only) price: quarterly $21.99 / $11.99; yearly auto-renew $76.99 / $67.99; yearly manual renew $41.99 / $31.99; 2-year $119.99 / $109.99; perpetual (v13) $61.99 / $51.99. A second "V13 Discounts" perpetual box shows $118.99 / $110.49. All are shown against higher struck-through prices, so they may be promotional.
- The plan comparison lists "Measure (Distance/Perimeter/Area)" and Compare as a 14-day trial on the free version.
- The measuring guide (Windows) sets the scale by typing a "Scale Ratio" in Measurement Settings. It shows no calibration on a known length; not confirmed either way. Measurement on Mac and iPad not checked.
- Team review is PDFelement Cloud: share by link or email to collect comments.

## PDF-XChange Editor — re-checked (12 November 2026)

- Current version 11.1.2.0, Windows 10 and later, including an ARM64 installer.
- The feature list marks distance, perimeter and area measurement, Calibrate Measurement Scales and Export Measurements to CSV as free features. Compare Documents is licensed (Plus).
- Single-user license US$62 (Editor) or US$79 (Editor Plus), one year of maintenance included; renewal about 25% of the license price a year.
- Price column changed from "One-time" to "Free tier, one-time", so it now appears under the Free filter.

## RedDraft — added (checked 15 November 2026)

- Source: Microsoft Store listing 9P7Z6Q9B6127 (publisher Kongy Labs LLC, released 29 October 2026, version 1.0.17) and kongylabs.com/apps/reddraft/. No ratings yet.
- Windows 10 version 1809 or later, x64 only. No Mac, iPad or browser version stated.
- Price US$49.99, shown as 50% off US$99.99 with the promotion ending 30 December 2026. Re-check the meta line after that date. The store also offers a free trial; its length isn't stated.
- Measurement: sets a sheet scale or calibrates from a known dimension; lengths, perimeters, areas, angles and counts. Neither page mentions totals, a schedule or CSV export, so the label is "length, area, count", not "with takeoff".
- Compare: "overlay comparison of two sheets" appears only in the store description, so that cell links to the store page. The store page renders with JavaScript, so the text-fragment link may not highlight.
- Not tested hands-on; everything is from the developer's own listing.

## Tools 4 All SVG Editor — added (checked 15 November 2026)

- Source: tools-4all.com/svg-editor and the editor's own scripts. Not tested hands-on with a drawing set.
- The site owner reports the developer fixed earlier performance problems and that it is now fast enough for AEC drawing sets. The developer is interested in AEC use. The page itself says it keeps panning and zooming fast "even with tens of thousands of shapes".
- Placed under Reading, notes and sketching, beside Concepts: it is an illustration tool first, not a markup app.
- Opens PDF (one page, or all pages as the pages of one drawing), DXF and HPGL plot files, among many design formats. Exports SVG, PNG, JPEG, WebP and PDF.
- Measure tool: length, area and angle in the document's or rulers' units (px, mm, cm, in, pt, pc). No drawing scale or calibration found, so the measure cell is "no". Revisit if it gains a scale.
- iPad cell "partly, in browser": the page says it edits full screen on phones and desktops; not tried on an iPad.
- Marked as a newcomer at the site owner's call.

## PDF Annotator — added (checked 16 November 2026)

- Source: pdfannotator.com/en/, /en/how (feature list), /en/shop and /en/aboutus. GRAHL software design, near Munich; PDF Annotator 1 released January 2005; measuring and dimensioning added in version 7 (2018); version 10 released 2025.
- Windows only ("designed for computers running Microsoft Windows"). No Mac, iPad or browser version.
- Measurement: preset or custom scales, or the scale taken from a known dimension; distances, perimeters, areas, angles, plus dimension objects saved in the PDF. No count tool, totals or measurement export mentioned, so the label is "length, area", not "with takeoff".
- No shared review (file-based: save to PDF, email) and no document comparison anywhere on the site.
- Price US$79.95 per user (1–4 users), perpetual, one-time; two years of upgrades and support US$39.94; volume tiers down to US$23.95 at 1,000+ users. 30-day trial; 60-day money-back guarantee.
- Listed under General PDF editors (page tools, stamps, merging), not as a newcomer.

## Protakeoff — added (checked 16 November 2026)

- Source: protakeoff.org home, /pricing, /download and /compare/bluebeam-alternative. The site renders with JavaScript; a plain fetch returns only page titles, so the text was read in a headless browser. Text-fragment links may not highlight.
- Protakeoff LLC. Version 0.1.31 (November 2026); "© 2026". No launch date stated; the 0.1.x version marks it as new, so it is a newcomer.
- Windows 10+ x64; macOS 12+, Apple Silicon and Intel builds. The download page tells Mac users to run `xattr -dr com.apple.quarantine`, which suggests the Mac build isn't notarized; noted on the page.
- Measurement: per-sheet or per-region calibration, lengths, areas with cutouts, counts, AutoCount, priced assemblies, PDF/Excel/CSV export → "with takeoff".
- Team cell is "part": the Team plan lists "Real-time team sync" and a shared template library, but nothing says markups are shared or reviewed live.
- Compare: blue/red overlay of revised sets.
- Price: Solo US$13/month or US$120/year; Team (6 seats) US$76/month or US$500/year; 30-day trial, no card. Volume pricing above 30 seats by email.
- It's a takeoff/estimating app more than a markup tool; the maker's own FAQ says it doesn't replace Bluebeam's review role. That line was taken off the page at the owner's request (16 November 2026).
- Also ships an MCP connector for ChatGPT, Claude or Antigravity (new in 0.1.31); not mentioned on the page.
- Not tested hands-on.

## Groundbook — added to AI drawing checkers (checked 17 November 2026)

- Source: groundbook.ai home, /pricing/, /security/, /integrations/, /about/, /sample-plan-review-report/ and /learn/ai-assisted-and-manual-plan-review/ (suggested by the owner). Matter0, Inc., San Francisco and Seattle. Site renders with JavaScript; read in a headless browser.
- Checks: cross-discipline conflicts, drawings against specifications, your own QA/QC or permit checklists, and state and local codes and amendments, citing each code section. Also sells takeoff, submittal review, overlay, back check and site plans; not on the page.
- Price: drawing pages $1 each, reference drawing pages $0.25, specs and other documents $0.05; $100 minimum per project; first eligible project free; cross-file conflict and code checks priced on top (no figure published); exact quote before payment. Prepaid credits from $20, bonus up to 15% on large packages. No seats.
- Imports from Bluebeam Studio (firm needs a Core, Complete or Max subscription), Autodesk Construction Cloud, ProjectWise, SharePoint, Google Drive, Box, Dropbox, Egnyte, Fieldwire. Accepts PDF and DWG.
- Output: findings linked to the source sheets in the app, plus a downloadable review log. The app has an export, but the site doesn't say in what format (likely marked-up PDFs). The page says only that findings "can be exported", at the owner's request; it doesn't claim Bluebeam markups.
- Privacy: project data not used to train models, including by its AI providers; hosted on AWS in the US; deleted data recoverable for 90 days, then removed.
- The /learn comparison article (9 direct matches, 8 partial, 100 further observations against one manual plan check) is the vendor's own editorial comparison, not an independent benchmark; not cited on the page.

## Open PDF Studio — updated (checked 17 November 2026)

- New site: open-aec.com/en/open-pdf-studio/ (v2026.47.0). Website link now points there, with GitHub as Source.
- Web cell changed to yes: the app runs in the browser and the file stays on the computer. The FAQ says the web version runs on an iPad too; iPad stays "no" because the column is for the main app.
- Licence LGPL-3.0. Compare now shows additions green, removals red, with a list of changes. Markups are standard PDF annotations with author, status and replies (no live shared review, so Team stays "no").

## Archiboost — added to AI drawing checkers (checked 19 November 2026)

- Source: archiboost.ai home, /qaqc, /pricing and /blogs/archiboost-raises-6-2-million. Archiboost AI, San Francisco; incorporated March 2025; co-founders Georgios Kontominas, AIA (CEO) and Vasu Jogani (CTO). $6.2M pre-seed and seed, announced 3 November 2026.
- Checks: cross-sheet coordination, code and accessibility, specifications and schedules, firm standards, each finding citing its source.
- Intake: manual upload, or connect from Autodesk Forma or Procore. The site also lists Revit, Autodesk Docs, Bluebeam, Newforma, SharePoint, Google Drive and Outlook as integrations, without saying how each is used, so the page names only Procore and Forma.
- Output: findings marked up on the documents, with Assign and "Open in Revit" actions. No Bluebeam markup or Excel export is stated, so the page doesn't claim one.
- Price: not published ("We'll scope a plan with you") → "priced through sales". No trial mentioned.
- Privacy: "Never trained on your data"; SOC 2 Type II; AES-256 at rest, TLS 1.3 in transit.
- Also sells Project Copilot, Construction Administration and a Detail Library; not on the page. Vendor claims (550,000+ sheets reviewed, up to six times the issues of manual review) not cited.

## Full review (19 November 2026)

- Every tool and the sections below the matrix re-checked against vendor pages, rendered in a headless browser with billing toggles clicked. Changes are in the git history for this date.
- PDF Studio is now Xodo PDF Studio (qoppa.com banner: "Qoppa PDF Studio is now Xodo PDF Studio!"), sold by subscription or a US$240 perpetual licence with three years of updates.
- Project Blueprint moved to projectblueprinthq.com. One licence now covers any two computers, Mac, Windows or Linux (Linux in beta), so the earlier "Mac and Windows licensed separately" above is out of date. Maker is Blueprint Labs Ltd, Auckland. Only overlay compare is documented now, so "blink or swipe" was removed.
- PDFelement prices are promotional and moved between 12 and 19 November; re-check before relying on them.
- Not re-confirmed: REVIFF's "no watermark" (no longer stated on its site); Acrobat help pages (403 to automated tools); Pro Lifetime of PDF Expert including the construction toolset.
- Autodesk renamed Construction Cloud to Autodesk Forma and Docs to Forma Data Management on 24 March 2026; the AI checker and platform text now uses the new names.

## RevB (checked 27 November 2026)

- Maker: the footer says "revb.com.au (SIMPLEAUDITS), Queensland Australia",
  ABN 91 182 913 041. No people are named. The site gives no launch date.
- Platforms: browser only. The install page says it installs as a web app in
  "Chrome or Edge. On Windows or Mac", and that it "RUNS from our website". So
  the Windows and Mac cells are no, as for PDF Measure. iPad and Linux are not
  mentioned. Safari "can't install web apps yet", and nothing says whether the
  browser app works on an iPad.
- Measure, team review and compare start on Basic (A$12.99 a month), so they
  are marked as partly. The free tier only views and combines PDFs.
- The homepage markup includes a "Down for maintenance … Signing in is paused"
  banner that the page's own script appears to toggle. It may have been hidden.
- Prices are in Australian dollars, billed monthly, with no annual plan shown.
  The length of the free trial isn't stated.

## MARKIFF (checked 28 November 2026)

Suggested by the maker, AEC DX Labs (described on the site as "an
architectural designer's research project in Tokyo"). Every claim was checked
against markiff.com:

- Version 1.0.0.0, released on the Microsoft Store on 27 November 2026, per
  markiff.com/changelog. The Store page returned only its title to a fetch,
  so the Windows mark links to markiff.com instead.
- "It does not run on Mac or in a web browser." Linux and iPad aren't
  mentioned.
- Measurement: "Calibrate, Length and Polylength need no account"; "Area,
  Count and the other measuring tools are Beta". Beta features are free, with
  a one-time email and 6-digit code that registers the PC to an AEC DX Labs
  account. Beta "may change", and nothing says it will stay free.
- Team review is a no: markups carry status, assignee, due date and replies,
  and the review exports to PDF or Excel. The site says "MARKIFF isn't a CDE".
- Compare is a no: the site points to REVIFF for comparison.
- The site isn't consistent about Visual search: one list calls it core, but
  "Adding matches as a Count is Beta". The page describes the Beta part.
- DXF blocks are listed under the Tool library, which is Beta, so the page
  treats them as Beta too.
- MCP: Claude Desktop and ChatGPT desktop (Codex) are marked "Tested", and
  "Ordinary ChatGPT chat is not supported." The connected AI app receives
  "the markup list, page text and pictures of parts of pages".
- The Terms and EULA on account.aecdxlabs.com weren't read, so commercial use
  rests on the home page: "free, for personal and commercial use".

## OpenRevu (checked 30 November 2026)

Read from the README and pyproject.toml at github.com/vineetpadia/openrevu:

- Version 0.4.0, a beta. Licence AGPL-3.0-or-later, "required" by PyMuPDF.
  No website, only the GitHub repository. "OpenRevu is not connected to
  Bluebeam, Inc."
- Platforms are "partly", labelled "from source": the README says "Download the
  file for your system from the Releases page", but the Releases page says
  "There aren't any releases here". Installing needs Python 3.9+ and
  `pip install`. The README also says "Nobody has used the window by hand on
  macOS or Windows." Revisit when a packaged release appears.
- Measurement: calibration or ratio, per page and per viewport; length,
  perimeter, area with cut-outs, volume, diameter, angle, counts grouped by
  name; Fill finds a room's area from its walls (needs numpy and scipy).
  Measurement summary and CSV export, so "with takeoff".
- Team review is a no: status and replies, a CSV export and a Markup Summary
  PDF. "Real-time collaboration" is listed under Known limits.
- Compare is a yes: pairs sheets by number or position, reports changed share
  and added or removed words, and makes an overlay PDF (red old, blue new)
  plus a CSV. Comparison "works on rendered pixels and words".
- Not mentioned on the page: OCR, PDF/A, signatures, redaction, Python
  scripting and the `.btx` caveat (the format is undocumented, so the import
  is untested against every Bluebeam version).

## Cota PDF — added (checked 7 December 2026)

Read from the README at github.com/robexe7/cotapdf, its Releases page and
cotapdf.com:

- One developer, Robexe. MIT licence. Its own PDF engine written in Rust, not
  built on MuPDF or PDFium. v0.1.0 released 6 December 2026, v0.1.2 on
  7 December, so it is a newcomer.
- Platforms: the v0.1.2 release notes list a Windows installer (x64 and
  ARM64), Windows portable builds, a macOS universal `.dmg` (Apple Silicon and
  Intel), a Linux x86_64 AppImage and an Android arm64 APK. The release asset
  list didn't load in the fetch, so the file names come from the notes.
  cotapdf.com doesn't mention Linux; the README and release do.
- The Mac build is unsigned ("Unsigned ad-hoc build: on first launch,
  Right-click → Open"). Noted on the page.
- Placed under General PDF editors: in-place text editing, forms, signatures
  and page organization, beside the drawing tools.
- Measurement (desktop only): calibration, or scale detected per sheet or
  zone from `/VP` viewports, graphic scale bars and title blocks; distance,
  polyline, area and perimeter, counts; grouped totals in a Measure List with
  CSV export → "with takeoff". Snaps to endpoints, intersections, midpoints
  and edges. Layer (OCG) toggling.
- Android: stylus notes and highlighting with palm rejection; on-tablet
  measurement is listed under "Coming next". iPadOS is planned.
- Team review is a no: offline, no accounts, no shared review. Compare is a
  no: no revision comparison on the site or in the README.
- Not on the page: the maker's benchmarks against MuPDF and PDFium (their own
  figures, not independent).
- Not tested hands-on.

## Twelve newcomers and Helonic — added (checked 27 December 2026)

Read from vendor pages and READMEs. None tested hands-on. All are under Built
for drawings except Helonic, which is an AI drawing checker.

- **DraftPlanar.** US App Store listing (a stored copy from 30 October) for
  prices; French listing (1 December) for features and version 1.6.1. The US
  listing shows "Pro Monthly" at $19.99 and "DraftPlanar Pro Monthly" at
  $24.99 without saying how they differ. Re-check prices.
- **Markset.** Version 2026.48.21, from Incus Software LLC, built on Open PDF
  Studio, which is also listed. A Mac version is planned.
- **PDF Markup Tool.** Version 0.2.1. No revision comparison or count tool
  found on the site. Collaboration is an invitation-only online beta.
- **Planspector.** The pricing page puts takeoff and compare on every plan;
  the maker's own blog says they need a paid one. The page follows the pricing
  page. Prices are in rupees; the US dollar figures come from the blog.
- **ScotCalc.** Published 8 December 2026. No comparison or shared review
  mentioned.
- **Toccobird.** Version 1.3, 23 November 2026. No purchase prices found.
- **Clankoot Studio.** Part of a wider contractor workspace. Plan prices not
  checked.
- **OpenDraft.** README at v0.1.1, last commit 22 October 2026.
- **pdf2takeoff.** AI counting runs through its command line and agent tools
  only; the browser version is "coming".
- **Redline PDF.** Runs in the browser and installs from there. It also shows a
  Microsoft Store badge, but nothing says that is a separate Windows app, so
  the Windows cell is no, as for RevB.
- **SheetForge.** README at v0.1.1; a v0.1.2 tag exists. Mac and Linux are
  "partly, untested": "nobody has launched them".
- **Xenmark.** Free projects are deleted after a 7-day grace period; Plus
  archives stay 180 days and Pro 365.
- **Helonic.** Articulate AI, Inc. No prices published, and no statement on
  model training.

Held back: Drawbridge (drawbridge-app.com returned an error), PlanForm (Store
listing too thin), My Markups (built around cabling and fire system pins),
OpenPlan Studio and MarkupCraft (not re-checked).

## Caliper and OpenRevu — updated (27 December 2026)

- Caliper 2.7 adds iPad (iPadOS 26) and Android tablets (Android 14). US$195
  one-time per platform, up from $149.99. The site no longer says what still
  works after the trial, so that sentence came off the page.
- OpenRevu 1.0.0, released 14 December 2026, has packaged builds for Windows
  x64, Apple Silicon Macs and Linux x86-64, so the platform cells are now yes.
  Peer review (beta) syncs new shapes, notes, text and ink between up to eight
  computers on a LAN or VPN. Existing annotations and measurements stay local.
  This replaces the 30 November entry above.

## Full review (27 December 2026)

Every matrix entry re-checked against a vendor page, store listing or README.
Some pages were stored copies up to a few weeks old. Changes are in the git
history for this date. Not tested hands-on.

- PDFelement: the page lists each plan at two prices about $10 apart; the lower
  is taken as Windows only. A Christmas sale was running; re-check in January.
- Deta: the $17 Studio plan is gone from the pricing cards, though the FAQ
  still names it. A Takeoff plan at $57.50 replaced it. Viewing a shared link
  without an account wasn't re-confirmed.
- PDF Expert: measuring needs Pro; Essential and the browser version lack it.
  Whether the one-time Mac license includes it is still unconfirmed.
- Trace 7.0 added an Ultra plan. The one-month Pro trial is no longer on the
  site, so it came off.
- RedDraft now totals takeoffs and exports Excel and CSV. The overlay is stated
  only in the store listing. The sale price was due to end 30 December.
- Open PDF Studio v2026.52.7: docs/features.md describes shared reviews from a
  shared folder with live markups, so Team is now yes.
- InspectMind raised its prices in December. The $130 minimum is $100 plus $30
  for one code. Pro and Max include three codes.
- UpCodes Plan Review: "early access" came off. Nomic's comparison page says it
  is generally available on Enterprise; UpCodes' own page doesn't say.
- Not re-confirmed: Master PDF Editor's $79.95 price (purchase page
  unreachable), Xodo's three years of updates, PlanDiFy's compare (not on its
  home or help page), Tools 4 All's PDF and DXF import (not on its page),
  InfraCAD's per-sheet prices, and the detail in the Archiboost, Procore,
  Fieldwire, Newforma and Revizto notes, checked only through search results.

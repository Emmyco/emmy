ST. MICHAEL'S INTERNATIONAL SECONDARY SCHOOL
OFFLINE RESULT MANAGEMENT SYSTEM — VERSION 8
================================================

VERSION 8 CHANGES
- Increased individual result card print font sizes for improved parent readability.
- Kept the individual report designed for a single A4 portrait page.
- Preserved the existing IndexedDB database name, version, stores and record structure; no data migration or reset is performed.

VERSION 5 CHANGES
- Individual report card print layout is designed for one A4 portrait page.
- Parent/guardian signature line has been removed from the report card.
- Student passport, subject scores, term summary, affective/psychomotor ratings, attendance and teacher/principal comments are retained.
- Broadsheet printing remains separate from individual report cards.

CONTENTS
- index.html: application page
- styles.css: layout and print styling
- app.js: application logic and IndexedDB database
- st-michael-archangel.webp: supplied Saint Michael artwork used in the app header and printed report headings
- manifest.json and sw.js: installability and offline caching
- start_windows.bat: starts a local server on Windows
- start_mac_linux.sh: starts a local server on macOS/Linux

REQUIREMENTS
- A recent version of Google Chrome or Microsoft Edge
- Windows, macOS or Linux computer
- Python 3 for the simple local server launcher (no internet is required)

INSTALLATION (WINDOWS)
1. Extract the ZIP file to a permanent folder, for example Documents\StMichaelsResults.
2. Double-click start_windows.bat.
3. Your browser should open http://localhost:8000.
4. Keep the black command window open while using the system. Closing it stops the local server.
5. Bookmark the local address if desired. Use the same computer, browser profile and address each time.

INSTALLATION (MACOS / LINUX)
1. Extract the ZIP to a permanent folder.
2. Open Terminal in that folder.
3. Run: chmod +x start_mac_linux.sh
4. Run: ./start_mac_linux.sh
5. Open http://localhost:8000 in Chrome or Edge. Keep Terminal running while using the app.

OFFLINE USE
The app itself requires no internet connection. It is served from your own computer at localhost. After first opening, its files are also cached by the browser service worker. Continue to use the same local address and browser profile.
Do not open index.html directly with file://; use the local server launcher so the database and offline caching work consistently.

FIRST-TIME SETUP
1. Open Settings & backup and enter the school academic session and active term.
2. Add subjects under Subject management.
3. Register students under Students. Admission numbers must be unique.
4. Open Score entry. Choose class, student and subject, then enter CA (0–20), Test (0–20), Examination (0–60).
5. Upload an optional passport photograph in the student form. It is stored with the student record and appears on the individual report card.\n6. Use Skills & conduct to record affective ratings (attentiveness, obedience, honesty, punctuality, neatness, cooperation, self-control, respect, responsibility and leadership) and psychomotor ratings (handwriting, sports, handcraft/practical skills, drawing/creativity, tool use and coordination). Enter days opened and present; days absent is calculated. Add teacher and principal comments. Ratings: 5 Excellent, 4 Very Good, 3 Good, 2 Fair, 1 Needs Improvement. Leave an area blank if it was not assessed.\n7. If a score already exists for the same student, subject, session and term, saving updates that record rather than creating a duplicate.
8. Use Reports to preview individual report cards, term broadsheets or a three-term cumulative broadsheet. Individual report cards are formatted as a compact A4 portrait page and include attendance, affective and psychomotor ratings, teacher/principal comments and a three-term summary. Parent/guardian signature is not printed. Class and cumulative broadsheets remain available separately. The Print / Save as PDF button opens the browser print dialog; select a printer or Save as PDF.

GRADING SCALE
A1 75–100; B2 70–74; B3 65–69; C4 60–64; C5 55–59; C6 50–54; D7 45–49; E8 40–44; F9 0–39.
This scale is configurable only by changing app.js. Confirm it against the school's approved grading policy before official use.

BACKUP
1. Open Settings & backup.
2. Click Download backup.
3. Store the downloaded JSON file on a secure USB drive or approved school storage.
4. Back up regularly, especially after entering new scores and at the end of each term.
A backup contains personal student information. Restrict access and protect it appropriately.

RESTORE
1. Open Settings & backup on the target installation.
2. Click Restore backup and select a JSON backup created by this app.
3. Confirm replacement of current data.
4. Check students, subjects and sample reports after restoration.
Restoring replaces current app records. Export a backup of current data first if you may need it.

IMPORTANT DATA AND SECURITY NOTES
- Records are stored in the browser's IndexedDB database on this computer, not on a central server.
- This starter application does not include user accounts, passwords, encryption, multi-computer synchronization or automatic cloud backup. Anyone with access to this computer/browser profile may be able to access records.
- Do not clear browser site data for localhost; that may erase the database.
- Use a dedicated, access-controlled school computer and operating-system login. Keep backup files secure.
- This is a starter implementation. Test it with sample students and scores before official use. Confirm school grading, report-card fields, ranking policy and data-protection requirements with school management.
- Class position is calculated from average of subjects with recorded scores; students without scores are unranked. Tied averages share the same position (competition ranking).
- No cumulative annual result or promotion decision is calculated in this version.
\nPASSPORT PHOTO AND ASSESSMENT\nPhotographs are embedded in the local database and included in JSON backups. Large photo collections make backup files larger. Use appropriate school consent and privacy procedures for student photographs. Skills ratings are teacher observations, not medical or psychological diagnoses.\n
VERSION 3 REPORTING NOTES
- Individual report cards display the selected term's marks, attendance and teacher observations, plus a three-term cumulative summary.
- Subject-by-subject cumulative mean is the mean of the terms in which a score exists. A missing term is shown as a dash and is excluded rather than treated as zero.
- Cumulative class positions are based on the mean of all subject scores recorded across all three terms. Confirm the school's official promotion and ranking policy before using cumulative positions.
- Attendance and comments are entered in Skills & conduct for each student, session and term.
- Affective and psychomotor ratings are educational observations. They should be completed by authorised teachers using consistent school-approved criteria.

VERSION 5 DESIGN UPDATE
- The supplied Saint Michael the Archangel artwork is included locally in the application.
- It appears as a framed school emblem in the main header and on individual reports and broadsheets.
- The artwork is cached by the service worker and remains available offline.
- The image is kept out of the score-entry forms so it does not distract staff from entering accurate records.

V7 UPDATE: The principal’s report-card comment is now generated automatically from the student’s average subject score, alongside the automatic class teacher’s comment. No manual principal comment entry is required. The principal comment is a general academic summary and should be reviewed by school leadership before issuing official reports.

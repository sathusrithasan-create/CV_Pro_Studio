CV PRO STUDIO - Separate User and Admin HTML
=============================================
1. Extract all files into the same folder.
2. Open PowerShell in that folder.
3. With Python installed, run:
   python -m http.server 8000 --bind 127.0.0.1
   (If necessary, use: py -m http.server 8000 --bind 127.0.0.1)
4. Open the following URLs in the SAME browser profile:
   User:  http://localhost:8000/CV-PRO-STUDIO-USER.html
   Admin: http://localhost:8000/CV-PRO-STUDIO-ADMIN.html
5. Create a local admin passphrase of at least 12 characters on first use.
6. Close other CV Pro Studio tabs before making admin changes.
7. Press Ctrl+C in PowerShell to stop the server.

Both pages use browser-local storage on the same origin. Data from a
different origin, browser, device or file:// location is not automatically
transferred. The admin passphrase is only a local convenience lock, not
server-side authentication. Do not use this edition for private multi-user
production administration. Encrypted backup export is included.
Mockup-driven UI edition: authentication resume artwork, data-driven dashboard,
CV gallery with previews, six-template selection, editor controls, analyzer and
matcher layouts, two-panel role library, profile and Admin sidebar/table search.
All records and analytical results come from local data. Illustrative template
samples are not saved. The generated mockups were references; controls and data
are adapted to existing features rather than copying fictional metrics.
The original storage scripts and analysis engines are unchanged. No new dependencies.
Tests: JavaScript syntax, mock DOM rendering, PDF/DOCX generation, original
10 regression tests, ZIP integrity. Full visual browser/mobile testing not completed.

GCE results update: A/L and O/L each use a Subject / Grade table in the
live CV preview, styled print, direct PDF and DOCX exports. Exam years and
existing subject/grade records are retained. No change to admin or storage.

Stream-filtered GCE results: choose the A/L stream before choosing subjects.
The subject picker prevents duplicates within each examination and uses a
separate O/L catalogue. Existing conflicting/unknown subjects are retained
in storage for correction but excluded from displayed/exported tables.
Existing A/L CVs need a stream selected before results appear. When two saved
rows have the same subject the first nonblank grade is displayed; manually
review any conflict. This is a CV subject picker, not exam eligibility validation.
Reference lists: Department of Examinations (A/L and O/L subject lists),
UGC 2025/26 admissions handbook (technology subject options).

Auto-fit table update: each A/L or O/L table now uses the natural width of
its longest Subject and Grade cells, rather than spanning the whole CV.
Long text wraps within the available width. Direct PDF uses measured text;
Word uses content-based column measurements and AutoFit. Other features unchanged.

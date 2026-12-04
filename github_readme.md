# Regular Pioneer Ministry Tracker

A lightweight, single-file, offline-ready web application designed specifically for **Regular Pioneers** to track field service time, door-to-door territory records, return visits, and Bible studies right in the browser.

Built with zero external dependencies—just a single self-contained HTML file (`ministry_tracker.html`) that works on phones, tablets, and desktops, with full JSON export/import support so you can save your day and pick up right where you left off next time in service.

---

## Key Features

### 1. Ministry Session Timer & Monthly Summary
* **Live Stopwatch:** Start, pause, resume, or reset your active service session at any time. Survives page refreshes while running.
* **Quick Time Adjustments:** Easily add or subtract `-15m`, `+15m`, `+30m`, `+1h`, or enter a custom `HH:MM` duration (for informal witnessing or past days).
* **50-Hour Pioneer Goal Tracker:** Visual progress bar and remaining-hours counter tailored to the 50-hour monthly Regular Pioneer goal.
* **Daily Session Log:** Log completed outings with optional notes and review your daily entries for the month.

### 2. Door-to-Door Record
* **Quick House-by-House Logging:** Record street/territory, house or apartment number, date, and conversation notes.
* **One-Tap Status Cycling:** Toggle between *Not at Home*, *Good Call*, *Follow-up Needed*, *Busy*, and *Do Not Call*.
* **Search & Filter:** Quickly filter records by status or search by street/notes when revisiting a territory.
* **Promote to Return Visit:** Convert a *Good Call* into a Return Visit with a single click.

### 3. Return Visits (RVs)
* **Detailed RV Cards:** Track name, address/phone, best day and time to call, publication/topic discussed, and your planned next question or scripture.
* **Log Visit History:** Use the **Log Visit** button to timestamp new conversation notes and update your next step without losing previous history.
* **Promote to Bible Study:** Move a progressing Return Visit directly into your Bible Studies list.

### 4. Bible Studies
* **Student & Lesson Tracking:** Keep track of each student, contact info, usual study day/time, current publication/lesson, and preparation notes.
* **Monthly Reporting Helpers:** Mark studies as **Conducted This Month** and increment session counts so you know your exact monthly study total at a glance.

### 5. Daily Export / Import & End-of-Month Reset
* **Portable `.json` Backups:** Click **Save / Export Day** at the end of service to download a dated backup file (`ministry-tracker-YYYY-MM-DD.json`).
* **Pick Up Where You Left Off:** Next time you go out in service—even on a different device—click **Load / Resume Day** to restore your exact timer, monthly hours, and records.
* **End-of-Month Summary:** Copy a clean text summary of your monthly hours, Bible studies, and return visits, then reset monthly hours for the new month while keeping all your RVs, Bible studies, and territory notes intact.

---

## Getting Started

### Option 1: Run Locally (No Installation Required)
1. Download `ministry_tracker.html` from this repository.
2. Open the file in any modern web browser (Chrome, Safari, Firefox, Edge).
3. *(Optional)* Add it to your phone or tablet's **Home Screen** for an app-like experience.

### Option 2: Host on GitHub Pages
1. Fork or upload `ministry_tracker.html` (renamed to `index.html` if desired) to a GitHub repository.
2. Go to **Settings → Pages** in your repository.
3. Under **Build and deployment**, select your branch (e.g., `main`) and root folder (`/`), then click **Save**.
4. Share the generated GitHub Pages URL with other pioneers!

---

## Privacy & Data Storage

* **100% Private & Local:** No accounts, servers, analytics, or cloud databases are used. All data stays strictly in your browser's `localStorage` and in the `.json` backup files you choose to export.
* **Backup Tip:** Because browser storage can be cleared if you clear site data or switch devices, using the **Save / Export Day** button after each day in service is recommended.

---

## License

This project is open-source and free to use, modify, and share with fellow pioneers.
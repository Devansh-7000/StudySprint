# StudySprint – Smart Study Planner

IAIB 2026 screening project. StudySprint turns daily study logs into clear feedback and reminders. It runs fully in the browser: no login, no server, no account. All data is saved in the browser's `localStorage` and never leaves the device.

- **Live app:** _paste your live link here_
- **Demo video:** _paste your unlisted YouTube / Drive link here_

## The problem it solves

Students often don't know where their study time goes, which subjects get the least attention, or which need more revision. StudySprint shows all of that on one dashboard and nudges the student with timely alerts.

## Mandatory features (F1–F6)

| # | Feature | How it works |
|---|---------|--------------|
| F1 | Add an entry | Form with date, subject, minutes and confidence (1–5). Rejects blank fields, zero or negative minutes, decimals, more than 1,440 minutes, future or impossible dates (e.g. 31 Feb), and a missing confidence rating. Errors show inline. |
| F2 | Saved history | Every session is listed newest first and kept in `localStorage`, so it survives a refresh or reopening the browser. |
| F3 | Edit and delete | Edit loads a session back into the form; delete asks for a second tap to confirm. Totals, chart, progress bar and alerts update instantly. |
| F4 | Filter and search | Filter by subject and by From/To date, plus a keyword search box. Shows how many sessions match and their total time. |
| F5 | Goal and dashboard | Weekly goal (hours), total hours in the last 7 days, study time per subject (bar chart), weakest subject card, and a progress bar towards the goal. |
| F6 | Smart alerts | "You haven't studied Science for N days. Time to revise it!" (appears at 3+ days, disappears after a new session), "You're X hours short of this week's target." (calculated from the current week's total), plus a low-confidence alert and a target-reached message. |

## Bonus features

- **Focus timer:** countdown (default 25 minutes) with Start, Pause/Resume and Reset. When it ends, or when you press "Send to form", the minutes and today's date are filled into the log form.
- **Exam countdown:** optional exam name and date; a header badge shows the days left.
- **Study advice:** simple local rules (no AI, no API key) that suggest which subject to revise next and how many minutes per day are needed to reach the weekly goal.
- **Study streak:** consecutive days with at least one session.
- **Backup:** download a backup file, copy it to the clipboard, or restore from a backup file.
- **Sample data:** a one-click button loads fictional sessions (only when the history is empty, so it never creates duplicates).

## Rules used

- "This week" means the last 7 days: today and the 6 days before it.
- Weakest subject = the subject with the lowest most recent confidence rating (subjects tied at the lowest rating are all shown). It is only called weak when that rating is 3 or below; if every subject is rated 4 or 5, the card shows "All confident".
- Dates use the device's local time.

## How to try it (for judges)

1. Open the live link. No login is needed.
2. Press **Load sample data** in the Saved sessions list to see the dashboard, chart and alerts. The sample has Science last studied 4 days ago, so the Science alert appears.
3. Add a Science session dated today. The alert disappears.
4. Change the weekly goal in the blue banner and watch the progress bar and shortfall alert update.

## Run locally

Open `index.html` in a browser. The whole app (HTML, CSS and JavaScript) is in this single file.

## Tools and libraries used

- **Claude (Anthropic)** – AI assistant used to write and test the code
- **Google Fonts** – Bricolage Grotesque (the only external request; the app falls back to system fonts if it is blocked)
- No JavaScript frameworks or libraries. The chart is plain HTML and CSS.
- _Add any other tools you used, such as your code editor, GitHub Pages, and your screen recorder or video editor._

## Screenshots

_Add screenshots of the dashboard on laptop and phone here._

## Privacy

Only fictional sample data is used. Nothing is sent to any server. There are no API keys, passwords or secrets in this repository.

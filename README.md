# Driver Tech LogBook

A phone-friendly, voice-friendly version of the Medequip Drivers Log Book (GB Domestic Hours). Drivers can log their duty times, breaks and vehicle details by talking to their phone or with one tap, instead of filling in the paper sheet by hand.

This is a **trial version**. Current version: **v1.03** (shown at the bottom of the app).

**Open the app:** https://garyem.github.io/Driver-Tech-LogBook/
**Quick reference guide (PDF):** [Driver-Tech-LogBook-Quick-Reference.pdf](Driver-Tech-LogBook-Quick-Reference.pdf)

## What it does

- **Fill by voice.** The phone asks each question (registration, depot, on duty, breaks, off duty, notes) and the driver answers out loud.
- **Say one thing.** Quick updates during the day, like "on duty now", "start break", "end break" or "off duty half past four".
- **One-tap buttons.** On duty, Start break, End break and Off duty stamp the current time.
- **Works out the totals.** Break time, duty time and duty less breaks, for each day and the whole week.
- **Finger signature** for each day.
- **Save PDF** straight to the phone's Downloads: an A4 landscape copy laid out like the paper sheet, with space for the manager to check and sign.
- **Exceptions / Explanations** box with its own mic button: tap it and say what happened.
- **Share summary** by WhatsApp, email or Teams, and **CSV download** for the office.
- **New week reminder.** When a new week starts, the app asks the driver to save last week before starting a fresh sheet.
- **Past weeks.** The last 8 weeks stay on the phone so any of them can be saved or sent again.

## Getting started (drivers)

1. Open the link above in **Google Chrome** on your Android phone.
2. Tap Chrome's menu (three dots) and choose **Add to Home screen**. It then opens like an app.
3. The first time, enter your name in **Setup**.
4. When Chrome asks to use the microphone, tap **Allow**.
5. Tap **Help** in the app any time to see the quick reference guide.

## End of the week

1. Tap **Week**.
2. Check every day says **Yes** under Signed.
3. Tap **Save PDF**. It goes to your phone's **Downloads**.
4. Send the PDF to your manager within 7 days.
5. Tap **Start new week**.

## Things you can say

| Say | What happens |
| --- | --- |
| "on duty now" | Sets your on duty time to now |
| "start break" / "end break" | Starts or ends a break at the current time |
| "break twelve to twelve forty five" | Adds a break with those times |
| "off duty half past four" | Sets your off duty time |
| "reg A B 1 2 C D E" | Sets the vehicle registration |
| "based at Rotherham" | Sets where the vehicle is based |
| "note delayed by roadworks" | Adds a line to Exceptions / Explanations (or tap the mic on that box) |

While using **Fill by voice** you can also say "keep", "skip", "back" or "stop".

## Good to know

- **Voice needs a phone signal.** Speech is handled by Chrome's built-in speech recognition. The one-tap buttons and typing work without a signal.
- **Data stays on the phone.** There is no server, account or database. Entries are saved in the phone's browser storage. Clearing Chrome's site data, or switching phones, will remove them, so save the PDF each week.
- **Use Chrome on Android.** Other browsers may not support voice input. Everything else still works.
- **The page must be opened over https** (the GitHub Pages link) for the microphone to work. Opening the file straight from a phone's downloads usually blocks the mic.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app in one self-contained file. No build step, no dependencies. |
| `Driver-Tech-LogBook-Quick-Reference.pdf` | One-page guide for drivers, with callouts explaining each part of the screen. |

## Hosting

The app is served with GitHub Pages: **Settings > Pages > Deploy from a branch > main / (root)**. To update it, replace `index.html` and commit. Drivers get the new version next time they open the app, and their saved entries are kept.

## Version history

Versions go up by 0.01 for each update (v1.00, v1.01, v1.02 and so on). The version is shown at the bottom of the app, on the printed sheet, and on the quick reference guide, which always matches the app version it describes.

| Version | Date | What changed |
| --- | --- | --- |
| v1.03 | 7 Dec 2026 | Save PDF now builds the PDF inside the app, always A4 landscape like the paper sheet, and saves it straight to Downloads (no print screen). Mic button on the Exceptions / Explanations box. Quick reference guide checked against every app function and updated: Save PDF, Exceptions mic, Help and Download CSV. |
| v1.02 | 6 Dec 2026 | Voice: "no" is recognised much more reliably (accepts common mishearings and checks the phone's 2nd and 3rd guesses). Tap buttons under each spoken question: Keep, Now, No, Skip and Stop. Fixed "none" not working for breaks, and "finished" stopping the whole flow. Version number shown in the app and on the printed sheet. Quick reference guide updated to show the tap buttons and the app version. |
| v1.01 | 6 Dec 2026 | Quick reference guide PDF added, with a Help button in the app and a link in the footer. |
| v1.00 | 6 Dec 2026 | First release: voice and one-tap entry, daily signatures, week view, Print / Save PDF, share summary, CSV download, new week reminder and past weeks. |

## Feedback

This is a trial. If something doesn't work, isn't clear, or you'd like it to do something else, please let Gary know.

---

&copy; GaryM 2026

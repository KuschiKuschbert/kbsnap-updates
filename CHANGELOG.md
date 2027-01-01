# What's new in KBSnap

Newest first. Every version is named after an event in Norse mythology, in the order of the old stories: from the making of the world to Ragnarök.

## 2.17 Ragnarök

- **Opening a newer KBSnap never costs you the one that works.** The new one gets ready first (about 20 seconds, with a small message). Only then does the one that was running close. If the new one is stopped or you tap **Not now**, the old one just keeps going. An update KBSnap fetched by itself waits the same way.
- **A simpler start.** KBSnap puts itself in its own folder once, a minute after it took over, and keeps the version before next to it. An ordinary start changes nothing on the PC.
- **No more check every 10 minutes.** KBSnap still starts with the computer, and after an error it opens itself again within seconds (3 times an hour at most). But if someone ends it by hand, it stays closed until the computer starts again or someone opens it.
- The downloaded file keeps Windows' "from the internet" mark.

## 2.16 Ragnarök

- **An update the antivirus refuses no longer stops KBSnap.** Before anything is changed, KBSnap checks that Windows lets the new version run. If not, the version you have stays as it is, and the KBSnap maker gets a note.
- **Going back is checked.** If a new version does not start, KBSnap makes sure the one before is really back, and says so plainly if it is not.
- **Every build is checked with Microsoft Defender before it goes out.**

## 2.15 Ragnarök (went out in 2.18)

- At lunch and dinner close, KBSnap asks Windows to wait for a readable ODM picture. If saving fails, show the shift numbers and try shutting down again. Helper screens keep a local copy only.

## 2.14 Ragnarök (went out in 2.18)

- Each screen remembers which part of the saved login bar worked. After a failed tap it waits for a cook. It skips failed targets for the rest of the day. If both fail, it waits for manual recovery. A slow recovery can clear the last miss.
- With automatic login on, the daily report shows the learned position and counts automatic and other recoveries separately. A blank or loading page no longer counts as success.

## 2.13 Ragnarök (went out in 2.18)

- All venues now email the KBSnap maker a masked picture of the saved login bar and its location when the ODM logs out. This defaults on and needs problem reports enabled and a signed-in sending account. Each screen tries once per logout, up to three times a day. Turn it off under **More settings > Email a masked ODM logout picture**.

## 2.12 Ragnarök

The ODM logs itself back in, and a second ODM screen at the venue sends no email.
- **KBSnap logs the ODM back in.** When the ODM shows "Last time you logged in with" and the grey bar with the padlock, KBSnap taps the bar, at any time of day. It waits until nobody has touched the screen for 10 seconds, taps at most 3 times a day and never within 3 minutes of its last tap. It never taps "Not your account?" or the X. If its tap does not work, or the ODM logs out again within 10 minutes, a red note on the screen asks a cook to tap the grey bar. Tapping the note hides it for 5 minutes. Settings, More settings: **Log the ODM back in by itself** (on by default).
- **The email says when the ODM was logged out.** A lost lunch says "the ODM was logged out at 11:53". If KBSnap could not log it back in, a quiet line at the end says so. On Mondays a line says how often it logged out last week and who logged it back in.
- **One screen sends, the others keep their ODM logged in.** Setup step 1 now asks "Does this screen send the daily report?". On a second ODM screen, tap **No, another screen sends it**: that screen sends no email, takes no pictures for the report and only keeps its ODM logged in. Its card by the clock says so. If the KBSnap maker's venue list already names it, setup says so on the first page. Settings, More settings: **Send the daily report from this screen** and **This screen's name** (for example Kitchen ODM 2).
- **The screen's name in the line for the Kitchen Book,** so the book can tell which screen sent a report.

## 2.11.1 Ragnarök

- **Send a picture of the ODM to the KBSnap maker.** The KB icon by the clock, More, Send a picture of the ODM to the KBSnap maker. One tap sends a picture of the ODM as it is now, with the words Windows read on it, from the venue's own email. It never taps the ODM. Use it while the ODM shows its login page, so KBSnap's next version can learn to log it back in from the real page. Nothing else changes for the chef.

## 2.11 Ragnarök

- **The line for the Kitchen Book now shows in the email,** as one small grey line just above the KBSnap line at the bottom. Gmail took the hidden copy of it out of the copy it delivers to the book's mailbox, so the book never got the numbers. The hidden copy stays too. Nothing else changes for the chef.

## 2.10 Ragnarök

The dinner email goes once service has settled, and catches the tail.
- **Settled send.** From Dinner picture from, KBSnap looks every 2 minutes. When the pass is clear and the meal count has not changed on 3 looks in a row, the email goes then, not at Send by. A docket or a higher count starts the 3 again. Never before Dinner picture from. Send by is still the latest time. Set Dinner picture from to 21:00 to send as close to 9 as service allows.
- **Quiet copies for the Kitchen Book.** From the dinner picture time, each readable count that is higher than the last goes to the book's own mailbox alone (Also send a copy to), never to the chef's inbox. The settled email replaces it, since the book keeps the newest. So a PC switched off at 21:10 still leaves a number.
- **A correction if service ran on.** After the email, KBSnap looks every 5 minutes until 22:00. Any rise updates the book quietly. A rise of 5 or more items also sends an "Updated:" email to the chef. A lower count never replaces it.
- **The screen switched off.** From the Dinner picture time, KBSnap takes the last picture as the computer closes and tries to send the email right then. If the screen goes off before service has finished, the email says PARTIAL.

## 2.9 Ragnarök

Every button can be found and pressed by a screen reader. Nothing changes on screen for the chef.
- **Screen readers and UI Automation.** Every button, link, tick box and time in Settings, More settings, Check everything, the last 7 days, the question boxes, Today's card and setup has a name and can be pressed. So can the time picker's hours and minutes and the x on each address.
- **The keyboard.** Tab reaches the addresses (Delete removes one), Today's x and Mark today closed, the setup links and the day's pictures. Enter or Space presses them. In the time picker the arrow keys move and Enter puts the time in. An orange ring shows where the keyboard is, only when a key is used.

## 2.8.1 Ragnarök

- **The venue's download has its right name.** 2.8 named Leichhardt's download with a hidden character on the end, so its link did not work. Nothing changes on the kitchen PC.

## 2.8 Ragnarök

The venue comes with the download. Nothing changes for the chef or for Leichhardt.
- **Each venue's Kitchen Book gives its own KBSnap,** named for the venue, for example KBSnap-leichhardt.exe. Opened on a new kitchen PC, it knows its venue and where the book's copy goes. Nothing to type.
- **Nothing is changed that was already set.** A venue typed in More settings or set by the KBSnap maker stays. More settings says where the venue came from.

## 2.7 Ragnarök

Step 1 of putting the kitchen's numbers in the Kitchen Book. Nothing changes for the chef.
- **Also send a copy to.** One address that also gets each daily report (and a late one), as a blind copy, so the chef's email looks exactly the same. Empty by default: then nothing changes. In More settings, beside the new **Venue** box.
- **The venue in the hidden data line.** Each report's line for a program now names the venue: `KBSnap data v1: pc=JVLEI132; venue=leichhardt; day=...`. Everything else in the line is as before.
- **Set by the KBSnap maker, not by hand.** The venue and the copy address come from the KBSnap maker's signed venue list, read soon after KBSnap starts and every 6 hours. Nobody changes the kitchen PC. Typed in More settings, they stay as typed.

## 2.6 Ragnarök

Easier setup, public holidays and a screen off all day (council, 9 Dec 2026).
- **Public holidays (Queensland):** under the weekday tiles in setup and in More settings, "Public holidays (Queensland): open on all 13. Kept each year." Each is open until you tap Closed, and the choice is kept by name, so next year's Christmas Day stays closed. Worked out by the same rules as the Kitchen Book. Open again today works on a holiday set Closed too.
- **Christmas Eve, evening only:** set Closed, KBSnap takes the lunch picture as usual, takes no dinner picture and sends the email at dinner time. The subject says "closed this evening", never DINNER LOST. The KB icon's menu has Open tonight after all.
- **Coming up:** two days before a public holiday the email ends with a quiet line: "Coming up: Christmas Day, Fri 25 Dec: closed, as set."
- **A public holiday left open with no ODM all day:** the email says "Australia Day: the ODM was not open all day, so no numbers", and how to set it Closed. No LUNCH LOST and no report to the KBSnap maker. A logged-out ODM is still LUNCH LOST.
- **Setup finds the ODM by its numbers:** Find the ODM reads the open windows and ticks the one that shows Current Shift Stats (SHOWS THE NUMBERS). One Next. It also keeps the program's name, for example Microsoft Edge.
- **A renamed ODM:** when its saved name finds nothing, KBSnap looks once at the windows of that program, quietly, never bringing one forward and never opening a second ODM while one shows the numbers. Exactly one showing them: the picture is taken, the email's subject starts CHECK and names the window, and Today's card says Check the ODM with one button, Use this window from now on. Two or none: ODM not found, as before. Never KBSnap's own report email.
- **The screen off all day:** the late email says when, from Windows' own record ("off from 21:42 Tue to 10:12 Thu"), not "may have been off". Today's card shows one quiet line about it for two days, with no "!". In the last 7 days, Closed that day marks such a day closed, says who and when, and can be taken back. Two open days off in a row: one report to the KBSnap maker.
- Nothing new on the kitchen screen.

## 2.5 Ragnarök

By finger: the kitchen screen is a touch screen, so every window is sized for a wet finger.
- **The KB icon by the clock:** one tap opens Today's card, a tap closes it; two quick taps give the card too, never Settings over the dockets. The menu rows are taller.
- **Today's card:** 48 px buttons. Before lunch it says how last night went. After Send by with no email yet, an orange Send today's email now. Mark today closed is a quiet row at the bottom; a closed day says Closed today.
- **Settings:** 600 wide, today in one line in the header, every address in full with a one-tap x and Undo, the times as tiles with a picker (an hour, then a minute), Not saved yet on a changed time, Close and Save in a bar that never scrolls. Save says what it saved. It closes itself after 10 untouched minutes when nothing is unsaved.
- **More settings:** Sign out lives here and asks first. The ticks are 56 px boxes. Lunch service starts uses the picker.
- **The last 7 days:** opens on Last night, beside the week: the day's sentence and both pictures, bigger; a tap shows one big. The email column says sent, sent late, not sent or closed, and why only from what KBSnap kept. Close in the bar, Esc closes, and it closes itself after 10 minutes.
- **Questions:** the question is the heading. Where a slip costs the night's email (Close KBSnap, Mark closed, Sign out) the safe choice is on Enter and the button names the cost. The X on "Save the changes?" keeps the window open.
- **Setup and Check everything:** 48 px buttons in a bar, the picker on the time steps; Check everything fits at 150 % and says first who gets the test email.

## 2.4 Ragnarök (went out in 2.5)

- **Dinner sends the newest numbers.** From Dinner picture from KBSnap takes a picture every 2 minutes and sends the email at Send by with the newest one. It no longer sends early when the pass looks empty: on 5 Dec it sent 417 items at 21:05, and the ODM ended on 427. A lower number after the ODM starts again never replaces a higher one.
- **Turned off before Send by:** KBSnap takes one fresh picture as the computer goes off, even when it already has one, and the report goes when the computer is next on.
- The kitchen screen keeps the slim strip until Send by, whatever the pass shows. Settings, the setup steps and Today's card say "the newest goes at 21:30" instead of "when the pass is empty".
- **The kitchen screen stays clear unless a cook must act.** At dinner one quiet charcoal line: leave this screen on, nothing to do, sends by 21:30. When the email has gone, a green line: you can turn off the screen.
- **Before lunch: log in to the ODM.** If the ODM is logged out from half an hour before lunch service (11:00 for an 11:30 start; Lunch service starts is in More settings), an orange strip at the bottom says so. A tap hides it until half an hour before the lunch picture.
- **From half an hour before each picture, a problem is red.** On the ODM's own login page, or with no ODM open, a full note at the top: there are no dockets to cover. Anything else KBSnap could not read stays a taller strip at the bottom, never over dockets. A tap hides it for 5 minutes and KBSnap looks again at once; it looks every 2 minutes while a note shows.
- **No strip about the folded covers box.** KBSnap taps "<" itself. Only when that tap fails in the lunch window does a red strip ask someone to tap it.
- **One status everywhere.** The KB icon, its menu, Settings and Today's card read the same lines. A lunch picture with nothing read is never "On schedule": still trying in the window, then "Lunch numbers lost". Each line says who acts: Head chef, Cooks, Lost today or Nothing to do. Closed today has its own grey mark, never a tick. Yesterday's email that has not gone stays in view. An orange state on the icon has a mark now too, not only a colour.
- **Sign in again where you see it.** A stopped email sign-in shows on Today's card (its main button is Sign in again) and in Settings at 1, with Sign in again. On the kitchen screen one quiet line before 11:00 names the head chef.
- **The email says what was lost.** The subject reads "LUNCH LOST (ODM logged out)" when that is what KBSnap saw, and the email starts with a red box: what was lost and what to do next time. A number not read is in red.
- **Ask before losing work.** The Settings X asks to save changed times or addresses (it used to drop them). Closed today asks first. The two "now" buttons left More settings; they are still in the KB icon's More menu, which asks.
- One name for each thing: the Current Shift Stats numbers, ODM goes to dinner, Problem.
- Includes 2.3.2's clearer names below (held back to go out together).

## 2.3.2 Ragnarök (went out in 2.5)

- **Clearer names for the four times in Settings**, so a chef can tell what each one does:
  - **Lunch picture from** (was Lunch from): KBSnap starts trying for the lunch picture.
  - **ODM goes to dinner** (was Lunch ends): the minute the ODM switches to the dinner shift and its numbers go back to zero. The lunch picture is taken just before. It is not the end of lunch service.
  - **Dinner picture from** (was Dinner from): KBSnap starts taking dinner pictures.
  - **Send by** (was Last call): the email goes at this time with the newest picture. It is not last orders.
- The line under the times, the kitchen screen's waiting message, the log and the notes that say which time to change use the same names. The times themselves do not change.

## 2.3.1 Ragnarök

- **A covered ODM still gives its numbers.** KBSnap takes its pictures quietly, without touching the screen. If that picture shows nothing of the ODM and another window covers it, KBSnap brings the ODM forward for a moment, takes the picture again and puts the other window back. Edge does not draw a page that is hidden, so before, a covered ODM could give a dark picture with no numbers.
- **When the covers numbers are not on the ODM, the picture shows the whole ODM screen**, not a cut-out of where the box should be. So the email and See the last 7 days show what was on screen instead (logged out, another page, a pop-up), and what to fix.
- Today's card by the clock shows all of a long line, such as what to do when the lunch numbers could not be read. Before, the end was cut off.

## 2.3 Ragnarök

- **Today's card by the clock.** One click on the KB icon opens a card with lunch, dinner and the email: a tick when done, a dot while KBSnap is at it, ! when something needs a look, each with its numbers or what to do. "See the last 7 days" and "Open Settings" are right there. It closes when you click anywhere else.
- **"CHECK:" in the email's subject** when a picture is missing, a number could not be read or a number looks odd, so you see it in the inbox without opening the email.
- **See the last 7 days is a proper table.** One row a day, today on top: lunch and dinner items and kitchen minutes, the day's total and when the email went, all from covers.csv, with the 7 days added up underneath (minutes averaged by items). Tap a row, or use the arrow keys, for that day's pictures below. If covers.csv was changed by hand, the picture says what it read and what covers.csv says.
- **Works with screen readers.** Every box, time, tick, card and the Check everything list now says its name and what it shows, so Narrator and other screen readers can read KBSnap out.

## 2.2 Ragnarök

From the kitchen council's look at KBSnap.

- **"Items", the ODM's own word.** The number KBSnap reads is the ODM's "No. of Items", so the email, Settings and the notes now say items, not meals.
- **The email compares with last week.** "631 items today (lunch 214, dinner 417). Up 48 on last Saturday (583)." Monday's week adds the week before, and its average kitchen time counts a busy day for more than a quiet one.
- **Dates with the day's name**, like "Sat 5 Dec 2026".
- **Clearer dockets note:** "2 dockets were still open at 21:30, so the dinner numbers may not have them yet."
- **The kitchen screen messages start with WAITING, DONE or PROBLEM**, and a problem is red. While dinner is waiting, the slim strip is used until the pass is known clear, so no docket is covered. The sign-in strip only shows when the kitchen is quiet (before 11:00, or the hour after lunch).
- **The KB icon by the clock** has a tick when all is good and ! when something needs a look, not only a colour.
- **A shorter menu by the clock.** The everyday things first, the rest under More. "Send today's email now" and "Exit KBSnap" ask first.
- **A usual closed day that trades after all** (a function) still gets its numbers: KBSnap looks at the ODM once at dinner time and sends them if it shows items.
- **Lunch ends only moves by itself** once the same early reset is seen on two days, not after one odd reading.
- **A weekly "still running" note to the KBSnap maker**, so a venue that goes quiet is noticed. Turn it off with problem reports in More settings.
- Fixed: a setup stopped half way now opens again at the same step (before, it could count as finished). Fixed: no "sent late" email for a usual closed day when the computer was off.
- Settings shows just the version number. The data line at the bottom of the email is still there for a later reader, but out of sight.

## 2.1 Ragnarök

- **Step-by-step setup.** On a new computer KBSnap now opens a short setup instead of Settings: sign in, who gets the reports, which window is the ODM, how to open it, and when lunch and dinner finish. Each answer shows straight away what KBSnap will do, on a line through the day.
- **Finds the ODM for you.** Tap it in the list of open windows. KBSnap shows a picture of it and reads the covers numbers, so you know it is the right one.
- **Opens the ODM the way it is open now**, also as an Edge or Chrome app or with its shortcut. "Try it" opens it and says if it came up with the numbers or at the login screen.
- **Times from the kitchen's answers.** Tell it when lunch finishes and when the screen goes off; KBSnap works out the picture times, and says so if the answers don't fit together. It suggests the times it has already seen on this computer.
- **Closed days every week**, for example every Monday. On those days there are no pictures, just a short email at dinner time. "Open again today" in the menu still works.
- **Remembers where it got to.** A setup closed half way opens at the same step next time. Computers already set up never see it. "Set up KBSnap step by step" in the menu by the clock runs it again.

## 2.0.1 Ragnarök

- **Sending the day's email again keeps the lunch picture.** Before, "Send today's email now" after the evening email said lunch was "not captured".
- A setup note no longer shows twice in KBSnap's notes.
- **Each sent email is noted with Gmail's own number for it**, so a report that seems missing can be found. An email only counts as sent when Gmail confirms it properly.
- **A saved time that isn't a time** (for example after the settings file was edited by hand) now goes back to KBSnap's usual time, and KBSnap's notes say which one, so you can check it in Settings.

## 2.0 Ragnarök

- **Opens folded numbers on the real ODM.** If someone folds the covers numbers away, KBSnap taps "<" at the top right and opens them again, also with dockets right up against it, with an empty pass, and at any screen size or Edge zoom.
- **Learns your screen.** KBSnap remembers where the covers numbers and the "<" sit on your kitchen screen. If the window changes size, it learns again by itself.
- **Checks odd numbers.** If a number is far bigger than your kitchen usually does (for example 4170 meals instead of about 400), KBSnap takes the picture again. If it still looks wrong, the email says "Check this number on the picture".
- **Clearer messages.** Instead of "line not found", you now get "The covers numbers are folded away on the ODM. Tap < at the top right of the ODM to open them."
- **A picture even if the computer goes off early.** If the computer is shut down before the lunch or dinner picture, KBSnap takes it as Windows closes. The report goes when the computer is back on.
- **Check everything** always opens folded numbers, so you can see it work.
- **Reads small screens better.** The numbers are found when Edge is zoomed out to 67 % on most screens. If the writing is too small to read, KBSnap says so ("press Ctrl and 0") instead of guessing, and keeps the earlier good picture.
- **The version name** shows in Settings: "version 2.0 Ragnarök".
- **What's new** in the menu by the clock opens this list.

## 1.9.6 Fimbulwinter

- **Knows when you turn the computer off.** If it's usually switched off before the dinner email, Settings and Monday's email suggest an earlier Last call.
- **A last-moment dinner picture** when the computer is turned off before it was taken.

## 1.9.5 The Binding of Fenrir

- **An orange strip on the kitchen screen** when the email sign-in stops working, or nobody is signed in: "The email sign-in has stopped working: open KBSnap by the clock, press Sign out, then sign in again".
- **Safer updates.** A new version waits 2 hours before it reaches kitchen computers, so a bad one can be stopped.

## 1.9.4 Odin at Mímir's Well

- **An orange strip before lunch** when the ODM is logged out, closed or showing OFFLINE: "Please log in to the ODM and show Current Shift Stats".
- **Monday's email says how many reports went** last week, and which didn't.

## 1.9.3 The Mead of Poetry

- Clearer words in a few places: the sign-in hint fits, and pop-ups say "HAVE A LOOK".

## 1.9.2 Iðunn's Apples

- **See the last 7 days:** each day's meals, the week's total, and the lunch and dinner pictures.
- **Check everything shows the picture** it took, next to the numbers.
- **Closed today** in the menu by the clock: no pictures, just a short email.
- **Next and last report** on the status card, and today's meals when you point at the KBSnap icon.
- **Last week's numbers** at the top of Monday's email.
- **The log is in plain words.**

## 1.9.1 The Forging of Mjölnir

- Small fixes after the first sign-in tests.

## 1.9 The Building of Asgard's Wall

- **Sign in with your own Google or Microsoft account** to send the reports. KBSnap never sees the password.
- **Several email addresses** for the reports.
- **Updates itself**, away from service times, and goes back to the old version if a new one doesn't start.
- **Send an idea or something you noticed** to the KBSnap maker.

## 1.8 The Making of Midgard

- **Dinner waits for an empty pass**, from 21:10, checking every 2 minutes until the last call at 21:30.
- **"Please leave this screen on"** until the day's email has gone, then "All done".
- **Cleaner pictures:** only the covers box, without dockets beside it.

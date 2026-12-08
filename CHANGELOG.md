# What's new in KBSnap

Newest first. Every version is named after an event in Norse mythology, in the order of the old stories: from the making of the world to Ragnarök.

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

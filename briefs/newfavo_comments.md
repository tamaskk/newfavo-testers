# Mission: test the comments of newFavo (a Hungarian poll app) as a real user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall.
- THIS IS THE LIVE APP WITH REAL USERS. Everything you post is real. So:
  - Sign in with YOUR test account from `test_account.md` (the line with your PERSONA id).
    Never register a new account, never use any other account, never write the password in
    the report. If sign-in fails, report it and stop.
  - Work ONLY inside a private group you create yourself (see below). Never vote, comment,
    react, follow, report, chat or post anywhere in the public feed, on other people's polls
    or profiles. Reading the public feed is fine.
  - Never use the "Jelentés" / "Report" action on anything: open the menu, look at it, close it.
  - Keep every text short and neutral, for example "teszt komment 1". No real names, no links.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would, one change at a time (scroll, go back, another button).
- Budget: about 40 actions, then write the report. Stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to do
1. Sign in with your test account (e-mail + password): on the sign-in screen tap "Belépés jelszóval" (sign in with password) under the blue "Belépés" button, then type the e-mail and the password. Do not use the e-mail link: you cannot open a mailbox. Go through any first-run screens.
2. Create a private group (the groups / "Csoportjaim" part of the app), named "Teszt <PERSONA>".
3. In that group create a simple poll (two answers), title "Teszt kérdés <PERSONA>".
4. Open the poll's comments (the speech-bubble button). The comments drawer opens at about
   60% of the screen and can be pulled up to about 80%.
5. Check, with a screenshot each:
   - Write a comment: the first letter becomes a capital, also after ". " or "! ".
   - The newest comment is on top. Sending does not make the list flicker or jump.
   - Tap the heart of your comment: the count goes up at once, the heart fills. Tap again: back.
   - Long-press the heart: a bar with 5 emojis (❤️ 😂 😮 😢 😡) appears above it. Pick 😂:
     the 😂 replaces the heart. Close and reopen the comments: the 😂 is still there.
   - Pick the same emoji again: the reaction is removed. Pick another: it switches.
   - Tap the NUMBER next to the heart: a list of who liked it slides in from the right,
     inside the same drawer, with a back arrow top left. Go back with the arrow, open it
     again and go back with a swipe to the right.
   - Tap "Válasz" / "Reply" under your comment: the keyboard opens at once. Send a reply.
     The reply has its own heart: like it, react to it, open its likers list.
   - Long-press your comment text: a sheet with "Válasz" (Reply) and "Jelentés" (Report).
     Use "Válasz" once. For "Jelentés" only look at the reason list, then close it WITHOUT
     choosing a reason.
   - Open the emoji / GIF drawer next to the text field: nothing overflows (no yellow-black
     stripes), the text field stays visible.
6. Layout on THIS device: cut text, long names, buttons hidden by the keyboard, notch or
   home bar, large text sizes, dark mode contrast, right-to-left if your locale is.
7. Accessibility: when `screen.py` ends with an `accessibility check` line, look at those
   controls. Report each kind once: minor, unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`

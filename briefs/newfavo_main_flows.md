# Mission: test the main flows of newFavo (a Hungarian poll app) as a real user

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

## Your account
`test_account.md` has four lines: anna, malik, noah, clara. Use ONLY the line for your PERSONA:
- line anna: anna, grace, felipe, jonas, sven
- line malik: malik, lucia, mehmet, yuki, giulia
- line noah: noah, layla, ravi, amira, minjun
- line clara: clara, kenji, olga, mateo, wei
The app names of these four accounts are "Teszt " plus Anna, Malik, Noah or Clara. They are
the only "test accounts" below. If you are not sure that a person is one of them, they are not.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall.
- THIS IS THE LIVE APP WITH REAL USERS. Everything you post is real. So:
  - Never register a new account, never use another account line, never write the password in
    the report. If sign-in fails, try once more, then report it and stop.
  - Post ONLY inside a personal group you create yourself in this run. Never vote, comment,
    react, follow, boost, report or post in the public feed, on other people's polls, profiles,
    groups, communities or events. Reading them is fine.
  - The one exception to "never follow": you may follow the other three test accounts. Find them
    with the people search by their exact full name ("Teszt Anna", "Teszt Malik", "Teszt Noah",
    "Teszt Clara") and check the name on the profile before you tap follow.
  - Invite and message ONLY the test accounts. Never send an invite to all friends or followers,
    never sync contacts, never share outside the app.
  - NEVER create a community, never join one or apply to one: every community is shown to all
    users at once. Fill in its form, then leave without submitting.
  - Never buy or start anything paid or a trial. Never verify identity. Never change the
    account's name, e-mail, password or privacy, never delete the account.
  - Delete only the group you created in this run, never an older one.
  - Keep every text short and neutral, for example "teszt 1". No real names, no links.
- A blocked step is a finding, not the end of the test. Write it down, then go on with the
  next flow.
- Budget: about 90 actions for all six flows, about 15 each. Do not spend more than 20 on one
  flow. Always keep enough to write the report. Stop earlier only if the app crashes twice.
- Write everything under `results/<persona>/`. Nothing else.

## What to do
1. SIGN IN with e-mail + password: on the sign-in screen tap "Belépés jelszóval" under the blue
   "Belépés" button. Do not use the e-mail link: you cannot open a mailbox. Go through any
   first-run screens, skipping what is optional.
2. FEED (read only): scroll a few polls in "Neked", open Követés, the search and the side menu,
   open one poll's comments and close them. Do not vote.
3. GROUP: first follow the other test accounts (see Rules): only friends can be invited, and two
   accounts that follow each other should count as friends. Then switch to the private side. If an invite from a test account waits, accept it.
   Create a personal group named "Teszt <PERSONA>" (if the app refuses because of a limit, note
   the exact message and use an existing group whose name starts with "Teszt"). Invite one other
   test account. Open the member list and the group settings.
4. CREATE A POLL in that group: open the template picker, look at the templates, make a simple
   two-answer poll "Teszt kérdés <PERSONA>" and publish it TO THE GROUP. Check the destination
   before you publish; if it would be public, stop and report it. Then vote on it, look at the
   result and the statistics, and write one comment.
5. COMMUNITY (look only): open the communities tab, scroll the list, open one and go back.
   Open "create community", fill in the name and description, open its settings, then leave
   WITHOUT submitting.
6. CHAT: open the chats, start one with a test account (if none can be found, use your own
   group's chat), send "teszt 1", an emoji and a GIF, go back and check the list.
7. CLEAN UP: delete the group you created in this run. Check that it is gone from the list.
On every screen look for: cut text, buttons hidden by the keyboard, notch or system bars, large
text sizes, dark mode contrast, text in the wrong language. When `screen.py` ends with an
`accessibility check` line, report each kind once: minor, unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - A table of the seven flows: passed / failed / blocked / not tested, with the reason.
   - What you left behind in the live app (groups, invites, messages).
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`

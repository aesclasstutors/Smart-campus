I'll build a real campus server with a shared database for all phones, hook the app up to it, test it here, and package it for you to run.

I've built a working version with a real shared server, packaged as manik-smart-campus-server.zip. All 20 server checks passed here, covering roles, the out-pass workflow, the OTP flow and the file server. I couldn't test the phone screens or Bluetooth here, so try those on real devices first.

How to start it

Install Node.js (version 18 or newer) on a school PC or laptop.
Unzip the folder and run start-windows.bat, or ./start.sh on Mac or Linux.
The window prints an address like http://192.168.1.20:3000. Open it on every phone and tablet on the same Wi-Fi or on the PC's hotspot.

What it does now

Shared data: all phones use one database, so a warden's approval shows up on the guard's phone within about 5 seconds.
Role enforcement on the server: guards can't approve passes, and wardens can't check students out at the gate. Out-pass steps can't be skipped or forged.
PINs: these are stored hashed, with login lockout after repeated wrong tries.
Pickup OTP: the OTP is created and checked on the server. It's single-use, expires in 5 minutes, and allows 3 tries.
Offline entries: gate entries made while a phone is offline are saved on the phone and sent when it reconnects.

What you must do before real use

Change the PINs from 1111, 2222 and 3333 on first login.
Import the real students, guardians and vehicle list from the Link tab.
For real SMS, set DEV_OTP=0 and give it a gateway address with SMS_WEBHOOK. Until then the OTP shows on screen.
Back up data/state.json daily.

Remaining limits

Pass changes and OTP need the server: if the server is unreachable, they fail instead of queueing. Only gate entries queue offline.
Bluetooth: it needs HTTPS and Chrome, so plain http:// addresses on the school Wi-Fi won't allow pairing.
Phone access: the server only works while that PC is on, and phones can't reach it from outside the school network without extra setup.
Not built yet: staff attendance, WhatsApp approval links, overdue alerts, "Ask AI" and consent screens.

# CareLink

A prototype of a three-way elder safety network. When a senior falls, the family and a responder are alerted at once, and the response status comes back to the family. Built for INNOVATE INDIA Hackathon 2026, Round 2.

- Live demo: https://carelink-72404.web.app/
- Demo video: https://youtu.be/977jc3QRxUg
- Android app (APK): https://github.com/jeevith-mk/CARELINK-MVP/releases/tag/CARELINK

> Prototype only. This is not a medical or emergency device. Do not rely on it for real emergencies.

## The problem

Many elderly people in India live alone while their children live in other cities. A fall at night can go unnoticed for hours. A single panic button or a call to one contact is slow, passive and has no response loop.

## How it works

```
Senior phone                 Cloud                    Family / Responder / Doctor
accelerometer, steps, GPS -> Firebase Realtime DB  -> Android app screens and web pages
fall rule + 10 s cancel      (alert + live data)      Dispatched / Arrived goes back
```

1. The Senior phone reads its accelerometer, step counter and GPS every few seconds and classifies activity (still, walking, active).
2. A fall is a hard impact followed by stillness. A 10-second countdown lets the senior cancel a false alarm.
3. If not cancelled, an alert with location is written to the cloud.
4. The Family phone vibrates and sounds an alarm. The Responder marks Dispatched and then Arrived. The Family sees each step.
5. The web pages show the same live data, a map and separate chat threads for each pair of roles.

## What is real and what is simulated

| Real | Simulated or not included |
|---|---|
| Phone sensor data (accelerometer, steps, GPS, GYROSCOPE) | Responder and Doctor are other phones or browser tabs, not real clinicians |
| Fall detection rule running on the phone | Heart rate is not measured (a phone has no heart-rate sensor) |
| Cloud alert and live status | Detection works only while the app is open and the screen is on |
| Alarm and vibration on the Family phone | Database rules are open and there is no sign-in, so chats are not truly private |

## Tech stack

MIT App Inventor (Android app), Firebase Realtime Database (REST and JSON), Firebase Hosting, HTML, CSS and JavaScript (web dashboard), OpenStreetMap embed.

## Fall detection results (my own tests)
### Done in (Poco M7 5G and Samsung Galaxy M56 5G D77E)

Tested with a phone in a thick case dropped onto pillows from low height. No person was ever made to fall.

| Activity | Trials | Alert triggered | Notes |
|---|---|---|---|
| Soft drop, then left still | 10 | NO |NO FALSE ALARM |
| Walking while carrying the phone | 10 | NO | NO FLASE ALARM |
| Tapping the phone on a table | 10 | NO | NO FLASE ALARM |
| Sitting down quickly | 10 | NO | NO FLASE ALARM |
| Rotating quickly | 10 | TRIGGERED 4 TIMES | TRIGGER ALARM FOR UNREAL ROTATION |
| Spining the phone(low) | 10 | TRIGGERED 3 TIMES | FALSE ALARM DETECTED |
| Spining the phone(high) | 10 | TRIGGERED 9 TIMES | MOSTLY ACCURATE |


Thresholds used: impact above [25-30] m/s², then stillness for [10] seconds.
Since this is a prototype low accurate sensors are used just for reading purpose,for developed model high end sensors can be used for accurate result
This prototype primally focuse on three way one-on-one connection[senior-(doctor,family),doctor-(senior,family),family-(doctor,senior)]additionally a responder via realtime cloud database

## Try it

1. Open the live demo, choose a role, and keep the room code `demo`.
2. Or install the APK on Android (allow installs from unknown sources), enter the same room code, and choose Senior on one phone and Family on another.
3. Press Simulate fall on the Senior page, or drop the phone onto a pillow.
4. Try dropping the phone to trigger real time stimuli alert 

## Limitations

- Android may restrict sensors when the screen is off. A real product needs a native always-on service.
- A single impact threshold gives false alarms. A trained model on public fall datasets is planned.
- No authentication yet. Open rules are for the prototype only.

## Next steps

1. Sign-in and per-user security rules, then end-to-end encrypted chat.
2. A wearable (for example ESP32 with an accelerometer, or a smartwatch) and a real heart-rate sensor.
3. A machine learning fall classifier trained on public datasets.
4. A real pilot with volunteer families, and a partnership with a clinic or ambulance operator.

## Author

M.K. JEEVITH, first-year AIML student, Saveetha Engineering College.

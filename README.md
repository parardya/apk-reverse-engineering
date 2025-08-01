# APK Reverse Engineering Project – Tiny Scanner v8.5.6

This project involved reverse engineering and modifying the Android application *Tiny Scanner* to analyze its internal structure and bypass premium feature restrictions for educational purposes.

---

## Project Overview

Reverse engineering is the process of analyzing software without access to the original source code. This project aimed to:

- Decompile the Tiny Scanner APK using APK Easy Tool.
- Analyze the app’s internal files, including Smali code, XML resources, and AndroidManifest.xml.
- Identify key premium feature checks and licensing mechanisms.
- Modify the Smali code to unlock premium features and inject custom functionality (e.g., pop-up message).
- Rebuild, recompile, and test the modified APK on an Android emulator.

---

## Tools Used

- APK Easy Tool – decompiling, recompiling, and signing the APK.
- Visual Studio Code – analyzing and modifying Smali, XML, and Java files.
- LD Player / Bluestacks / Android Studio – Android emulators for testing.
- Android Debug Bridge (ADB) – for installing and debugging the APK.
- JADX – for viewing Java source code from APK.

---

## Key Steps

1. Decompilation: Extracted APK contents and source code for inspection.
2. Code Analysis: Studied app architecture, Smali files, and AndroidManifest.xml to locate subscription checks.
3. Modification: Altered Smali code to always treat the user as subscribed (premium unlocked). Added a pop-up alert message.
4. Rebuild & Testing: Recompiled the APK and tested the modified app on an emulator to verify functionality.

---

## Key Learnings

- Understanding the structure of Android apps (Smali, XML, manifest).
- Practical skills in reverse engineering and code modification.
- Importance of server-side validation for secure premium features.
- Using debugging and emulation tools to test modifications safely.

---

## Files in this Repository

- `APK_Reverse_Engineering_Report.pdf` — Full project report detailing the process.
- Source snippets and configuration files used during the project (if any).

---

> This project was performed solely for academic and ethical learning purposes.

---

Feel free to explore and reach out if you have questions or want to discuss mobile app security!

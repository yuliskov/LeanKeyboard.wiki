Install LeanKeyKeyboard on FireTV
=========

**Install LeanKeyKeyboard in less than 5 minutes without anything else than the FireTV itself.**

### How to:
 * Enable "ADB Debugging" and "Apps from Unknown Sources" in Developer Options
 * Install "ES File Explorer" from Amazon App Store (search for "Es File")
 * Download and install provided [apk](https://github.com/yuliskov/LeanKeyKeyboard/releases)
 * Connect via adb and issue following commands:  
`ime enable org.liskovsoft.leankeykeyboard.pro/com.google.leanback.ime.LeanbackImeService`  
`ime set org.liskovsoft.leankeykeyboard.pro/com.google.leanback.ime.LeanbackImeService`
 * Done
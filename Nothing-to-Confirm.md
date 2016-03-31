**- If u added a new account, this app will work after 7 days!!!**

**- If 7 days have already passed and u still have "Nothing to Confirm", this is a possible fix:**
  - Account > Force session refresh
    - if u get an error: Account > Login Again

**- If you extracted your account using the Original SDA or an Older version of SDA 47, verify if the app extracted the `"device_id"`**
  - Decript your .maFile
  - Open the file with notepad and find `"device_id":`
  - If that value is `"device_id":"ERROR"`, the SDA app failed to extract your device_id and you will not see any confirmations
  - Fix:
    - Use the SDA 47 to Extract your account again
    - Or [Extract your Account manually](https://github.com/hyt47/SteamDesktopAuthenticator-Mod-47/wiki/Manually-import-your-Steam-Account-from-Android)
--------------------

##Lost revocation code:
 - Scenario 1: if u have the maFiles Folder, you can try and decrypt the .maFile (if u added an encryption) using this app, 
    after that open the file with Notepad and search revocation_code

 - Scenario 2: if u have Backup Steam Guard Codes, you can remove your Authenticator using one of those codes
    (I didn't test this, it should work)

##Lost Backup Steam Guard Codes:
- get them again from steam

##Lost Steam Desktop Authenticator encryption passkey:
- Your Authenticator is gone, remove it from Steam

##I can't import my encrypted .maFile
- If you are not sure, if your account is encrypted, open the .maFile you want to import with notepad,
  and check if it contains random letters **= your file is encrypted**
- Check if your password was typed ok
- Your are missing the file "manifest.json" or that file doesn't contain encryption data:
  **if** encryption_iv="" **or** encryption_salt="" **= your Authenticator is gone**
  - If you have a backup of the "maFiles" folder, restore your account from there
  - or 
  - If you extracted your account from your Android Device, you can do it again
  - or 
  - Remove your Authenticator from Steam

##I can't import my .maFile that is not encrypted
- If you are not sure, if your account is encrypted, open the .maFile you want to import with notepad,
and check if it contains random letters **= your file is encrypted**
  - If you have a backup of the "maFiles" folder, restore your account from there
  - or 
  - If you extracted your account from your Android Device, you can do it again
  - or 
  - Remove your Authenticator from Steam

##I Lost my "maFiles: folder or ".maFile" or "manifest.json"
"manifest.json" is needed only if your data is encrypted
- If you have a backup of the "maFiles" folder, restore your account from there
- or 
- If you extracted your account from your Android Device, you can do it again
- or 
- Remove your Authenticator from Steam

##I Lost "manifest.json" and my account was not encrypted
"manifest.json" is not needed if your data was not encrypted
- copy "maFiles" folder, to desktop, Open the app and Import your account from desktop/maFiles select the ".maFile" > Done
- or 
- If you have a backup of the "maFiles" folder, restore your account from there
- or 
- If you extracted your account from your Android Device, you can do it again
- or 
- Remove your Authenticator from Steam

--------
--------

##Other situations:
- Your account is gone. **Don't lose your data!!! always make backups!!!**
- If you can't fix your Steam Desktop Authenticator and you can't remove it,
the only option is to send a ticket to Steam Support and say you lost your mobile authenticator and the revocation code.




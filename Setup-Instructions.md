**For Windows Vista, 7, 8, 10**
- Install [Microsoft .NET Framework 4.5.2](https://www.microsoft.com/en-us/download/details.aspx?id=42643)
- Install [Visual C++ Redistributable 2013 - vcredist_x86.exe](https://www.microsoft.com/en-us/download/details.aspx?id=40784)

---------------------

**Setup:**
- Download the latest Steam Desktop Authenticator
- Extract "Steam Desktop Authenticator" somewhere very safe on your computer. If you lose the files you can lose access to your Steam account.
- Run the program `Steam Desktop Authenticator.exe`
- **Add phone number to steam:**

  - **Method A: (easy)**
    - Open Steam > settings > (in the top right) view Account Details > **Add a phone number**
    
  - **Method B: (easy)**
    - Open your browser
      - go to https://store.steampowered.com/account/
      - **Add a phone number**
      
  - **Method C: (harder)**
    - Add a phone from `Steam Desktop Authenticator.exe` > Setup New Account
    - you will need to manually match your country code

- **Setup New Account** `Steam Desktop Authenticator.exe`
  - Login
  - enter: code received on your email
  - If u didn't add a phone number using Steam, you will be asked here for your number
    - Phone format: +1 222-222-2222
    - +1 is the [country code](https://countrycode.org/), add your own code

  - enter: captcha code (captcha may not always appear >>> next)
  - enter: activation code received on your phone
  - You may be asked to setup encryption, add encryption code, leave empty > click ok

  - the program will give u a revocation code, write it down on paper & **place it somewhere safe**
  - enter: the revocation code in the same app (the app will ask for it to verify that u saved it)
    - if u forgot to save your revocation code go to 
      - `Steam Desktop Authenticator/maFiles/` and find a file named a long number 
        (that long number is your SteamID64 code), and the
        file extension is `.maFile`
      - Open that file with notepad and search for `revocation_code`
 
  - **Done**
 
  - Now if u want you can encript your steam data `.maFile`
    - click the button `Manage Encription`
    - add a password **easy to Remember**
    - **write it down on paper & place it somewhere safe**
    
  - **Trade Confirmations & Steam Authenticator Code** - Select your account from the list to view the current Code, and click `Trade Confirmations` to see pending trade confirmations.

- **Arhive the folder** `maFiles` to have it as a backup and place it somewhere safe

- **Get Backup Steam Guard Codes** 
(Steam > Settings > Manage Steam Guard Account Security > Get Backup Steam Guard Codes)

--------------------

**All data is stored in the `maFiles` folder where you extracted the program to.**

**This contains your sensitive Steam account details.**

**You should back this up, and NEVER share it with someone else.**

**★ WARNING:**
  - **Do not delete or lose the maFiles directory! This will remove all your Steam account info!**
  - **Doing this will completely lock you out of your Steam account!**
  - If you don't want this program anymore, read the section below **"Remove authenticator:"**
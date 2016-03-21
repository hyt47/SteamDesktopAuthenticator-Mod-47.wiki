- **Accounts Encrypted with this app are not backward compatible with older versions than v1.0.4.0 of "Steam Desktop Authenticator 47"**

- **Accounts Encrypted are not compatible with the original "Steam Desktop Authenticator"**

- **Accounts Decrypted are compatible with all the apps**

- encryption_iv and encryption_salt is now inside the .maFile next to your encrypted account data. By default manifest.json was kepping them. Now it's a bit more secure

- you can still import old files encripted with the an older version, or the original SDA
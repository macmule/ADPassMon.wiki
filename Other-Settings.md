#Other Settings

There are a couple of OS that can compliment ADPassMon depending on which options you select.

## Login Window Password Expiration

By default OS X will advise logging in users that their password is within 30 days of expiry at the login window.

![](https://i0.wp.com/macmule.com/wp-content/uploads/2014/03/10.8-Password-Expiration.png?zoom=2&resize=527%2C307)

If you're wanting users to change their password via ADPassMon alone then change the expiry as per the below.

`defaults write /Library/Preferences/com.apple.loginwindow PasswordExpirationDays 0`

After which there will be no prompts at the login window, this can also be set via a Computer level Config Profile.

## Sync Keychain At Login

If using ADPassMon to manage the keychain, you may not want the below prompt to show:

![](https://i1.wp.com/macmule.com/wp-content/uploads/2014/03/Remote-Desktop-Picture-29-March-2014-22.48.27-GMT-1024x819.png?zoom=2&resize=254%2C199)

The below should stop the prompt at login to unlock the keychain if it's found to be locked:

`defaults write com.apple.keychainaccess SyncLoginPassword -bool false`

This should then let the user login & then receive a keychain lock prompt via ADPassMon if set.

This can also be set via a user level Config Profile
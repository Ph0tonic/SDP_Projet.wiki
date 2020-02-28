## Keystore

To get fingerprint of a keystore in Windows
```
keytool -list -v -alias androiddebugkey -keystore %USERPROFILE%\.android\debug.keystore
```


## Sources

- https://developers.google.com/android/guides/client-auth
- https://johncodeos.com/how-to-add-google-login-button-to-your-android-app-using-kotlin/
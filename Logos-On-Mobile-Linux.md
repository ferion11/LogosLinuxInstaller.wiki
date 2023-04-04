# Logos On Mobile Linux

## Android App

Recent tests using Waydroid on the Original PinePhone have proved to be hardware accelerated and smooth during use. To install Logos Bible for Android on your Linux computer or mobile device, you will need to install Waydroid, the GAPPS image for Waydroid, and then register the Waydroid install. Once installed and initiated, start the session.

`waydroid session start`

After the Waydroid session logs in, run the following at the Linux terminal:

`sudo waydroid shell`

Once in the shell, run the following query:

```
ANDROID_RUNTIME_ROOT=/apex/com.android.runtime ANDROID_DATA=/data ANDROID_TZDATA_ROOT=/apex/com.android.tzdata ANDROID_I18N_ROOT=/apex/com.android.i18n sqlite3 /data/data/com.google.android.gsf/databases/gservices.db "select * from main where name = \"android_id\";"
```

The query will return a number. You must copy that number and paste it into the following Google service for uncertified Android devices:

https://www.google.com/android/uncertified

Once done, you will need to wait until Google's system processes this request. It may take some time. Once done, you can log in to the Android app. Download and install it from either the Google Play Store or the Aurora Store.

## Desktop App

This requires utilizing the same procedures for [Linux on ARM/AARCH64](https://github.com/ferion11/LogosLinuxInstaller/wiki/Logos-On-ARM-AARCH64-Linux).
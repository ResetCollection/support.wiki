# Android TV: Give RESET Collection access to your files

Some Android TVs don't have a screen for **All files access**, which RESET Collection needs. You can turn it on from a computer instead. It takes about 5 minutes.

## What you need

- A computer (Windows, Mac or Linux) on the same Wi-Fi network as your TV
- Google's free **Platform Tools**, which include `adb`: [download them here](https://developer.android.com/tools/releases/platform-tools) and unzip the folder

## 1. Turn on debugging on your TV

1. Open **Settings > Device Preferences > About** (on Google TV: **Settings > System > About**).
2. Select **Build** (or **Android TV OS build**) 7 times, until it says you're a developer.
3. Go back and open **Developer options**. Turn on **USB debugging**, and **Network debugging** if your TV has it.
4. Find your TV's IP address in **Settings > Network & Internet**, under your Wi-Fi network (for example, `192.168.1.25`).

## 2. Connect your computer

Open a terminal (Command Prompt on Windows) in the Platform Tools folder, and run:

```
adb connect 192.168.1.25
```

Use your TV's IP address. If your TV asks **Allow debugging?**, choose **Allow**.

> If your TV has **Wireless debugging** instead: open it, choose **Pair device with pairing code**, and run `adb pair <IP>:<port>` with the code shown. Then run `adb connect` with the IP address and port listed under Wireless debugging.

On Windows, if `adb` isn't found, type `.\adb` instead.

## 3. Give RESET Collection access

Run these commands:

```
adb shell appops set --uid com.retroloungelab.resetcollection MANAGE_EXTERNAL_STORAGE allow
adb shell appops set com.retroloungelab.resetcollection MANAGE_EXTERNAL_STORAGE allow
adb shell pm grant com.retroloungelab.resetcollection android.permission.READ_EXTERNAL_STORAGE
```

The last command is only needed on Android TV 11 and 12. On newer TVs it shows an error, which you can ignore.

## 4. Open RESET Collection

Your TV may close RESET Collection when the access changes. Just open it again: the Genie should now show access as granted.

When you're done, you can turn **USB debugging** off again in **Developer options**.
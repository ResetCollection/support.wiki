If you have the latest versions of redream and you're device is running Android 10 or higher, then you may have noticed that launching games from RESET Collection (and other frontends) to redream no longer works. Not cool!

<br/>But there's hope for you! Just follow the steps below. It's a bit complicated, but I'll do my best to make an easy to follow guide!

* First thing you'll want to do is install a good file manager app on your device. I recommend Cx File Explorer which you can find in the Play Store - (https://play.google.com/store/apps/details?id=com.cxinventor.file.explorer). If you're using Android TV, my recommendation is X-plore File Manager - (https://play.google.com/store/apps/details?id=com.lonelycatgames.Xplore).

* In RESET Collection, you're going to see below dialog when you try to open a Dreamcast game with the redream emulator:

<img src="https://i.imgur.com/g8cFjKK.png" width="400"><br/>

* Make a note of the ROM folder path shown in the dialog. For example, in the dialog displayed to, the ROM path I want to make a not of is: (`/storage/3263-3233/roms/sega dreamcast`).

* Next, open your file manager app and navigate to `internal storage > Android > data > io.recompiled.redream > files`

* Open the `redream.cfg` file

* Set the `gamedir` value to your ROM folder path. See below image for reference of what it should look like (remember, my path was `/storage/3263-3233/roms/sega dreamcast`, yours will be different, but similar!<br/>


<img src="https://i.imgur.com/r2ds844.png" width="900"><br/>
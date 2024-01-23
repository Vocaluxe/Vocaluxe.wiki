# Control Vocaluxe with smartphone or tablet
### This is the smartphone control for vocaluxe. You can easily open it in many common web browser apps. But you have to do three little steps first to get it running.

![vocaluxe-2024-12-smartphone-control](https://github.com/Vocaluxe/Vocaluxe/assets/63517874/51a4a606-fcbc-44a6-ac74-a9c88de2ce70)


# Step 1: Enable Server

1. Open your config.xml (next to Vocaluxe.exe, if you used our installer-version, it's in Documents/Vocaluxe)
2. At the end you can find `<Server>`-Section
3. Set `<ServerActive>TR_CONFIG_OFF</ServerActive>` to `<ServerActive>TR_CONFIG_ON</ServerActive>`
4. You can also change some other settings, like port or encryption

# Step 2: Start Vocaluxe

You might get a warning of your firewall, accept it. Vocaluxe starts a Webserver now. Navigate to game options and click on "Server Address". Remember this address (or use the generated qr-code for the next step).

# Step 3: Open Webserver

Start you 2nd device like smartphone or tablet that needs to be in the same network like Vocaluxe. Start a browser and enter server address or open it with qr-code reader app.

# Log in and permissions
* You can add an new profile now to log in. Click on the default avatar to take a nice photo of you with your smartphone camera.
* You can change the permission of an user in Vocaluxe profile settings. Keyboard user could navigate through Vocaluxe when they are logged in, administrators could also change profiles and manage playlists

# What can be done with our webserver (for now)
* Edit your profile
* Display informations about current song
* Show all songs and song details. You could also add them to a playlist.
* Show all playlists. You could edit and remove them, if you're an admin.
* Show all profiles. Create new one or remove existing.
* Take a photo. If you do this during someone is singing, we will show this photo on score screen.
* Keyboard: Send some keyboard input to vocaluxe.

# What's not possible (yet)?
You can't create game rounds or add songs for singing... But this is a task we would really like to do, so: It will be there in the future.


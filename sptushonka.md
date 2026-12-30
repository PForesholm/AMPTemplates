# SPTushonka 5.0.x Linux (Fika)

> This is still a very unfinished project. It works on my own server, but that's the only place I've run it so far. Expect bugs, and things can still change a lot between versions.

Please read the docs of SPTushonka and Fika properly before you start. This page only covers these templates, how SPT and Fika themselves work is explained there:

- [SPT wiki](https://wiki.sp-tushonka.com/), the [Beginner's Guide](https://wiki.sp-tushonka.com/Beginners_Guide) is a good place to start. Many of the pages are still about 4.x
- [Fika wiki](https://wiki.project-fika.com/), at least [Before installing Fika](https://wiki.project-fika.com/installing-fika/before-installing-fika) and [Headless Client](https://wiki.project-fika.com/advanced-features/headless-client)

The official Fika templates stop at SPT 4.1, so I made these for 5.0. There are two of them:

- **Fika Server** installs the SPT server and the Fika server mod
- **Fika Headless** runs a game client without a screen and hosts the raids, so nobody has to host on their own PC. It's heavy to run, and you don't have to use it, a player can host too

Made and tested on AMP 2. Linux only, x86-64.

They use the `cubecoders/ampbase:debian` (server) and `cubecoders/ampbase:wine-staging` (headless) containers, AMP picks those by itself. I haven't tried them without containers.

The ports are TCP 6969 (server) and UDP 25565 (raids on the headless) unless AMP gives you other ones. Open them in your firewall/router. UDP 6970 is only for NAT punching, which is off by default.

To install, add the repo to AMP ([how](README.md)) and go on from here.

## Server

1. Create an instance from **SPTushonka 5.0.x Linux (Fika Server) - PForesholm**, run Update and start it
2. Open `https://SERVER-IP:6969` in a browser, log in as `spt` and change the password. That's the admin page of SPT (SIC) and the default password is the same for everyone, so do this before you open the port to the internet. The browser complains about the certificate, that's normal
3. Players put the same address in their launcher

Make a new instance for 5.0, don't install it over a 4.x server.

AMP shows who is in the game. A brand new character may show up only after the player has restarted the game once.

## Headless

This one is really heavy. It's not a small server program, it's the whole game running without the picture, and it does the thinking for all the bots too. Fika [recommends](https://wiki.project-fika.com/advanced-features/headless-client/remote-headless-client) this much for the headless:

- at least 4 cores at 4 GHz or more
- 32 GB of RAM. 16 GB may work, but slower
- about 120 GB of space on an SSD. Hard drives aren't supported
- no graphics card needed

RAM use goes up during a raid, and big maps like Streets and Lighthouse take the most. Most VPS servers are too weak for this.

Fika doesn't officially support the headless on Linux. They have a Linux channel on their Discord, but this template isn't made by them.

### Game files

The game files aren't included and Update doesn't download them. You have to get them yourself:

1. Buy the game if you don't have it, SPT needs a legitimate copy. Yes, really :)
2. Install SPT 5.0.x on your own PC with the [SPT installer](https://sp-mod.com/installer) and start the game once, so you know it works
3. Copy that whole folder to the headless instance, see step 4 below. Mine is about 80 GB, so it takes a while. If you move it as a .7z or .zip, you can delete that file from the `game` folder after unpacking

Please don't ask me for the files, I can't share them.

### Setting it up

1. In the server instance set **Headless Client Profiles Amount** to 1 and restart the server
2. Copy the profile ID from the server console, it's on the line `Created new launch settings in ... for headless profile`. It has 24 characters. The line comes only once, when the profile is made, see below if you missed it
3. Create an instance from **SPTushonka 5.0.x Linux (Fika Headless) - PForesholm** and run Update
4. Copy everything inside your SPT folder to `sptushonka-headless/game`. Update makes that folder
5. Fill in **SPT Server URL**, **Headless Profile ID** and **Raid IP**. If both instances are on the same machine, `https://127.0.0.1:6969` works as the URL. Raid IP is the LAN IP of the machine, or the public IP if people join over the internet
6. Start the server first, then the headless. It's ready when the console says `Connected to HeadlessWebSocket`
7. Pick **Use Headless Host** in the game when you start a raid

If you can't find the profile ID in the console, look in the files of the server instance:

1. Open `sptushonka/server/SPT_Runtime/user/profiles`. There's one file for each profile
2. Find the one where `"username"` starts with `headless_`
3. Copy the first `"id"` in that file. The file name is the same ID

The file starts like this, and here the right one is the one ending in 8:

```json
{"info":{"id":"0123456789abcdef01234568","scavId":"0123456789abcdef01234569","aid":1234567,"username":"headless_0123456789abcdef01234567"
```

Look closely, `scavId` and the ID in the username are almost the same and don't work.

The first start takes longer, because it copies about 1 GB of program files and sets up Wine. After that the game took about a minute and a half to load for me.

Everyone needs the same Fika version as the headless.

## Versions and updating

You can pick the versions under Updates: **SPT Version** and **Fika Server Version** on the server, **Fika Client Version** and **Fika Headless Version** on the headless. The default is always the newest 5.0.x (3.0.x and 2.0.x for Fika). If you pick an exact version, it stays there until you change it. If the one you want isn't on the list, pick Other and type it in the field below. Update also prints the versions it finds on GitHub in the console.

The players, the server and the headless need the same versions, so do them all at once:

1. Stop the headless and the server
2. Run Update on the server
3. If the SPT version changed, copy an updated client to the `game` folder of the headless. Update only handles Fika there
4. Run Update on the headless
5. Players update their SPT and Fika
6. Start the server first, then the headless

Update downloads and checks everything before it replaces anything. If something fails, the old version stays in place and the console says why. If you already have the version you picked, nothing is downloaded.

To go back to the server you had before the last update:

1. Stop the server
2. In `sptushonka/server`, rename `SPT_Runtime` to something else and `SPT_Runtime.bak` to `SPT_Runtime`
3. Pick the old version under Updates, or the next Update installs the new one again

The characters in it are from the moment of the update.

## Backups

- every update first copies the profiles to `sptushonka/profile-backups` and keeps the last ten copies
- while the server runs, SPT copies the profiles to `SPT_Runtime/user/profiles/backups`. **Timed Profile Backups** does it every two hours, SPT itself only when the server starts
- the server doesn't save anything when you stop it, so the last seconds can be lost. **Profile Save Interval** is 15 seconds here, SPT uses 60

To bring back a character, stop the server and copy its `.json` file from a backup to `SPT_Runtime/user/profiles`. The file name is the profile ID.

If you use the backups of AMP too, `SPT_Runtime/user` is the folder that matters on the server. On the headless leave the `game` folder out, it's about 80 GB and you have those files on your own PC anyway.

## Slow PCs and bad connections

The Fika headless gives up if nobody has connected to the raid in 45 seconds, and drops a player after 30 seconds of silence. Those numbers are fixed in the mod. Here you can change them:

- **Player Wait Time**, up to 120 seconds
- **Connection Timeout**, up to 60 seconds

Both are at the max by default. Players have their own limit too, so raise it on their side as well: close the game, open `BepInEx/config/com.fika.core.cfg` and set `Connection Timeout = 60`.

If you use **Required Mods** or **Optional Mods** on the server, restart the server after changing these two. Otherwise Fika sees a changed mod and closes the headless.

## Slow headless

Loading takes a minute or two, and a big part of it is the game reading its item data with one CPU thread. A faster disk won't help with that part. The console tells how long it took.

Getting into a raid takes a while too, for me about two minutes on Ground Zero with an old 8 core Xeon. Most of that is waiting for the headless. The disk did almost nothing during it, so a fast CPU should help the most. Press Start Raid as soon as the button shows up, because the headless loads the loot only after that.

**Faster Loading** is experimental and off by default. It didn't help for me.

**Restart Headless Clients After Amount Of Raids** on the server is 0 here, so nobody has to wait for the loading between raids. If RAM runs out, set it to a small number.

## Console and logs

**Console Log** hides the Unity messages that don't matter without a screen. Set it to Everything if you want to see them.

The full log is saved when the client closes. The last one is `game/BepInEx/LogOutput.log` and the last ten are in `sptushonka-headless/logs`. They can have IP addresses in them, so check before sharing.

## How the headless works

`headless.sh` copies the program files out of the `game` folder, links the big data files and runs the copy with Wine, without a window. Your game files aren't changed, only configs, logs and downloaded mod bundles are written to that folder.

For the two time limits it changes two numbers in the copy of `Fika.Headless.dll` on every start. If a new version of the mod looks different, it's left alone and the console says so.

If the game hasn't loaded in 15 minutes, it's probably stuck, so the script closes it and starts again with more time.

There are no game or mod files in this repo. The scripts are inside `sptushonka-fikaupdates.json` and `sptushonka-headlessupdates.json`, and Update puts them on the server. SPT and Fika come from their own download pages.

## Problems

- the headless closes when nobody joins the raid: Fika does that, see Slow PCs above. It gets started again by itself
- the headless shows an IP and a port instead of a player name: Fika doesn't log the names there
- CPU and memory stay at 0 on the headless: AMP looks for the game only right after the start. Wait until the server is running, then restart the headless
- `No SPT 5.0 client in the 'game' folder`: the files are missing or one folder too deep. `EscapeFromTarkov.exe` has to be right in `game`
- `The client could not be prepared`: the server isn't running or the URL is wrong. It keeps trying until the server answers
- `GitHub did not answer`: GitHub allows 60 requests an hour from one address, so wait a bit and run Update again
- other `ERROR` lines at start: the message tells what to fix

Fika is for non-commercial use only.

Based on the official Fika and SCP: Containment Breach templates by Greelan in [CubeCoders/AMPTemplates](https://github.com/CubeCoders/AMPTemplates). Not affiliated with CubeCoders, SPTushonka, Project Fika or Battlestate Games.

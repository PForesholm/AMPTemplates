# SPTushonka 5.0.x Linux (Fika)

> This is a hobby project and still very unfinished. It works on my own server, but that's the only place I've run it so far. Expect bugs, and things can still change a lot between versions.

Please read the docs of SPTushonka and Fika properly before you start. This page only covers these templates, how SPT and Fika themselves work is explained there:

- [SPT wiki](https://wiki.sp-tushonka.com/), the [Beginner's Guide](https://wiki.sp-tushonka.com/Beginners_Guide) is a good place to start. Many of the pages are still about 4.x
- [Fika wiki](https://wiki.project-fika.com/), at least [Before installing Fika](https://wiki.project-fika.com/installing-fika/before-installing-fika) and [Headless Client](https://wiki.project-fika.com/advanced-features/headless-client)

The newest official Fika template is made for SPT 4.1, so I made these for 5.0. There are two of them:

- **Fika Server** installs the SPT server and the Fika server mod
- **Fika Headless** runs a game client without a screen and hosts the raids, so nobody has to host on their own PC. It's heavy to run, and you don't have to use it, a player can host too

Made and tested on AMP 2. Linux only, x86-64. No Windows or ARM support.

They use the `cubecoders/ampbase:debian` (server) and `cubecoders/ampbase:wine-staging` (headless) containers, AMP picks those by itself. I haven't tried them without containers.

The ports are TCP 6969 (server) and UDP 25565 (raids on the headless) unless AMP gives you other ones. Open them in your firewall/router. UDP 6970 is only for NAT punching, which is off by default.

To install, add the repo to AMP ([how](README.md)) and go on from here.

## Server

1. Create an instance from **SPTushonka 5.0.x Linux (Fika Server) - PForesholm**, run Update and start it
2. Open `https://SERVER-IP:6969` in a browser, log in as `spt` with the password `spt` and pick your own password. That's the admin page of SPT (SIC) and the default password is the same for everyone, so do this before you open the port to the internet. The browser complains about the certificate, that's normal
3. Players put the same address in their launcher

Make a new instance for 5.0, don't install it over a 4.x server.

AMP shows who is online. A brand new player may show up only after restarting their own game once.

## Headless

This one is really heavy. It's not a small server program, it's the whole game running without a picture, and it does the thinking for all the bots too. Fika [recommends](https://wiki.project-fika.com/advanced-features/headless-client/remote-headless-client) this much for the headless:

- at least 4 cores at 4 GHz or more
- 32 GB of RAM. 16 GB may work, but slower
- about 120 GB of space on an SSD. Hard drives aren't supported
- no graphics card needed

RAM use goes up during a raid, and big maps like Streets and Lighthouse take the most. Most VPS plans are too weak for this.

Fika doesn't officially support the headless on Linux. They have a Linux channel on their Discord, but this template isn't made by them.

### Game files

The game files aren't included and Update doesn't download them. You have to get them yourself:

1. Buy the game if you don't have it, SPT needs a legitimate copy. Yes, really :)
2. Install SPT 5.0.x on your own PC with the [SPT installer](https://sp-mod.com/installer) and start the game once, so you know it works. Leave your mods out at first, see Mods below
3. Copy that whole folder to the headless instance, see step 4 below. Mine is about 80 GB, so it takes a while. If you move it as a .7z or .zip, you can delete that file after unpacking

Please don't ask me for the files, I can't share them.

### Mods

The headless doesn't need all the mods the players have. Many client mods can crash it, so get it working without any and then add them a few at a time. Fika has a [list](https://wiki.project-fika.com/advanced-features/headless-client/remote-headless-client) of what kind of mods are fine.

It's worth trying out what runs best on your server. There's no one right setup, it's trial and error.

### Setting it up

1. In the server instance set **Headless Client Profiles Amount** to 1 and restart the server
2. Copy the profile ID from the server console, it's on the line `Created new launch settings in ... for headless profile`. It has 24 characters. The line comes only once, when the profile is made, see below if you missed it
3. Create an instance from **SPTushonka 5.0.x Linux (Fika Headless) - PForesholm** and run Update
4. Copy everything inside your SPT folder to `sptushonka-headless/game`. Update makes that folder
5. Fill in **SPT Server URL**, **Headless Profile ID** and **Raid IP**. If both instances are on the same machine, `https://127.0.0.1:6969` works as the URL. Raid IP is the LAN IP of the machine, or the public IP if people join over the internet
6. Start the server first, then the headless. It's ready when the console says `Connected to HeadlessWebSocket`
7. Tick **Use Headless Host** in your own game when you host a raid. If you want it ticked every time, press F12 in the game and turn on **Auto Use Headless** in the Fika settings

If you can't find the profile ID in the console, look in the files of the server instance:

1. Open `sptushonka/server/SPT_Runtime/user/profiles`. There's one file for each profile
2. Find the one where `"username"` starts with `headless_`
3. Copy the first `"id"` in that file. The file name is the same ID

The file starts like this, and here the right one is the one ending in 8:

```json
{"info":{"id":"0123456789abcdef01234568","scavId":"0123456789abcdef01234569","aid":1234567,"username":"headless_0123456789abcdef01234567"
```

Look closely, `scavId` and the ID in the username are almost the same and don't work.

The first start takes longer, because it copies about 1 GB of program files and sets up Wine. After that the client has loaded in one and a half to two and a half minutes on my server. Every server is different, so yours can be faster or slower.

Everyone needs the same Fika version as the headless.

### Starting it with the server

This part is optional. AMP can start and stop the headless together with the server, so you don't have to remember the order. The headless instance stays on all the time, but the headless client in it runs only when the server does. When the server is ready it sends a message to the headless instance, and that starts the client. When the server stops, the client stops too.

It uses the webhooks of AMP, so you need AMP Professional or higher. I tested start, stop and restart on AMP 2.8.0.12.

In the headless instance:

1. Open Configuration > System Settings and set Startup Mode to Do Nothing
2. Open Configuration > External Services > Webhooks and press Generate Password. Copy the key, AMP doesn't show it again. Don't skip this, especially if your panel is open to the internet
3. Open Schedule, add the trigger Webhook Event Received and give it these tasks in this order

   | Task | Values |
   |---|---|
   | If condition is met | `{@Payload}` Equals `headless-on` |
   | Wait for the application to be in a specific state | `Stopped`, 60 seconds |
   | Start the application | |
   | Else if condition is met | `{@Payload}` Equals `headless-off` |
   | Stop the application | |
   | End if | |

4. Set the instance to start on boot, because it has to be on to get the message

In the server instance, open Schedule, add the trigger The application state changes and give it these tasks:

| Task | Values |
|---|---|
| If condition is met | `{@NextState}` Equals `Ready` |
| Make a POST request to a URI | see below, with `headless-on` |
| Else if condition is met | `{@NextState}` Equals `Stopped` |
| Make a POST request to a URI | see below, with `headless-off` |
| End if | |

Both POST requests have the same values, only the word in Payload changes:

| Field | Value |
|---|---|
| URI | `http://AMP-IP:PORT/API/WebhookPlugin/TriggerWebhookEvent` |
| Payload | `{"payload": "headless-on", "data": ""}` |
| Headers | `Accept: application/json` |
| AuthorizationHeader | `Bearer KEY` |
| ContentType | `application/json` |

- `AMP-IP` is the LAN IP of the machine
- `PORT` is the port of the headless instance in AMP, not the raid port. Open the instance and look at the Deployment Log of the main panel, it's on the line `Managed remote instance ... at http://127.0.0.1:PORT/`
- `KEY` is the key of the headless instance

Good to know:

- Else if has to be Else if. With a normal If the headless may never stop
- if nothing happens, check that the headless instance is on and its trigger is enabled, then check Headers and the key. AMP answers 200 OK even when it rejects the request
- stop the server with its own Stop button before you stop the whole instance. Otherwise the message may not get out and the headless stays on
- to update or fix the headless, press Stop in its instance. The server can stay on. Turn off the trigger in the headless until you are done, or a server restart starts the client again
- the key is visible in the Schedule of the server, so hide it if you share a screenshot

## Versions and updating

You can pick the versions under Updates: **SPT Version** and **Fika Server Version** on the server, **Fika Client Version** and **Fika Headless Version** on the headless. The default is always the newest 5.0.x (3.0.x and 2.0.x for Fika). If you pick an exact version, it stays there until you change it. If the one you want isn't on the list, pick Other and type it in the field below. Update also prints the versions it finds on GitHub in the console.

The players, the server and the headless need the same versions, so do them all at once:

1. Stop the headless and the server. If the server starts your headless, turn off the trigger in the headless too, or it starts before you have updated it
2. Run Update on the server
3. If the SPT version changed, copy an updated client to `sptushonka-headless/game`. Update only handles Fika there
4. Run Update on the headless
5. Players update their SPT and Fika
6. Start the server first, then the headless. Turn the trigger back on if you use it

Update downloads and checks everything before it replaces anything. If something fails, the old version stays in place and the console says why. If you already have the version you picked, nothing is downloaded.

To go back to the server you had before the last update:

1. Stop the server
2. In `sptushonka/server`, rename `SPT_Runtime` to something else and `SPT_Runtime.bak` to `SPT_Runtime`
3. Pick the old version under Updates, or the next Update installs the new one again

The characters in it are from the moment of the update.

## Backups

- every update first copies the profiles to `sptushonka/profile-backups` and keeps the last ten copies
- while the server runs, SPT copies the profiles to `sptushonka/server/SPT_Runtime/user/profiles/backups`. **Timed Profile Backups** does it every two hours, SPT itself only when the server starts
- the server doesn't save anything when you stop it, so the last seconds can be lost. **Profile Save Interval** is 15 seconds here, SPT uses 60

To bring back a character, stop the server and copy its `.json` file from a backup to `sptushonka/server/SPT_Runtime/user/profiles`. The file name is the profile ID.

If you use the backups of AMP too, `sptushonka/server/SPT_Runtime/user` is the folder that matters on the server. On the headless leave `sptushonka-headless/game` out, it's about 80 GB and you have those files on your own PC anyway.

## Slow PCs and bad connections

The Fika headless gives up if nobody has connected to the raid in 45 seconds, and drops a player after 30 seconds of silence. Those numbers are fixed in the mod. Here you can change them:

- **Player Wait Time**, up to 120 seconds
- **Connection Timeout**, up to 60 seconds

Both are at the max by default. Players have their own limit too, so raise it on their side as well: close the game, open `BepInEx/config/com.fika.core.cfg` and set `Connection Timeout = 60`.

If you use **Required Mods** or **Optional Mods** on the server, restart the server after changing these two. Otherwise Fika sees a changed mod and closes the headless.

## Slow headless

The times here are from my own server with an old 8 core Xeon. Every server is different, so don't expect the same numbers.

Loading takes a couple of minutes, and a big part of it is the client reading its item data with one CPU thread. A faster disk won't help with that part. The console tells how long it took.

Getting into a raid takes a while too, about two minutes on Ground Zero. Most of that is waiting for the headless. The disk did almost nothing during it, so a fast CPU should help the most. Press Start Raid as soon as the button shows up, because the headless loads the loot only after that.

**Faster Loading** is experimental and off by default. It didn't help for me, but you can try it. Change one setting at a time and compare, otherwise you don't know which one did what.

**Restart Headless Clients After Amount Of Raids** on the server is 0 here, so nobody has to wait for the loading between raids. If RAM runs out, set it to a small number.

## Console and logs

**Console Log** hides the Unity messages that don't matter without a screen. Set it to Everything if you want to see them.

The full log is saved when the client closes. The last one is `sptushonka-headless/game/BepInEx/LogOutput.log` and the last ten are in `sptushonka-headless/logs`. They can have IP addresses in them, so check before sharing.

## How the headless works

`headless.sh` copies the program files out of `sptushonka-headless/game`, links the big data files and runs the copy with Wine, without a window. Your game files aren't changed, only configs, logs and downloaded mod bundles are written to that folder.

For the two time limits it changes two numbers in the copy of `Fika.Headless.dll` on every start. If a new version of the mod looks different, it's left alone and the console says so.

If the client hasn't loaded in 15 minutes, it's probably stuck, so the script closes it and starts again with more time.

There are no game or mod files in this repo. The scripts are inside `sptushonka-fikaupdates.json` and `sptushonka-headlessupdates.json`, and Update puts them on the server. SPT and Fika come from their own download pages.

## Problems

- the headless closes when nobody joins the raid: Fika does that, see Slow PCs above. It gets started again by itself
- the headless shows an IP and a port instead of a player name: Fika doesn't log the names there
- CPU and memory stay at 0 on the headless: AMP looks for the client only right after the start. Wait until the server is running, then restart the headless
- `No SPT 5.0 client in the 'game' folder`: the files are missing or one folder too deep. `EscapeFromTarkov.exe` has to be right in `sptushonka-headless/game`
- `The client could not be prepared`: the server isn't running or the URL is wrong. It keeps trying until the server answers
- `GitHub did not answer`: GitHub allows 60 requests an hour from one address, so wait a bit and run Update again
- other `ERROR` lines at start: the message tells what to fix

Fika is for non-commercial use only.

The pictures of the templates are put together from the [SPT logo](https://github.com/SP-Tushonka/forge/blob/develop/.github/logo.spt.png) and a [picture in the Fika wiki](https://github.com/project-fika/gitbook-wiki/blob/main/.gitbook/assets/1080p_launchertest2.png) by Project Fika. I made the Fika picture brighter and added the text. They are under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), the same license Fika uses.

Based on the official templates by Greelan in [CubeCoders/AMPTemplates](https://github.com/CubeCoders/AMPTemplates). Not affiliated with CubeCoders, SPTushonka, Project Fika or Battlestate Games.

# Wreckfest 2 Linux (Mods)

> This is a hobby project. I made it for my own server in my free time and that's where I've tested it, so there can still be bugs.

With the official template the console stayed empty for me, and Workshop mods got downloaded but never loaded. This one fixes both.

- working console, you see the log and can type commands
- Workshop mods straight from the AMP store
- track list in the panel and admins with one console command, no file editing

Made and tested on AMP 2. Linux only, x86-64. No Windows or ARM support.

It uses the `cubecoders/ampbase:wine-stable` container, AMP picks that by itself. If you run without containers you need Wine in `/usr/bin/wine` and Python 3.9 or newer.

The port is UDP 30100 unless AMP gives you another one. Open it in your firewall/router.

To install, add the repo to AMP ([how](README.md)), create an instance from **Wreckfest 2 Linux (Mods) - PForesholm**, run Update and start it.

## Mods

1. Stop the server
2. Configuration > Updates > Steam Workshop, paste your Steam Web API key.
3. Store (Beta) > Steam Workshop, install the mods you want
4. Run Update
5. Start the server and race!

The console says `Mod enabled` for every mod it loads.

Unlisted mods don't show up in the store. Put the ID in Steam Workshop Items (same page as the API key, one per line) and skip step 3.

Everyone joining needs the same version of the mod as the server, otherwise they get "Server checksum mismatch (300E)". Easy to run into with your own mod: join with the Workshop version and move your project out of the game's `mods` folder first.

Everything in the `mods` folder gets loaded by default. If you want your own list and order, set it on the Mods page.

Give your own mods a different folder name than the Workshop mods have. If you replace the folder of an installed Workshop mod with your own, the next start deletes it.

## Tracks

Set **Track Rotation** to "Tracks listed below" and put the track IDs in **Tracks**, separated by commas. Type `tracks` in the console to see the IDs.

If you want different laps or settings for each track, make your own list: put it in `server_data` as `event_loop.becl` and set **Track Rotation** to "My own file". `eventloop list` in the console shows what got loaded.

The list goes to `panel_loop.becl` on every start. `default_loop.becl` is left alone.

**Grid Size** is how many cars there are in a race, bots included. AMP also shows it as the max players on the status page. It only works with your own track list, and it doesn't stop anyone from joining because the game always lets in 24. Set a password if you want to keep people out.

## Admins and commands

To make someone admin, start the server and type `role STEAMID,admin` in the console. STEAMID is the 17 digit SteamID64 number. The game remembers it, so once is enough. `roles` shows who has which role.

In the panel you type commands without the slash: `help`, `status`, `message Hello`. In the game chat admins use it: `/help`.

Restart from the AMP button. `restart` is turned off, both in the panel console and in the game chat, because AMP loses the server if the game restarts itself.

What you type stays visible in the console, passwords too.

## Nightly update

Players get game updates from Steam automatically, the server doesn't. In Schedule, add a Time of Day trigger with these:

1. console command `message Server restarts in 5 minutes`
2. wait 5 minutes
3. stop
4. update
5. start

Watch it once and make sure the server doesn't start before the update is done. Stopping cuts off a race if one is running.

## How the console works

The game only writes to a Windows console window and AMP can't read that. `wf2console.py` makes a copy of the exe (`Wreckfest2-console.exe`) with two bytes changed: one so that Wine treats it as a console program, one to turn off `restart`. Then it runs the copy in a pty and passes the text both ways. The original exe isn't touched, and the copy is made again after a game update.

When you stop the server from the panel, the game gets asked to close and the console says `Stopping the server...`.

There are no game files in this repo. The script is inside `wreckfest2moddedupdates.json` and Update puts it on the server.

## Problems

- 300E when joining: different version of the mod, see Mods above
- `WARNING: mods/... was put there by hand`: there's already a folder with that name and I don't overwrite it. Delete it if you want the Workshop version
- `ERROR: Wine was not found`: use the container mentioned above
- `WinHTTP error 12157` at start: I got this in a new instance with an older version of the template. Stop the whole instance in AMP, not just the game, and start it again
- other `ERROR` lines at start: the message tells which setting to fix
- console text missing: `server_data/console-raw.log` has the raw console output from the last start (only the first 256 KB). It can also have player names, Steam IDs and whatever you typed, so check it before sharing

Logs are `server_data/server.log` and `server.previous.log`.

Based on the official Wreckfest 2 template by Greelan in [CubeCoders/AMPTemplates](https://github.com/CubeCoders/AMPTemplates). Not affiliated with CubeCoders, Bugbear or THQ Nordic.

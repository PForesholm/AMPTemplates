# Wreckfest 1 Linux (Console)

> This is a hobby project. I made it for my own server in my free time and that's where I've tested it, so there can still be bugs.

For the first Wreckfest. With the official template I only saw the log in AMP, commands didn't do anything. This one fixes that.

- you can type commands in the console and see the replies
- the server closes properly when you stop it

Everything else is the same as in the official template: settings, ports and mods.

Made and tested on AMP 2. Linux only, x86-64. No Windows or ARM support.

It uses the `cubecoders/ampbase:wine-stable` container, AMP picks that by itself. If you run without containers you need Wine in `/usr/bin/wine`, `/usr/bin/xvfb-run` and Python 3.9 or newer.

The ports are UDP 33540 (game), TCP and UDP 27015 (Steam) and UDP 27016 (query) unless AMP gives you other ones. Open them in your firewall/router.

To install, add the repo to AMP ([how](README.md)), create an instance from **Wreckfest 1 Linux (Console) - PForesholm**, run Update and start it. A new server gets a random **Server Password**, so set your own before you invite people.

## Commands

The game prints the whole list when it starts. Some of them need a slash and some don't:

- `list` shows the players, `tracks` the tracks, `cars` the cars
- `?` shows the current settings. Change one by typing it, for example `laps=5`. Event settings only change in the lobby
- `/message Hello` sends a message to the chat
- `/kick ID` kicks a player, the ID is in `list`
- `/adminsteamid STEAMID` makes someone an admin. STEAMID is the 17 digit SteamID64 number

Restart from the AMP button, not with `/restart`. AMP can lose track of the server if the game restarts itself, so the panel console doesn't pass that one through.

What you type stays visible in the console, passwords too.

## Mods

Same as in the official template: download the mod in AMP and put its ID in **Enabled Mods**. I haven't tested mods on this one yet.

## How the console works

Same trick as in [Wreckfest 2](wreckfest2modded.md). `wf1console.py` makes a copy of the exe (`Wreckfest_x64-console.exe`) with one byte changed, so that Wine treats it as a console program. Then it runs the copy in a pty and passes the text both ways. The original exe isn't touched, and the copy is made again after a game update.

There are no game files in this repo. The script is inside `wreckfest1linuxupdates.json` and Update puts it on the server.

## Problems

- `Server closed` without `Stopping the server...` before it: the game closed by itself, look at the lines above it
- `ERROR: Wine was not found` or `ERROR: xvfb-run was not found`: use the container mentioned above
- console text missing: `console-raw.log` has the raw console output from the last start (only the first 256 KB). It can also have player names, Steam IDs and whatever you typed, so check it before sharing

The log is `log.txt`, in the same folder as the exe. It starts over every time the server starts.

Based on the official Wreckfest template by Greelan in [CubeCoders/AMPTemplates](https://github.com/CubeCoders/AMPTemplates). Not affiliated with CubeCoders, Bugbear or THQ Nordic.

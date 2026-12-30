# Arma 3 Linux (No BattlEye)

> This is a hobby project. I made it for my own server in my free time and that's where I've tested it, so there can still be bugs.

RCON is part of BattlEye in Arma 3, so RCON doesn't work when BattlEye is off. The official template needs it for the console and the player list. This one doesn't use RCON, so they work without BattlEye.

- BattlEye is off by default
- you can type commands in the console and see the replies
- player list and player count work
- you can pick a mission that starts together with the server

Everything else is the same as in the official template, except that the RCON port and password are gone because nothing uses them here.

Made and tested on AMP 2. Linux only, x86-64. No Windows or ARM support.

It uses the `cubecoders/ampbase:debian` container if you run AMP instances in containers, AMP picks that by itself.

The ports are UDP 2302-2306 unless AMP gives you other ones. Open them in your firewall/router.

To install, add the repo to AMP ([how](README.md)), create an instance from **Arma 3 Linux (No BattlEye) - PForesholm**, run Update and start it. Update asks for a Steam login, you can't download the Arma 3 server without one.

## No BattlEye means no anti-cheat

Set a server password and keep **Addon Signature Verification** on. If you want BattlEye back, it's **BattlEye Anti-Cheat** on the Server page. I haven't tested it turned on.

RCON tools can't connect to the server without BattlEye. Use the AMP console instead.

## Startup Mission

Arma runs console commands only when a mission is running. Without this setting the server waits until someone joins and picks a mission, and commands do nothing before that.

1. Put your mission in `arma3/233780/mpmissions`
2. Configuration > Arma 3 > Gameplay > **Startup Mission**, write the file name without `.pbo`, for example `co10_escape.Altis`
3. Restart the server

`MP_Marksmen_01.Altis` comes with the game and is good for testing. The mission keeps running when nobody is on.

If your `AMP_server.cfg` has its own `class Missions`, that one is used and this setting does nothing.

## Commands

- `help` shows the list, works always
- `players` shows the players and their Steam IDs
- `say Hello` sends a message to everyone
- `#kick NAME` kicks a player
- `#lock` and `#unlock` close and open the server
- `#mission NAME` changes the mission
- `#restart` starts the mission again

Other Arma admin commands work too, and you can leave the `#` out.

Stop and restart the whole server from the AMP buttons, not with `#shutdown` or `#restartserver`. AMP thinks the server crashed and starts it again, so the panel console doesn't pass those through.

The answer comes in two parts. `Sent to Arma` comes right away, and `OK` when Arma has done it. With `players` and `say` you get the list or the message instead of `OK`. If Arma doesn't take the command in 10 seconds it's dropped, so nothing runs by surprise later.

What you type stays visible in the console, passwords too.

## Mods

Same as in the official template: download the mod in AMP and put its ID in **Load Mods**. I haven't tested mods on this one yet. A headless client connects fine, but I haven't used one in a real mission.

## How the console works

The Arma server can't read commands from a console. `amp_launch.sh` starts the server and writes what you type to files in the `ampcmd` folder. A small addon, `@ampconsole`, reads them inside the game and writes the reply to the log. Only the server loads it, players don't need to download anything.

The server runs with `-filePatching` so that the addon can read the files. **Allow Client File Patching** is a different setting and stays off.

There are no game files in this repo. The script and the addon are inside `arma3linuxstart.json` and get written again on every start, so a game update doesn't break them. The game's own files aren't touched.

## Problems

- `Sent to Arma` but nothing after it: no mission is running, see Startup Mission above
- `Not accepted`: Arma doesn't know the command or the name
- the console or the server acts up after a game update: turn off **AMP Console Commands** on the Server page. The server works without it, only the commands are gone
- BattlEye is still on: `arma3/233780/server.cfg` should have `BattlEye = 0;`. If it doesn't, run Update in the instance
- new settings don't show up after Fetch: press Update on the instance in AMP's instance list, not only inside the instance

Based on the official Arma 3 template by Greelan in [CubeCoders/AMPTemplates](https://github.com/CubeCoders/AMPTemplates). Not affiliated with CubeCoders or Bohemia Interactive.

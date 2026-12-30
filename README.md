# AMP templates

Templates for [CubeCoders AMP](https://cubecoders.com/AMP).

> This is a hobby project. I make these in my free time, when I need one for my own server. There can be bugs, and I can't promise support or quick fixes.

| Game | Name in AMP | OS |
|---|---|---|
| [Wreckfest 2](wreckfest2modded.md) | Wreckfest 2 Linux (Mods) - PForesholm | Linux |
| [Wreckfest 1](wreckfest1linux.md) | Wreckfest 1 Linux (Console) - PForesholm | Linux |
| [Arma 3](arma3linux.md) | Arma 3 Linux (No BattlEye) - PForesholm | Linux |
| [SPTushonka 5.0.x](sptushonka.md) (very unfinished) | SPTushonka 5.0.x Linux (Fika Server) - PForesholm | Linux |
| [SPTushonka 5.0.x headless](sptushonka.md#headless) (very unfinished) | SPTushonka 5.0.x Linux (Fika Headless) - PForesholm | Linux |

Made and tested on AMP 2. Linux only, x86-64. No Windows or ARM support.

## Adding these to AMP

Go to Configuration > Instance Deployment > Configuration Repositories and add `PForesholm/AMPTemplates:main`. Hit Fetch, refresh the browser and the templates show up when you create an instance.

When there's a new version:

1. Fetch and refresh the browser
2. Stop the server
3. Press Update on the instance in the instance list. That brings the new template
4. Open the instance and run Update there too. That brings the new scripts

Do both updates, one of them alone isn't enough.

MIT, see LICENSE. Based on the official [AMPTemplates](https://github.com/CubeCoders/AMPTemplates).

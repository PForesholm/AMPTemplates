# AMP templates

Templates for [CubeCoders AMP](https://cubecoders.com/AMP). I do this as a hobby and make one when I need it myself.

| Game | Name in AMP | OS |
|---|---|---|
| [Wreckfest 2](wreckfest2modded.md) | Wreckfest 2 Linux (Mods) - PForesholm | Linux |
| [Wreckfest 1](wreckfest1linux.md) | Wreckfest 1 Linux (Console) - PForesholm | Linux |
| [Arma 3](arma3linux.md) | Arma 3 Linux (No BattlEye) - PForesholm | Linux |
| [SPTushonka 5.0.x](sptushonka.md) (very unfinished) | SPTushonka 5.0.x Linux (Fika Server) - PForesholm | Linux |
| [SPTushonka 5.0.x headless](sptushonka.md#headless) (very unfinished) | SPTushonka 5.0.x Linux (Fika Headless) - PForesholm | Linux |

Made and tested on AMP 2.

## Adding these to AMP

Go to Configuration > Instance Deployment > Configuration Repositories and add `PForesholm/AMPTemplates:main`. Hit Fetch, refresh the browser and the templates show up when you create an instance.

When there's a new version: Fetch, refresh, stop the server and run Update in the instance. Don't skip the Update, Fetch alone doesn't bring the new console script.

MIT, see LICENSE. Based on the official [AMPTemplates](https://github.com/CubeCoders/AMPTemplates).

As of now, the script is capable of completing the following:

* **Campaign**
  * Loot AFK chest
  * Fight the current campaign level (automatically fight every three days for Mythic Trick)
  * Collect Fast Rewards
  * Send and receive Companion Points
  * Auto-lend Mercenaries
* **Dark Forest**
  * Send Heroes on Solo and Team Bounty Quests
  * Fight in the Arena of Heroes
  * Fight in the Legends Tournament
  * Fight in all available King's Towers
* **Ranhorn**
  * Fight Wrizz and Soren if available. Can also open Soren for you.
  * Fight in the Twisted Realm
  * Buy various items from the Store
    * Dust
    * Poe Coins
    * Soulstone
    * Primordial Emblem
    * Amplifying Emblem
    * Limited Gold / Diam offer
    * Weekly Guild
    * Weekly Labyrinth
  * Strengthen the Resonating Crystal
  * Summon one Hero with Companion Points
  * Collect Oak Inn presents
* **Finish**
  * Collect Daily/Weekly/Campaign quest chests
  * Collect Mail
  * Collect Daily/Weekly/Monthly rewards from Merchants
* **Miscellaneous**
  * Pretty script output
  * Android emulator compatibility (Bluestacks, Nox, Memu)

## Push campaign/towers only

It is also possible to use the script to push campaign levels or Kings Towers only. In order to do this, simply disable any other feature in the `config.ini`, set `maxCampaignFights` and/or `maxKingsTowerFights` accordingly and use this option: `-f`.

## There are more features planned though, check them out here

* [ ] Compatibility for users who aren't as advanced in the game:
  * [x] Mercenaries
  * [ ] Bounties without auto-fill
  * [x] Arenas without skipping
  * [x] Kings Tower without factional towers
  * [x] Guild Hunts without quick battle

## CLI options

```
    _     ___   _  __        ___           _   _
   /_\   | __| | |/ /  ___  |   \   __ _  (_) | |  _  _  
  / _ \  | _|  | ' <  |___| | |) | / _` | | | | | | || | 
 /_/ \_\ |_|   |_|\_\       |___/  \__,_| |_| |_|  \_, | 
                                                   |__/  

USAGE: deploy.sh [OPTIONS]

DESCRIPTION
   Automate daily activities within the AFK Arena game.  
   More info: https://github.com/zebscripts/AFK-Daily    

OPTIONS
   -h, --help
      Show help

   -a, --account [ACCOUNT]
      Specify account: "acc-[ACCOUNT].ini"
      Remark: Please don't use spaces!

   -d, --device [DEVICE]
      Specify target device.
      Values for [DEVICE]: bs (default), dev, nox, memu

   -e, --event [EVENT]
      Specify active event.
      Values for [EVENT]: hoe

   -f, --fight
      Force campaign battle (ignore 3-day optimisation).

   -i, --ini [CONFIG]
      Specify config: "config-[CONFIG].ini"
      Remark: Please don't use spaces!

   -n
      Disable heads-up notifications while script is running.

   -r
      Ignore resolution warning. Use this at your own risk.

   -t, --test
      Launch on test server (experimental).

   -w, --weekly
      Force weekly.

DEV OPTIONS

   -c, --check
      Check if script is ready to be run.

   -o, --output [OUTPUT_FILE]
      Write log in [OUTPUT_FILE]
      Remark: Folder needs to be created

   -s <X>,<Y>[,<COLOR_TO_COMPARE>[,<REPEAT>[,<SLEEP>]]]
      Test color of a pixel.

   -v, --verbose [DEBUG]
      Show DEBUG informations
         DEBUG  = 0    Show no debug
         DEBUG >= 1    Show getColor calls > value
         DEBUG >= 2    Show test calls
         DEBUG >= 3    Show all core functions calls
         DEBUG >= 4    Show all functions calls
         DEBUG >= 9    Show all calls

EXAMPLES
   Run script
      ./deploy.sh

   Run script with specific emulator (for example Nox)
      ./deploy.sh -d nox

   Run script on test server
      ./deploy.sh -t

   Run script forcing fight & weekly
      ./deploy.sh -fw

   Run script for color testing
      ./deploy.sh -s 800,600

   Run script with output file and with disabled notifications
      ./deploy.sh -n -o ".history/$(date +%Y%m%d).log"

   Run script on test server with output file and with disabled notifications
      ./deploy.sh -n -t -a "test" -i "test" -o ".history/$(date +%Y%m%d).test.log"
```

<!-- <hr>

<div align="center">
<a href="https://github.com/zebscripts/AFK-Daily/wiki/Home">Previous page</a>
|
<a href="https://github.com/zebscripts/AFK-Daily/wiki/Supported-Devices">Next page</a>
</div> -->

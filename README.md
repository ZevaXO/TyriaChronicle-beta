# Tyria Chronicle — beta downloads

**GW2 event timers, waypoint reminders and your own goal-based lists.**

By **ZevaXO**. Requires **Windows x64 and Raidcore Nexus**. Early beta: feedback is welcome.

## Important upgrade from 0.2.15–0.2.22

Close GW2 and install 0.2.24-beta or newer by manually replacing the DLL from its ZIP. Older versions can crash or hang while unloading during a live update, including from Nexus Configure. Installing with the game closed avoids the old unload path. Keep your settings folder.

## Download

[Open beta downloads](https://github.com/ZevaXO/TyriaChronicle-beta/releases)

Download the attached **TyriaChronicle-…-windows-x64.zip** from the newest beta release, not GitHub's automatically generated Source code ZIP. Read its release notes before installing.

## Startup fix in 0.2.16-beta

The Nexus clock shortcut now registers even when its images are not ready at startup. Delayed category artwork and the header clock recover without Disable/Load. The main window still starts closed; open it with the clock or Ctrl+Shift+E.

## Install or update

1. Close Guild Wars 2.
2. Extract the downloaded ZIP.
3. Copy **TyriaChronicle.dll** into your GW2 **addons** folder, replacing the older copy when updating.
4. Start GW2 and enable **Tyria Chronicle** in Nexus.
5. Open it using the clock icon or **Ctrl+Shift+E**.

Your settings are retained when replacing the DLL. Version 0.2.1-beta enables Nexus update support. Install it manually once if you used 0.2.0-beta, then allow pre-release updates for Tyria Chronicle in Nexus. Nexus can then find newer beta DLLs here according to your update settings. Manual downloads remain available.

[Nexus information and download](https://raidcore.gg/gw2/nexus). Nexus is installed separately; this package does not include it and is not an official Nexus Library listing.

## Gw2Launcher / multiple accounts

Use the **addons folder that Nexus uses for the game instance you launch**. With localized execution this can be inside a numbered account folder, for example `Guild Wars 2/Gw2Launcher/1/addons`, rather than the main game's addons folder. Check your launcher configuration and that client's Nexus log; verify Tyria Chronicle appears under Installed in the relevant client.

Install in each separate active addon directory where you want the addon. Some launcher setups share or link folders, so multiple visible addons folders do not necessarily mean separate installations or settings.

## Why try it?

From 0.2.14-beta, category icons and the app header clock use original AI-generated silver/brass artwork. No game images were supplied as generation references for this set. The Nexus menu icon remains monochrome.


- See the event, map and a short explanation together.
- Copy a waypoint or a message with event name and time directly from a compact reminder.
- Mark an event **Done today** to stop more reminders until daily reset.
- Create your own lists, or begin with a template for Obsidian armour, Aurene weapons, HoT materials or a daily meta round.
- Choose reminders by category or individual event.
- Check Dawn, Day, Dusk and Night with the fish-marked Fishing button, and enable optional fishing reminders for Tyria or Cantha / Castora.
- Share an event or an entire train using xx:MM chat times, with Copy; paste into your chosen game chat channel yourself.

## Train planning

From 0.2.15-beta, open Edit list to choose starts, adjust estimated durations and map-change margin, and see possible overlaps. Train preview offers Find events for this gap with community-route suggestions. Chosen starts are saved per list and used by Share list; expired/unavailable choices use the next start. Reminders and the main timeline keep normal schedules. The Classic meta train template provides Piñata -> Chak Gerent -> Octovine. Estimates and suggestions do not guarantee completion or a populated map.

## Give feedback

Report problems, ask for help or share ideas on [our Discord server](https://discord.gg/3gf8n2P9KS). No GitHub account is needed to download the public beta or send Discord feedback. If you prefer GitHub, you may also [open an issue](https://github.com/ZevaXO/TyriaChronicle-beta/issues).

Please include the version shown in Settings, what you did, what happened and what you expected. A cropped screenshot helps. For incorrect event times, include the date, map, time and time zone. Remove personal details from logs and screenshots.

## Beta limitations

Schedules are bundled data, not live map status. Estimated active windows are not guarantees. List templates are farming aids, not complete crafting recipes. Daily completion is per catalog event; Ley-Line Anomaly shares Done today across all three maps until daily reset. Completion is marked manually. No GW2 API key is needed. Updates are provided through Nexus using this public repository.

This repository contains public download information and beta releases. Development source remains in a separate private repository. Package licenses and third-party attribution are included in the downloadable ZIP. Development uses AI-assisted code and documentation. Not affiliated with ArenaNet, NCSOFT, Raidcore or Blish HUD.

From 0.2.13-beta, sharing uses Copy only; experimental Say has been removed. Shackles of the Ancients countdowns and reminders are paused while its changed schedule is unverified. Festival dates cover 2026 only. The addon checks the public GitHub version feed after startup and hourly; GitHub receives ordinary connection metadata. No account telemetry is collected. No official approval is implied.

## Find gemstone rewards

Open Filters > Amalgamated Gemstone, or search for the reward name. The gemstone symbol marks a reviewed reward choice; hover it or open event details for conditions and shared daily limits. It does not detect claimed rewards.

## Weekly boss

Find Weekly boss above the event list, even before activation. Use Manage weekly boss to enable reminders or change the target. Confirm suggestions against your in-game objective. Mark Done this week directly in the event list or reminder popup to stop that boss's reminders until Monday 07:30 UTC; undo is available. No achievement completion is detected automatically.

## Snooze during fractals or other activities

Right-click Tyria Chronicle's clock icon and choose Snooze notifications for 15, 30, 60 or 120 minutes. This pauses event, weekly and fishing alerts and sounds without changing your event choices. Cancel early from the same menu or the footer's reminder summary. The pause ends automatically, or when the addon/game restarts; normal Notifications and Mute settings still apply.

From 0.2.32-beta, the Infusion train template adds Piñata -> Chak Gerent -> Octovine -> Death-Branded Shatterer, with rare-reward explanations. Planning keeps duration and travel margins and can choose a later cycle. Drakkar is an optional ongoing-event tip, not a guaranteed fifth scheduled stop.

From 0.2.34-beta, Festivals includes a Wintersday activity guide with a Crown Pavilion waypoint, activity access and daily/weekly tips. It does not invent global countdowns for instance rounds or detect festival availability and achievement progress.

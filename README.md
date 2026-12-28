# Gamer’s Haven · Rising World plugins

[Browse the latest release](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/latest) · [Download the 19-plugin collection](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/Gamers-Haven-Community-0.9.4.5-r13.zip)

Server plugins for Rising World Unity 0.9.4.5. Pick individual ZIPs below or unpack the collection and install only the plugins you want. Each ZIP includes its own instructions. This repository hosts community downloads and documentation.

## HavenQuests and HavenRPG are open for community testing

In Survival, open Inventory → Quests or type /quests. Try a field assignment and pin up to three quests. Watch the right side of the screen for progress and skill bonuses while you play.

At an OZ Service NPC, choose **Pin cost** on an augmentation or repair confirmation. Keep the materials, price and estimated time on screen while you gather supplies. Pinning does not place the order. The preview reads English confirmation text. Please report missing or incorrect costs with a screenshot and your OZ version.

HavenQuests is still growing. What quest would you like to play next? Tell us what happened, what you expected and which plugins you used. We especially want feedback on overlapping pop-ups, reconnects and reward tracking. Stay tuned for more quests!

### Optional downloads

* [HavenQuests 0.3.14-preview](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenQuests-0.3.14-preview.zip) — Survival quest journal, tracker and service pins.
* [HavenRPG 0.2.10-quests-preview](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenRPG-0.2.10-quests-preview.zip) — Quest XP receipts and skill notices with chat fallback. Replaces 0.2.8.
* [HavenControls 0.2.0-preview](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenControls-0.2.0-preview.zip) — Settings adapter for OZ Tools 0.45.0.
* [HavenPlayRewards 1.1.0-preview](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenPlayRewards-1.1.0-preview.zip) — Personal notices and admin activity settings in OZ Tools. Requires OZ Wallet for HVC. Replaces 1.0.0.

### Collection updates

* HavenPay 1.1.0 — Adds admin-only /adminpay for HVC grants. Players can still use /pay.
* HavenCraftStorage 0.3.1 — Fixes recipe synchronization during shutdown when a secondary station is missing.
* RepairChest 1.3.4-gh2 — Adds personal wrench and Loot All settings in OZ Tools and reserves repair fees and recipes for admins.

Stop the server and back up the world, wallet and all plugin data together. Extract the selected plugin folder under Plugins. Keep only one JAR per plugin and preserve existing settings, progress and ledgers. Restart and check the log before testing. Roll back offline using a matching backup if needed.

HavenQuests defaults to practice with simulated rewards. Try the field offers first. Town quests use Gamer’s Haven locations and trader IDs and need matching OZ traders. Installing the ZIP does not create those towns. Admin tools remain restricted.

For real rewards, test on a copy first with HavenRPG 0.2.10-quests-preview and OZ Wallet configured for HVC. Set mode=HVC_AND_XP in Plugins/HavenQuests/admin-rewards.properties before starting. Practice and paid journals are separate. Preserve the complete RPG profiles, including comments, and reward ledgers. Do not switch back to an older RPG against live paid data.

## Choose a plugin

| Download | Features and requirements |
| --- | --- |
| [HavenAnnouncements](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenAnnouncements-1.0.0-community.zip) | Randomized welcome, departure and PvP announcements. |
| [HavenChatRelay](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenChatRelay-0.2.3-community.zip) | **Preview** · Public chat, kill feed and optional leaderboards. Requires a Linux bot and Discord setup. |
| [HavenClaimRaids](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenClaimRaids-1.2.3.zip) | Guest damage rules and delayed offline protection for OZ claims. |
| [HavenClaimShopStartup](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenClaimShopStartup-1.0.1-community.zip) | Checks the extra claim offer in OZ Shop with OZ Land Claim. |
| [HavenClaimStarter](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenClaimStarter-1.0.0-community.zip) | Grants 4,000 HVC to new players via OZ Wallet. Check existing payouts first. |
| [HavenFerry](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenFerry-0.5.6-community.zip) | Clickable ports and HVC fares via OZ Wallet. |
| [HavenAdminBlueprints](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenAdminBlueprints-1.0.1.zip) | Admin blueprint allowances and /bprefresh. |
| [HavenPay](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenPay-1.1.0.zip) | Send HVC to online players with /pay. |
| [HavenCraftStorage](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenCraftStorage-0.3.1.zip) | Pull the selected quantity from linked chests in OZ claims. Stack twice within one second to deposit matching items. |
| [HavenDeathGear](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenDeathGear-0.2.1-community.zip) | Protect hotbar and equipment on death. Test recovery with disposable gear. |
| [HavenDeathMarker](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenDeathMarker-1.0.0-community.zip) | Last-death pin for RisingWorldAtlas 1.0.1. |
| [HavenWatch](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenWatch-0.2.2.zip) | Claim and activity alerts. [Configure OZMail and webhooks](#havenwatch-setup). |
| [HavenHorseStable](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenHorseStable-1.1.1-community.zip) | Horse sales and restocking with OZ plugins and HVC. |
| [HavenNightVision](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenNightVision-1.0.3-community.zip) | **Work in progress** · Admin lighting with `/nightvision`. |
| [HavenNightVote](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenNightVote-1.0.1-community.zip) | Vote for morning with `/skipnight`. Admins can use `/forceskip`. |
| [HavenPlayRewards](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenPlayRewards-1.0.0-community.zip) | Active play and daily streak rewards via OZ Wallet using HVC. |
| [HavenRPG](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenRPG-0.2.8-community.zip) | **Preview** · 0.2.8 · Seven skills, including Taming with AnimalBreeding 0.7.46. Choose perks every 10 levels through 60. Reset Skills costs 3,000 HVC via OZ Wallet and keeps levels, XP and titles. Open `/skills` or `/rpg`. |
| [HavenNPCs](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/HavenNPCs-0.9.8-community.zip) | Rent four worker types. Requires the HavenSpinner folder, merchant settings, HVC, OZ dependencies and HavenCraftStorage. |
| [RepairChest](https://github.com/CptCappi/Gamers-Haven-Rising-World-Plugins/releases/download/rw-0.9.4.5-r13/RepairChest-1.3.4-gh2.zip) | Unofficial fork with wrench, confirmation and Loot All. Install only one version. |

## HavenRPG Mining XP per credited terrain removal

Prospect awards 20–50 gold, tungsten or aluminum ore per successful roll on regular stone. The level 10 chance remains 0.7%. Only ore that fits in your inventory is awarded.

- 0.25 XP for dirt, dry dirt, sand and gravel
- 0.5 XP for regular stone
- 1 XP for desert stone, sandstone, volcanic rock, obsidian, glowing obsidian and sulfur
- 2 XP for iron and coal
- 3 XP for gold and aluminum
- 4 XP for tungsten
- 5 XP for Hellstone and glowing Hellstone

## Recipe progression and HavenRPG

Before upgrading to 0.2.6, stop the server and back up the world and complete HavenRPG folder. Replace only the JAR. Builds before 0.2.1 need the matching backup after profiles migrate to schema 4.

HavenRPG tracks its own XP. Leave the native Rising World statistics intact when installing it or starting a new RPG season. Clearing item history in Statistics.db can make learned recipes appear locked. The distributed plugin does not require a native stats reset.

Back up your world and plugin data together. If recipes disappear after a manual reset, preserve your current save and the last pre-reset backup before attempting recovery. Replacing a whole world with an older backup can erase newer progress.

## HavenWatch setup

Install only the HavenWatch folder under Plugins. Keep the relay folder outside the game and copy watch.properties.example to watch.properties beside the JAR. Local audit logging is the default. The two-chunk warning includes diagonals and checks new claims after the initial scan. Denied claim placements can be missed. Review alerts before taking action.

### OZMail without Discord

1. Install OZ Mail 0.5.3 with plugin system reports. Start it once to generate world settings, then stop the server and back up both plugin folders.
2. Open `Plugins/OZMail/settings.<world>.json` for the active world. Find the existing `trustedPluginSenders` array and append `"HavenWatch"` with the exact capitalization. Preserve every existing entry and separate entries with commas.
3. In `Plugins/HavenWatch/watch.properties`, replace the example IDs with trusted moderators’ **in-game database IDs**. Use players who have joined this world and have known names. Steam and Discord IDs will not work.

```properties
delivery=mail
mailRecipients=12,34
radius=2
timezone=UTC
```

### Discord webhook or custom HTTPS webhook

1. Set `delivery=relay` in watch.properties. For OZMail fallback, complete the mail setup above and change only the delivery value to `relay-mail`.
2. For Discord, create a webhook under the private staff channel’s **Edit Channel → Integrations → Webhooks**. Copy its URL and the channel ID (enable Developer Mode to copy IDs). Check channel permissions before testing. No bot token is needed.
3. Create the outbox directory beside the JAR. Let the game write files there and give one restricted worker account permission to read files and rename them in that directory. Supply these variables through a protected service environment file outside the repository. Replace all placeholders.

```ini
WATCH_OUTBOX=/srv/game/Plugins/HavenWatch/outbox
WATCH_ROUTE=discord-webhook
WATCH_CHANNEL=YOUR_CHANNEL_ID
WATCH_WEBHOOK=https://discord.com/api/webhooks/WEBHOOK_ID/WEBHOOK_TOKEN
```

For a custom endpoint, use `WATCH_ROUTE=webhook`, omit WATCH_CHANNEL and set WATCH_WEBHOOK to your private HTTPS URL. Accept JSON POSTs with `source`, `id` and `report`. Deduplicate by id and respond with HTTP 2xx. Keep webhook URLs secret.

4. Start one persistent worker with Python 3.10+ using `python3 -I -u /path/to/relay/relay.py` with those variables loaded. Configure your service manager to start it on boot. Mail-only delivery skips this step.

### Check delivery

Create an empty `test.once` beside HavenWatch.jar and start the server. Allow about 30 seconds for grouping, then check the staff mailbox or endpoint. Relay success leaves a `.sent` receipt. With fallback enabled, exhausted sends become `.mail` for the plugin to process. Check `.mailed` or `.failed` and the server log. A stopped worker leaves queued files pending until it resumes. The bundled README also covers bot delivery and team exemptions.

## Install and update

1. Back up your world and Plugins folder. Test on a copy before going live.
2. Stop the server. Read the selected README and install its dependencies separately.
3. Place the plugin folder under `Plugins`. For updates, replace only the matching JAR and preserve settings and player data. Keep the Discord bot outside the server folder.
4. Start the server, check the log and test the feature. To roll back, stop the server and restore the matching backup.

The public builds passed local archive checks. In-game coverage varies. Night Vision remains experimental. For Discord, tell players what will be shared, verify private messages stay private and keep credentials out of public files.

## Credits and feedback

The unofficial RepairChest fork is based on [mahagst’s RepairChest](https://github.com/HaggerShose/rw-repair-chest). Its MIT license and the Gson license are in the download.

Report issues with the plugin version, game build, steps and a short redacted log. Never include tokens, player identifiers, private settings or world data.

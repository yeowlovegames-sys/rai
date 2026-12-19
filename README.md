# Rai

A public Discord bot with a home server and a request-and-approve door for everyone else: economy, arcade and
minigames, moderation, community tools, **song identification** (`.scan` / `/scan`), a staff rule radar,
dot-to-image scam alerts and a security scanner (home server), and slash commands that also work from a personal install.
Python, [discord.py](https://github.com/Rapptz/discord.py) 2.4+, hosted on WispByte.

Current version: **v1.48.1** `reliability-and-shutdown-care`

**The idea:** anyone can add Rai, but nothing works in a server until the **seed** (the absolute owner) approves it.
After that, the server runs Rai under its **own** rules. The seed keeps control of the bot itself, the server controls
everything inside it.

- [Quick start](#quick-start) · [Configuration](#configuration-environment-variables) · [Public servers](#public-servers) · [Commands](#command-reference)
- [Song scan](#song-scan-scan--scan) · [Permission tiers](#permission-tiers) · [Slash commands](#slash-commands-for-everything)
- [Project layout](#project-layout) · [How it is wired](#how-it-is-wired) · [Adding a command](#adding-a-command)
- [Testing](#testing) · [Changelog](#changelog-latest) · [Behaviour notes](#behaviour-notes)

## Quick start

```bash
git clone <your-repo-url>
cd <repo>
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bat
:: Windows Command Prompt
.venv\Scripts\activate.bat
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Then install and start Rai:

```bash
python -m pip install -r requirements.txt
```

```powershell
# Optional for local development; production secrets should be set as host environment variables.
Copy-Item .env.example .env
python main.py
```

```bash
# macOS / Linux
# Optional for local development; production secrets should be set as host environment variables.
cp .env.example .env
python main.py
```

On WispByte, set `DISCORD_TOKEN` and other values in the service's environment/Variables panel; Rai reads them
through `os.environ`. A local `.env` file is optional and is not required in production. Persistent JSON stores
(`economy_db.json`, `bot_config.json`, `cooldowns.json`, `name_optout.json`, the translation cache and staff activity
history) and database backups are kept under `data/`; logs are kept under `logs/`. `.env`, `cookies.txt` and the data
files are listed in `.gitignore`: never commit them. For a fresh WispByte deployment, upload/preserve `data/` through
the server's file manager because Git deployments omit it. On startup, legacy root-level stores and backups are moved
into `data/` when no file with the same name is already there.

Invite the bot with the `bot` and `applications.commands` scopes (`.invite` prints a ready link with the permissions
Rai needs). Enable the **Server Members** and **Message Content** privileged intents in the Developer Portal.

## Configuration (environment variables)

Set production values in WispByte's environment/Variables panel. `.env` is optional and intended only for local
development.

| Variable | Required | What it does |
|---|---|---|
| `DISCORD_TOKEN` | yes | bot token |
| `SEED_IDS` | recommended | comma-separated bootstrap user IDs with absolute-owner ("seed") authority. Seeds receive access requests; existing seeds can also manage additional seed users and roles with `.seed` |
| `HOME_GUILD_ID` | no | the home server id. `0` = no home server, every server (including your old one) must be approved. Blank = the default in `config.py` |
| `PUBLIC_GUILDS` | no | `1` (default) = other servers may ask for access. `0` = home server only, the bot leaves every other server |
| `PORT` | no | keep-alive web server port (default `8080`) |
| `TRANSLATE_URL` / `TRANSLATE_KEY` / `TRANSLATE_EMAIL` | no | auto-translation backend (falls back to MyMemory) |
| `STAFF_ANNOUNCE_CHANNEL_ID` / `PROMO_ADMIN_CHANNEL_ID` | no | staff channels |
| `PROMO_TZ` / `PROMO_HOUR` / `PROMO_ANCHOR_DATE` | no | promotion scheduler |
| `AUDD_API_TOKEN` | for `.scan` | [AudD](https://dashboard.audd.io) API token |
| `SCAN_CLIP_SECONDS` | no | snippet length, clamped to 12-15 (default `15`) |
| `SCAN_MAX_UPLOAD_MB` | no | biggest uploaded clip accepted (default `50`) |
| `SCAN_AUTO_RETRY` | no | `1` = try a second window when the first has no match (default `1`) |
| `YTDLP_COOKIES_FILE` | no | Netscape `cookies.txt` for YouTube bot-checks / age gates |
| `FFMPEG_PATH` | no | path to ffmpeg *on the machine running the bot* (leave blank to auto-detect) |
| `SPOTIFY_CLIENT_ID` / `SPOTIFY_CLIENT_SECRET` | no | enables exact Spotify links/cover for `.scan` matches and `.scan <spotify link>` |

The home server id (`ALLOWED_GUILD_ID`), channel ids and role names are constants at the top of `config.py`.


### Global command prefix (`.prefix`, Root)

The Root-only `.prefix` command changes Rai's global default prefix. It accepts any non-empty printable text;
spaces inside a prefix are allowed, while whitespace-only and control-character values are rejected. The command
takes the entire remainder of the message, so a multiword prefix can be set like this:

.prefix hello world

Afterward, use that prefix before commands, for example `hello world ping`. You can also mention Rai before a
command if you forget the prefix. In an approved public server, that server's `.guild prefix` setting still
overrides the global prefix; its separate validation rules are unchanged.

### Runtime settings (`.config`, no restart)

`.config` (seed) edits values and lists live; they are saved in `bot_config.json`.

`.config` lists every group in short form (setting and value only). `.config <group>` shows one group with descriptions,
ranges and whitelist ids. A changed setting shows ✎ and its default; on/off settings show ✅ / ❌.

| Group | Holds |
|---|---|
| `general` | telemetry, DM access, spam guard, `.buy` / `.clearall` limits, `.scan` |
| `leveling` | XP and level roles |
| `scanner` | compromised-account scanner (`scan_*`, `contain_*`, `compromise_*`) |
| `raid` | antiraid and lockdown |
| `alt` | alternate-account guard |
| `rules` | rule radar and dot-to-image scam alerts |
| `servers` | public-server access (`guild_*`, `request_whitelist`, `open_installs`) |
| `rob` | `.rob` rules |
| `staff` | `.staffactivity` |

| Key | Default | Meaning |
|---|---|---|
| `guild_access_open` | on | servers may request access. Off = new unapproved servers are left at once (approved ones are unaffected) |
| `guild_min_members` | 0 | servers below this member count can't request access |
| `guild_pending_days` | 7 | days a server may sit unapproved (no request made) before the bot leaves |
| `guild_request_cooldown` | 24 | hours a denied / revoked server must wait before asking again |
| `guild_max_approved` | 50 | most approved servers at once; further requests are refused |
| `guild_welcome` | on | post the intro message when the bot joins an unapproved server |
| `raid_join_threshold` / `raid_window_secs` / `raid_alert_cooldown` | 5 / 10 / 60 | antiraid: joins past the threshold inside the window trip an alert, at most one alert per cooldown |
| `raid_autokick` | off | during a confirmed raid, kick (never ban) burst joiners younger than `raid_autokick_max_age_hours`; older accounts in the same burst are left alone |
| `lockdown_enabled` / `lockdown_action` / `lockdown_minutes` | on / timeout / 15 | raid lockdown, response mode (0 alert, 1 timeout, 2 kick, 3 quarantine), and automatic lock duration |
| `lockdown_timeout_mins` / `lockdown_max_age_hours` | 60 / 72 | timeout length and the account-age gate for normal lockdown actions |
| `lockdown_raise_verification` / `lockdown_verif_level` | on / high | temporarily raise the server verification level while a lockdown is active |
| `alt_enabled` / `alt_action` / `alt_threshold` | on / alert / 5 | alternate-account joins, action mode, and trigger score |
| `alt_min_age_hours` / `alt_soft_age_hours` / `alt_rejoin_mins` | 168 / 720 / 120 | hard/soft account-age scoring and the rejoin lookback |
| `contain_dm_notice` | on | DM a contained account recovery steps for password, 2FA and app review |
| `compromise_join_age_secs` | 3600 | account age (seconds) under this at join always raises the compromised-account flag |
| `scam_alert_enabled` | on | enable or disable dot-to-image scam alerts |
| `staff_show_roles` | on | show staff role names in `.staffactivity`; `.staffactivity off` hides names without changing counts or status |
| `songscan_enabled`, `songscan_cooldown`, `rob_enabled`, `telemetry`, ... | | see `CONFIG_SCHEMA` in `config.py` |

Whitelists / blacklists (`.cfg add <list> <id>` / `.cfg remove <list> <id>`):

| List | IDs | Effect |
|---|---|---|
| `guild_whitelist` | server | approved automatically the moment the bot joins (default modules, no request) |
| `guild_blacklist` | server | refused and left on sight (same as `.guilds block`) |
| `request_whitelist` | user | may request access for a server without being its owner / admin, and skips the member minimum |
| `spam_whitelist` | user | skips the command spam guard in every server |
| `dm_whitelist` | user | may use DM commands without being in the home server |
| `scan_whitelist`, `rules_whitelist` | user | never touched by the compromised-account scanner / rule radar |
| `xp_ignored_channels`, `rules_ignored_channels` | channel | no XP / no rule-radar alerts there |

### Command switches and owner lists

The seed can persist per-command overrides in `economy_db.json`:

```
.cmdswitch <command> <on|off>                    # global default
.cmdswitch <command> <on|off> user <@user|id>    # one user
.cmdswitch <command> <on|off> role <@role|id>    # members with a role
.cmdswitch list
```

For a member, a matching user setting takes precedence over role settings, which take precedence over the global
setting. No override means the command remains enabled; Seeds bypass these switches. This is separate from
`.guild command <name> on|off`, which applies only within that public server.

The seed can manage the Seed allowlist with `.seed add <@user|@role>`, `.seed remove <@user|@role>`, and
`.seed list`. Added users and members with an added role receive Seed permissions, so reserve this command for
trusted operators. `.cosmicowner add <@user|@role>`, `.cosmicowner remove <@user|@role>`, and `.cosmicowner list` manage the
database-backed Cosmic Owner lists. IDs built into the environment cannot be removed through Discord.

## Public servers

### The flow

1. **Bot is added to a server.** It is recorded as `none`, posts a short intro, and has **no features** there.
   `.invite`, `.about`, `.sigil`, `.access` and `.requestaccess` still work, so people can find out what Rai is.
2. **Request.** The server owner or an Administrator runs `.requestaccess <why you want me here>` (also `/requestaccess`).
   Every seed gets a DM with the server's name, id, members, owner, my permissions there, the reason, and three buttons:
   **approve** (default modules), **approve…** (pick modules), **deny** (optional reason). The buttons are persistent and
   keep working after a restart. If no DM goes through, the request is posted in the home staff-log channel.
3. **Decision.**
   - *Approved:* the server and its owner are told how to configure it.
   - *Denied:* the reason is sent, the bot leaves, and the server must wait `guild_request_cooldown` hours before asking again.
4. **Running it.** The server configures itself with `.guild`. The seed manages every server with `.guilds`.
5. **Housekeeping** (on startup and hourly): the bot leaves blocked, denied and revoked servers, servers that never asked
   within `guild_pending_days`, and requests nobody answered for 30 days.

Statuses: `none` (joined, no request) · `pending` · `approved` · `denied` · `suspended` (dormant, bot stays) · `revoked`.
The home server is never gated and keeps every feature.

### Who controls what

| | Seed | Server owner / Administrator | Everyone else |
|---|---|---|---|
| Approve, deny, suspend, revoke, block a server; grant modules; lock rules; `.config`; owner tools in any server | yes | no | no |
| Prefix, modules on/off (granted ones only), staff roles, log channel, channel limits, command switches, rules | yes | yes | no |
| Moderation commands | yes | yes | the server's own staff roles or Discord permissions |

Root and cosmic-owner ranks have **no** special standing in another server: no spam-guard bypass, no moderation
immunity, no `.annc`. Discord's own role hierarchy decides who can act on whom there.

### Modules (granted by the seed per server)

| Module | Contains | Default |
|---|---|---|
| `economy` | wallet, bank, daily, shop, pay, rob, leaderboard, profile | granted |
| `games` | minigames | granted |
| `fun` | memes, anime / movie picks, social commands, jokes, calc | granted |
| `utility` | ping, userinfo, serverinfo, timezone, reminders, alarm, polls, pocket tools, togif | granted |
| `songscan` | `.scan` | granted |
| `moderation` | warn, mute, kick, ban, purge, lockdown, snipe, mod log | granted |
| `arcade` | betting console, coinflip, dice, slots (gambling) | **seed opt-in** |

Always home-server / seed only: the compromised-account scanner, rule radar, levels and level roles, AFK, suggestions,
and the owner commands (`.config`, `.bot`, `.prefix`, `.cosmic*`, `.estop`, `.$set`, `.winrate`, `.betcd`, ...).
A server can switch a granted module off; it can never grant itself one.

### Server settings (`.guild`, owner / Administrator)

| Command | Effect |
|---|---|
| `.guild` | overview of every setting |
| `.guild prefix <1-3 chars>` / `reset` | this server's own prefix (the default `.` clashes with other bots) |
| `.guild module <name> on\|off` | switch a granted module |
| `.guild staff <trial\|junior\|senior\|operator> add\|remove @role` | map your own mod roles. A higher tier also counts for lower ones |
| `.guild log #channel` / `off` | where mod logs and staff alerts go |
| `.guild channels allow\|deny\|clear #channel` | limit commands to certain channels (admins are exempt) |
| `.guild command <name> on\|off` | turn one command off in this server |
| `.guild rule <key> <value\|reset>` | tune a rule (below) |

| Rule | Default | Meaning |
|---|---|---|
| `native_perms` | on | moderation follows Discord permissions (off = only roles from `.guild staff`) |
| `mod_dm` | on | DM members when they are warned / muted / kicked / banned |
| `telemetry` | off | append the `-# [DEBUG]` footer to replies |
| `rob_enabled` | off | members may use `.rob` |
| `clearall_enabled` | on | allow `.clearall` |
| `spam_max_cmds` | 15 | commands one member may send per burst (3-100) |

Staff checks in a server pass for: the seed, the server owner, Administrator, a role mapped to that tier (or a higher one),
and, while `native_perms` is on, the matching Discord permission (`moderate_members` = trial, `kick_members` / `ban_members` =
junior, `manage_channels` = senior, `manage_guild` = operator).

### Seed control (`.guilds`)

```
.guilds                         overview: door state, pending / approved / suspended servers
.guilds pending | approved | all | info <id|here>
.guilds approve <id> [modules]  .guilds deny <id> [reason]
.guilds suspend <id> [reason]   .guilds resume <id>        .guilds revoke <id> [reason]   (revoke also leaves)
.guilds modules <id> +arcade -songscan
.guilds rule <id> <key> <value|reset>      force a rule (ignores locks)
.guilds lock <id> <rule> | unlock <id> <rule>   freeze a rule so the server can't change it
.guilds block <id> [reason] | unblock <id> | leave <id> | note <id> <text>
.guilds open | close            accept new requests or not
```

### Growth and identity (work in every server, approved or not)

- `.invite` the add link with the permissions Rai needs, and the three steps to unlock it
- `.about` live numbers: servers, people reached, commands, uptime, version
- `.sigil [@user | server]` the **signature**: a unique 5x5 mirrored emoji rune and a two-word title (for example
  "Velvet Comet") derived from the id. The same id always gives the same sigil, so it works as a shareable identity card

### Known limits

- Wallets and XP are global across servers (a user has one balance). Level roles, AFK and the scanners are home-only.
- Moderation slash commands outside the home server are prefix-only (staff commands go to the home-server slash bucket).
- A new server needs the seed to be reachable by DM or the home staff-log channel; otherwise the request stays pending.
- Above 100 servers Discord requires bot verification for the Server Members and Message Content intents.
- Large member caches (`chunk_guilds_at_startup`) cost memory as the server count grows.

## Command reference

| Area | Commands |
|---|---|
| Access | `.requestaccess` `.access` `.guild` `.guilds` (seed) `.invite` `.about` `.sigil` |
| Economy | `.daily` `.balance` `.pay` `.shop` `.rob` `.leaderboard` `.profile` ... (module `economy`) |
| Arcade / games | betting console, coinflip, dice, slots (`arcade`); minigames (`games`) |
| Fun / utility | memes, social, calc, ping, userinfo, serverinfo, timezone, reminders, alarm, polls, `.togif`, `.scan`, `.identify` |
| Name / nickname | `.name [@user|id] <new name>`; `.name reset [@user|id]`; `.name optout` / `.name optin` |
| Social actions | `.slap [@user]` `/slap user:<member>` · `.hug [@user]` `/hug user:<member>` · `.pat [@user]` `/pat user:<member>` |
| Moderation | `.warn` `.mute` `.kick` `.ban` `.clearall` `.lockdown` `.snipe` `.modlog` ... |
| Raid protection | `.raidstatus` `.raidunlock` `.raid lock\|unlock\|hard lock\|quarantine` `.altwhitelist` |
| Scam alerts | `.scamoptout` (Trial Mod+; opt out/in of personal pings) |
| Cooldown rules | `.cooldown` (root): `list`, `modules`, `check <cmd>`, `global\|module\|cmd <name> <time\|off> [user\|channel\|guild]`, `reset`, `bypass on\|off` |
| Owner (seed / root) | `.config` `.seed` `.cmdswitch` `.bot` `.prefix` `.ver` `.slashsync` `.release` `.estop` `.cosmic*` |

`.help` has the full, per-category list with usage for every command, including a **Server Access** page.

Target another member with `.slap @user`, `.hug @user`, or `.pat @user`; the slash versions provide a user selector.
Omit the target to keep each command's existing solo-action fallback.

### Dot-to-image scam alerts (home server)

An edit from a message containing only `.` to one with image attachments sends an advisory alert to channel
`1575132306002288722`. The detector supports multiple images and does not delete the message or punish its author.
The Seed-controlled `.config` setting `scam_alert_pings` defaults to `false`: alerts still post, but nobody is pinged.
The Seed can enable/disable mentions with `.config set scam_alert_pings on|off`. Trial Mod+ staff can run
`.scamoptout` to toggle their own pings; every alert reminds staff of this command. Messages from other servers
are not forwarded to the home channel.

## Staff promotions and activity (home server)

| Command | Who | What it does |
|---|---|---|
| `.promotions` | anyone | the staff promotion schedule and wait times (`.promotions post` pings staff, Administrator+) |
| `.promoinfo [@staff]` | anyone for themselves, Administrator+ for others | rank, last promotion, next rank and when the wait ends |
| `.promoset @staff <today\|14d\|2w\|2026-11-20\|clear>` | Administrator+ | sets the date of a member's last promotion |
| `.promoqueue` | Administrator+ | staff whose wait time is complete (a review, never an automatic promotion) |
| `.staffactivity [range] [division] [active|meets|inactive] (.sa) staff message counts over any range, e.g. .sa 2w mod, .sa 1w inactive; .sa on|off shows or hides staff roles | Administrator+ | staff message counts over any range, e.g. `.sa 2w mod`; `.sa on|off` shows or hides staff roles |

The ladder lives in `core/staff_rules.py` (day ranges such as `16-18` are kept as written; a boost never lengthens a wait).
A promotion is recorded when a staff role goes up, or by hand with `.promoset`. `.staffactivity` reads
`staff_activity.json`, where every staff message is kept to the second for `staff_activity_days` (default 60) Each line shows messages/target (the 🟢 threshold for that division), the role if shown, and when the member's last tracked message was; the division heading lists its 🟢 / 🟡 / 🔴 totals. 'none tracked' means no message in the kept history. so any range
is counted exactly. 🟢 needs `staff_active_per_week`, 🟡 needs `staff_min_per_week` (defaults 70 / 25), scaled to the range
and by division (Support and Moderation 1.0, Operations 0.8, Administration 0.6). Time before tracking began and while
the bot was offline is excluded and the thresholds shrink to match, so missing history never turns anyone 🔴 by itself.
`staff_ignored_channels` skips channels. Use `.staffactivity off` to hide staff role names in the report, or `.staffactivity on`
to show them again; the message counts, ranges and status tiers are unchanged. This display preference is saved in
`bot_config.json`.

## Song scan (`.scan` / `/scan`)

Identifies the song in a YouTube video, a YouTube Short, or an uploaded clip.

```
.scan https://www.youtube.com/watch?v=VIDEO_ID
.scan https://youtu.be/VIDEO_ID 45          # start listening 45s in
.scan https://www.youtube.com/shorts/ID
.scan https://youtu.be/VIDEO_ID 1:30        # 45, 1:30 and 1m30s all work, order does not matter
.scan https://open.spotify.com/track/ID     # song card for a Spotify track link
.scan                                       # with an attached mp4 / mov / mp3 / wav / ogg / webm
/scan url:<link> start_time:45              # slash version (also has a `file` option)
```

You can also reply to a message that contains a clip or a YouTube link with `.scan`.
Aliases: `.shazam`, `.whatsong`.

**How it works**
1. For YouTube links, yt-dlp reads the video metadata first. If YouTube already lists the track and artist
   ("Music in this video"), that is used and nothing is downloaded.
2. Otherwise only a short audio section is downloaded (or the attachment is used), and ffmpeg trims a
   12-15 s mono MP3. Silent snippets are skipped.
3. [AudD](https://audd.io) fingerprints the snippet. With an automatic start time (10 s in, or 0 for clips
   under 15 s) one later window is tried before giving up.
4. The reply is an embed with song, artist, album, release date and YouTube / Spotify links. With no match it
   says so and suggests a different `start_time`.

All temporary files live in one directory that is deleted in a `finally` block, even on errors.
yt-dlp runs as a subprocess so it can be killed on timeout.

**Spotify (optional).** Create an app at the Spotify developer dashboard and put its client id/secret in
`SPOTIFY_CLIENT_ID` / `SPOTIFY_CLIENT_SECRET`. Matches are then looked up on Spotify for the exact track link,
cover art and length. Without the keys nothing breaks: AudD's own Spotify link or a Spotify search link is used.
Every Spotify call is optional, time-boxed (5 s) and its errors are swallowed.

**If `.scan` does nothing:** check the live prefix with `.prefix` (or `.guild` in a public server). If it is not the
one you typed, `.scan` can't trigger.

**Requirements:** `AUDD_API_TOKEN`, `yt-dlp` and `ffmpeg`. ffmpeg is taken from `FFMPEG_PATH`, then the system
`PATH`, then the static build bundled by the `imageio-ffmpeg` package (no root needed).

**Troubleshooting**
- YouTube links suddenly fail: `pip install -U yt-dlp` (newer yt-dlp versions may also want a JS runtime such as Deno).
- "confirm you're not a bot": set `YTDLP_COOKIES_FILE`, or upload a screen recording instead.
- Treat `cookies.txt` like a password and use a throwaway account if you can.

## Find members from a description (`.identify` / `/identify`)

```
.identify yellowish pfp, letter A in the name, rank higher than ollie
/identify clues:blue pfp, account older than 3 years, server: Cool Place
```
Aliases: `.guesswho`, `.idm`. Clues are comma-separated and every one must match. A clue the bot can't read is listed under
"not used", never guessed.

| Clue | Examples |
|---|---|
| Avatar | `blue pfp`, `reddish avatar` (the `-ish` form is looser), `default pfp`, `animated pfp` |
| Name | `letter Q in the name`, `name starts with j`, `name ends with ce`, `name has 5 letters`, `number in the name`, `name has "rock and roll"` |
| Account / join age | `account older than 3 years`, `account 3 years old`, `joined less than 1 month ago`, `joined in 2024` |
| Rank | `rank higher than @user`, `role higher than @role` (or a role name), `role higher than @user`, `level above X`, `richer than X`, `level over 10`, `worth under 5k` |
| Other | `has role mod`, `no roles`, `bot`, `human`, `booster`, `has nickname` |
| Server | `server: <name or id>` |

- **Real age is not searchable.** Discord has no such field, so "16 yrs old" is reported back. Use the account age.
- **Avatar colour** is the share of pixels per colour in a 32x32 copy of the avatar (needs `pillow`; without it colour
  clues are skipped). Avatars are only fetched when 150 members or fewer still match the other clues, results are cached.
- **Which server.** Default: the server you run it in, if the bot is there. From a DM, it searches the home server (or
  an approved one you share). If you run a personal install in a server Rai is not in, it cannot inspect that server's
  member list and will say so rather than silently search another server; use `server:` to select a server Rai is in
  that you belong to. On a personal install, this also includes non-denied servers Rai is in but has not approved yet
  (denied, suspended and revoked servers stay closed). Bot masters can name any server Rai is in. A user install does
  not grant access to a server roster; slash replies from outside Rai's servers are ephemeral.
- **Personal installs, everywhere.** With `open_installs` on (default, `.config`), anyone can run the open modules
  (utility, songscan, fun) from their own install of the app: DMs, group DMs and any server, approved or not, no shared
  server needed. Economy, moderation, owner and home-only commands stay gated. A server the owner denied, suspended or
  revoked stays closed. Where Rai isn't in a server it still can't see that server's member list: `.identify` then needs
  `server:` for a server Rai is in, or Rai must be invited to the target server.
- Code: `core/identify_rules.py` (parser + matcher, no discord import, unit tested) and `cogs/identify.py` (the command).

## Roblox avatar copy (`.rbxcopy` / `/rbxcopy`)

Finds Roblox avatar items that match a look. Works like `.scan`: open to everyone, also from a personal install.

- **Profile link, id or username** (`.rbxcopy https://www.roblox.com/users/123456/profile`): lists the exact items that avatar
  wears right now, with prices and catalog links. Exact, it is Roblox's own data.
- **Screenshots** (attach a front image, and a back image if you have one; one image = front; `/rbxcopy front: back:`):
  Rai cuts the figure out of a plain background, reads the hair / shirt / pants colours, searches the catalog and ranks
  hits by thumbnail colour. A colour-based guess, not an exact copy. Needs Pillow.
- Images win when both are given. 15 s cooldown per user. A bot can't equip items on your account; open each link.
- Logic: `core/avatar_rules.py`, tests: `tests/test_avatar_rules.py`.

## Permission tiers

Bot-level tiers (they apply in the home server; in other servers only the seed row counts):

| Tier | Who | Examples |
|---|---|---|
| **seed** | `SEED_IDS` environment bootstrap list and users/roles managed by `.seed` | `.config`, `.guilds`, `.seed`, `.cmdswitch`, `.botmaster`, `.cosmicowner`, `.botpfp`, `.premium grant`, hard locks |
| **cosmic owner** | seed + `COSMIC_OWNER_IDS` + `.cfg add cosmic <user>` + users/roles managed by `.cosmicowner` | `.cosmicburn`, `.cosmicdm`, `.$set`, `.winrate` |
| **root** (= bot master) | `ROOT_OWNER_IDS` + `.cfg add root <user>` | `.bot`, `.estop`, `.prefix`, `.release` |
| member | everyone | the rest |

"root" and "botmaster" are the same tier. Every "access denied" message comes from
`permissions.denial_text(need, user)`, so the wording always names the tier the gate really checks.

Moderation tiers (trial, junior, senior, operator): in the home server they come from role names in `config.py`;
in a public server they come from the server's own roles and Discord permissions (see [Server settings](#server-settings-guild-owner--administrator)).

## Slash commands for everything
On start-up `core/slash_bridge.py` adds `/name args:<text>` for every prefix command that has no slash version
(existing slash/hybrid commands are never overridden, aliases are not generated). Discord caps a bot at 100 global
+ 100 per-guild commands, so member commands are global and staff/channel-bound ones are home-server only.
The slash command runs the real prefix command through `bot.invoke`, so every guard applies, including the public-server
gate. Discord is only synced when the command set changed (fingerprint stored as `slash_fp` in the db).

**Personal install (use `/commands` from your own account).** Every global command is flagged for user installs
and for DMs, group DMs and servers (`apply_user_install`). Members get the link with `.install`. A command used
from a server the bot is **not** in is treated like a DM: it is bound to the home server (or an approved public
server the user shares with the bot), so only members of those can run it, and channel commands such as `.clearall`
still need the server itself. A server the bot **is** in (home, approved or still pending) goes through the normal gate.
One manual step: Developer Portal > your application > **Installation** > tick **User Install**.

**Sync.** The home-server set and the global set are pushed independently, and any error is logged instead of
silently skipping the rest. `.slashsync` (Root) shows the counts and whether Discord is up to date;
`.slashsync force` pushes the commands right now and prints the result per set.

**If slash commands are missing or do nothing**
1. `.slashsync`: if it says Discord is not up to date, run `.slashsync force` and read the result.
2. `forbidden: re-invite the bot with the applications.commands scope`: the bot was invited without that scope.
3. Commands exist but never appear in DMs / other servers: User Install is not enabled in the Developer Portal,
   or the app was added before it was enabled. Remove and re-add it with the `.install` link, then restart Discord.
4. In a public server a command answers "this server isn't approved yet" or "the X module is off": see [Public servers](#public-servers).
5. Discord can take a few minutes to show new commands; restart the Discord client if they are still missing.

## Project layout

```
main.py                 start web server, bot.run(TOKEN), flush DB on exit
config.py               env/IDs, PUBLIC_GUILDS, BOT_VERSION, CHANGELOG*, colors, intents, CONFIG_SCHEMA/LISTS, cfg helpers
database.py             load/save/flush db, backups, prune_runtime_state, shared runtime state
i18n.py                 translation + cache flusher
permissions.py          tiers, mod-role checks, guild_staff_ok (public servers), parse_target, hierarchy
utils.py                telemetry, formatting, tz, cooldowns, staff alerts/logs (per-server log channel), helpers
http_client.py          pooled HTTP (GET/POST JSON, multipart POST) + circuit breakers
core/web.py             Flask keep-alive (start_web_server)
core/bot.py             RaiBot/RaiContext, global_guard, error handlers, setup_hook, on_ready
core/guild_access.py    PUBLIC SERVERS: state + rules (GuildBook / `book`): request, approve, modules, rules, locks (pure)
core/guild_gate.py      PUBLIC SERVERS: foreign_gate(ctx) runtime check, GuildDenied, command -> module map
core/signature.py       the sigil generator (pure)
core/slash_bridge.py    auto `/command` for every prefix command that has no slash version, personal-install flags
core/rob_rules.py       pure rules for the member `.rob` (unit tested, no discord import)
core/nick_rules.py      pure target/name validation for `.name` (unit tested, no discord import)
core/identify_rules.py  pure parser + matcher for `.identify` (unit tested, no discord import)
core/raid_rules.py      pure raid surge, account-age, rejoin and alternate-name scoring rules (unit tested)
core/staff_rules.py     pure promotion ladder, wait times (single days and ranges) and time-span parsing (unit tested)
core/staff_activity.py  pure staff message store, exact range counts and Green / Yellow / Red thresholds (unit tested)
core/cooldown_rules.py  pure cooldown rule resolution and persistence rules (unit tested)
core/governor.py        CPU-load governor for low-priority work
core/blackbox.py        rotating CPU/memory/runtime log and exit recorder
tests/                  `python -m unittest discover -s tests`
tests/test_cooldown_rules.py  unit tests for pure cooldown rule resolution
tests/test_nick_rules.py      unit tests for pure `.name` target/name helpers
cogs/guild_access.py    .requestaccess .access .guild .guilds, request buttons, join / leave / sweep
cogs/showcase.py        .invite .about .sigil
cogs/raidguard.py       raid lockdown, alternate-account guard, quarantine role and raid commands
cogs/promotions.py      staff promotion schedule, wait-time lookup and promotion tracking (.promotions .promoinfo .promoset .promoqueue)
cogs/staffactivity.py   staff message tracker and .staffactivity (data: staff_activity.json)
cogs/cooldowns.py       live, persistent cooldown rules and .cooldown commands
cogs/rename.py          `.name` nickname changes and opt-outs (data: name_optout.json)
cogs/vitals.py          message/lag telemetry for the black-box recorder
cogs/chancheck.py       root diagnostic for channel permissions
cogs/*.py               alarm security suggestions moderation economy entertainment
                        minigames admin_controls utilities songscan tools arcade events identify
```

## How it is wired
- `RaiBot.setup_hook()` loads `cogs.COG_EXTENSIONS` with `bot.load_extension(...)`, registers
  `AlarmSilenceButton` / `AlarmSnoozeButton` (and, in `cogs/guild_access.py`, `AccessButton`) as dynamic items, then
  starts the background tasks (including `guild_sweep_loop`). `core/bot.py` never imports cogs at module level.
- Commands/listeners use `@bot.command` / `@bot.hybrid_command` / `@bot.listen` on the shared `bot`, so each
  cog's `setup()` is a no-op. **Keep `COG_EXTENSIONS` in dependency order**: discord.py re-executes a module on
  `load_extension`, so a cog must not be imported by another cog before it has been loaded.
- Where a module needs something from a "later" module it imports it inside the function
  (e.g. `utils` -> `core.bot.bot`), which avoids circular imports.
- Globals that get reassigned at runtime are accessed through their module so every file sees the change:
  `database.BOT_ACTIVE`, `database.join_tracker`, `database.last_raid_alert`, `config.BOT_VERSION`,
  `http_client._http`, `i18n._tr_session`.
- **Every command passes `global_guard`** (`core/bot.py`). In the home server that is the old logic. In any other
  server it first runs `foreign_gate` (`core/guild_gate.py`): access commands always pass, the seed always passes,
  an unapproved server is refused, owner / home-only commands are closed, then the command's module must be granted by
  the seed and switched on by the server, then the server's own command switches and channel limits apply. A refusal is
  a `GuildDenied` (a `CheckFailure`) carrying a human reason, so slash users see why.
- A command's **module** is the cog file it lives in (`MODULE_BY_EXT` in `core/guild_gate.py`), so a new command is
  covered automatically.
- All per-server state is one JSON record per server in `db["guild_access"]` (blocked servers in `db["guild_blocklist"]`),
  written through `GuildBook`, so it persists with the rest of the database.

## Adding a command
1. Put it in the fitting cog (or a new `cogs/<name>.py` with a no-op `setup()`).
2. New cog: add it to `COG_EXTENSIONS` in `cogs/__init__.py` **and** to `MODULE_BY_EXT` in `core/guild_gate.py`
   (an unmapped cog counts as `core`, which public servers can't switch off).
3. Command that must stay home-only or seed-only outside the home server: add its name to `HOME_ONLY_COMMANDS` /
   `SEED_ONLY_OUTSIDE_HOME` in `core/guild_gate.py`. Command that should work even in unapproved servers: add it to
   `ACCESS_COMMANDS` (use sparingly: it is how servers find the bot).
4. Moderation-style command: use the `check_*_permissions` helpers, they already handle public servers. Do not check role
   names directly.
5. Add it to the help page in `cogs/utilities.py` (`HelpDropdown.callback`). One embed holds at most 25 fields and
   6000 characters in total; the Utilities page is the fullest, so put new member commands under Community & Tools.
6. Root/staff command: add its name to `MOD_COMMANDS` in `core/bot.py` so its slash version goes to the
   home-server bucket instead of the global one (global has about 15 free slots of 100).
7. Bump `BOT_VERSION` and add a `CHANGELOG` entry in `config.py`: plain-English bullets under **New** / **Improved** /
   **Fixed**, real names only in `backticks`, under 1024 characters; move the old entry into the top of
   `CHANGELOG_HISTORY`. Separate entries with one blank line and use none inside an entry (`.changelog` cuts there).

## Testing

```bash
python -m unittest discover -s tests
```

Covers the slash bridge, the rob rules, the `.identify` parser and the public-server logic (request / approve / deny / suspend / revoke, cooldowns,
caps, whitelists, modules, rules and locks, prefix validation, staff tiers, channel limits, sigils). None of it needs
discord.py installed; the access logic lives in `core/guild_access.py` for that reason. A second server is still the best
end-to-end test: add the bot, run `.requestaccess`, approve it from the DM, then try `.guild`.

## Changelog (latest)
**v1.48.1 `reliability-and-shutdown-care`**
- Improved: shutdowns now unwind cleanly on the first `SIGTERM` or `SIGHUP`, allowing the database to flush; a second signal terminates immediately.
- Improved: database backups run on startup, skip when the newest backup is less than five hours old, and repeat every six hours.
- Improved: `HOME_GUILD_ID`, `UPDATE_CHANNEL_ID` and `STAFF_LOG_CHANNEL_ID` can be set through environment variables. Invalid config values fall back to defaults, and unreadable config files are preserved as timestamped backups.
- Improved: level-role sync pauses for 30 minutes when the bot lacks `Manage Roles`, or for one hour after a member-specific Discord rejection.
- Improved: invalid translation responses are no longer cached; translation pauses for 60 seconds and the original text is returned.
- Improved: `.env.example` documents supported environment variables, and cog loading now lives only in `cogs/__init__.py`.
- Fixed: `.name` JSON loading, opt-out persistence, permission checks, owner lookup, error handling and indentation.
- Fixed: `.staffactivity` duplicated argument parsing and now uses the cached staff pool.
- Fixed: vitals lag-task storage and lag calculation, event-loop warning throttling, slow-command timing and global cooldown rule formatting.
- Fixed: a missing `DISCORD_TOKEN` now exits with status 1 instead of appearing to exit successfully.

**v1.48.0 `large-server-care`**
- New: `.name [@user|id] <new name>` renames you or another member through the bot; `.name reset [@user|id]` clears a nickname. `.name optout` stops everyone, owner included, from renaming you through the bot, and `.name optin` undoes it. Names are 1-32 characters and slur-filtered, and the audit log shows who asked.
- New: `.cooldown` sets cooldowns per command, per module or globally (root and above).
- New: seed setting `scam_alert_enabled` turns the dot-to-image alert off.
- New: `.config` groups settings by topic; `.config <group>` shows one group with descriptions.
- New: `.staffactivity` shows `messages/target`, the last message time and a status count per division; add `active`, `meets` or `inactive` to filter.
- Improved: large-server care. Name lookups no longer scan every member, `.staffactivity` reads a cached staff list, a CPU governor eases off under load, and `logs/blackbox.log` records CPU, memory and every exit.

**v1.47.0 `social-targets-and-runtime-efficiency`**
- New: `.config` groups settings by topic; `.config <group>` shows one group with descriptions, ranges and list ids.
- New: `.staffactivity` shows `messages/target`, the last message time and a 🟢 🟡 🔴 count per division; add `active`, `meets` or `inactive` to filter.
- New: `.cooldown` sets cooldowns per command, per module or globally, live and kept across restarts (root and above).
- New: Dot-to-image scam-pattern edits alert only in the configured home-server channel; multiple image attachments are supported.
- New: Trial Mod+ staff can use `.scamoptout` to opt out of or back into personal pings.
- Safety: `scam_alert_pings` defaults off, so alerts start without mentioning anyone; Seed can toggle it in `.config`. Alerts never delete messages or punish members.
- Improved: `.slap`, `.hug` and `.pat` accept optional target members in prefix and slash commands.
- Improved: CPU probe sampling is lighter; staff-member cache entries are kept per guild.
- Improved: on/off settings show ✅ / ❌ and a changed setting shows its default.
- Improved: staff and permission checks do far less work per member and the staff list builds in small slices, which removes the CPU spikes when a member joined (`_is_staff`, `_staff_members_async`, `_in_db_role_list`).

**v1.46.2 `prefix-and-diagnostics`**
- New: Root `.prefix` accepts any non-empty printable global prefix, including prefixes with spaces. Bot mentions remain an alternative way to invoke commands.
- Improved: Event-loop lag warnings include timestamps; slow synchronous message checks and prefix-command durations are logged for diagnosis.
- Improved: Security-cache cleanup runs at most once per minute without disabling scans or changing detection rules.

**v1.46.1 `controls-refresh`**
- New: `.seed` manages Seed users and roles; `.cosmicowner` also supports role allowlists.
- New: `.cmdswitch` persists global, per-user and per-role command switches.
- Improved: `.staffactivity on|off` shows or hides staff roles without changing message counts, ranges or status tiers.
- Improved: Song scan metadata writes run outside the event loop.
- Fixed: Valid activity history survives missing or invalid tracking-start metadata; command switches now match members' roles correctly.

**v1.46.0 `staff-ladder`**
- New: `.promotions`, `.promoinfo`, `.promoset`, `.promoqueue` with the full promotion ladder and boost wait times.
- New: `.staffactivity` / `.sa` with Green / Yellow / Red status over any range, persistent exact message counts,
  settings `staff_activity`, `staff_activity_days`, `staff_active_per_week`, `staff_min_per_week`, `staff_ignored_channels`.
- Fixed: blank `PROMO_HOUR`, `PROMO_ANCHOR_DATE`, `PROMO_TZ` and `PORT` values crashed startup or logged a wrong warning.
- Fixed: a failed review-day reminder was marked as sent; it now retries 3 times and never repeats a part that went out.
- Fixed: `.config` cut its list off after 4000 characters; `.promotest` accepted a bad scope silently.
- How to use it: everyone runs `.promotions` and `.promoinfo`; admins run `.promoset @user 2026-11-20` once per staff
  member, then `.promoqueue` on review day and `.sa 2w mod` for activity; the seed tunes `staff_*` with `.config`.

**v1.45.0 `raidguard`**
- New: raid lockdown activates after the join-surge threshold, raises the verification level if configured, and can
  alert, timeout, kick or quarantine newly joining accounts. Normal lockdowns auto-end after the configured quiet period;
  seed-created hard locks stay active until `.raid hard unlock`.
- New: alternate-account guard scores joins for account age, default avatar, rejoining soon after leave, and handles that
  match an account recently kicked, banned or timed out. It supports alert, timeout, kick and quarantine actions.
- New: `.raidstatus` / `.raidinfo` shows the active state, surge threshold and guard settings; `.raidunlock` / `.raid`
  manually controls lockdown and quarantine roles; `.altwhitelist` maintains a per-server exemption list.
- New: bot-owner `alt_whitelist` remains global, while `.altwhitelist` is server-specific.
- Fixed: a personal-install `.identify` invocation no longer silently searches the home server when Rai cannot see the
  Discord server where the command ran. Rai now explains the roster limitation and asks for `server:` or a server invite.
- Fixed: contained account owners can receive a one-hour-cooldown recovery DM containing password, 2FA and authorized-app guidance.

**v1.43.2 `bench-fixes`**
- New: `.identify` / `/identify` finds members from clues (avatar colour, letters in the name, account age, rank, roles).
  `server: name` picks the server, so it also works from DMs and personal installs.
- Fixed: reminders set in DMs never fired and a failed send deleted the reminder; they now fall back to DMs and retry 3 times.
- Fixed: a corrupt `economy_db.json` restores the newest backup instead of booting empty; backup rotation only touches `economy_*.json`.
- Fixed: `.highlow` wagers are stored and refunded after a restart.
- Fixed: `.pay` / `.rob` no longer destroy money when the receiver is at the cap; `.bal @x`, `.inv @x`, `.profile @x` no longer create accounts.
- Fixed: timeouts and refused connections now trip the API circuit breaker; the flood lock only counts spammers of the same server.
- Fixed: user IDs with non-ascii digits (`²`) crashed `parse_target`, `.unban` and three other lookups.
- New: `open_installs` (`.config`, default on): utility, songscan and fun commands work for anyone from a personal install or DMs, in unapproved servers too.
- Changed: `.scan` no longer has the `.identify` alias (use `.shazam` / `.whatsong`).

**v1.43.1 `shield-up`**
- New: antiraid join count / window / alert cooldown are now `.config`-tunable (`raid_join_threshold`, `raid_window_secs`, `raid_alert_cooldown`).
- New: opt-in `raid_autokick` (home) / `.guild rule shield_raid_autokick on` (public servers) kicks — never bans — only the brand-new
  accounts caught in a confirmed join burst; accounts in the same burst older than `raid_autokick_max_age_hours` are left alone.
- New: antinuke also watches mass invite and webhook creation, not just channel/role/ban/kick bursts.
- New: the join-time compromised-account check adds a default-avatar + auto-generated-username signal alongside account age
  (`compromise_join_age_secs`), and a separate check flags an existing member's global username flipping to scam/giveaway
  wording right after a profile change — a possible account takeover, not just a new suspicious join.

**v1.43.0 `shield-everywhere`**
- Antiraid, antinuke, compromised-account scanner and rule radar run in approved servers (`.guild shield`).
- Rule tiers: core / tier 1 (server unlock) / tier 2 (seed approval, NSFW). `.guild unlock`, `.guild member`.
- Startup "Rai is online" note in approved servers (`online_notice`, `guild_online_notice`).
- DM / slash "no reply" fixed, seed always gets small commands, `.debug`.

**v1.42.0 `open-doors`**
- New: any server can invite Rai and `.requestaccess`; the seed approves with buttons. Approved servers run on their own
  rules (`.guild`), the seed controls everything (`.guilds`).
- New: signature, `.sigil` gives every member and server a unique sigil and title; `.invite` and `.about` work in every server.
- New: `.cfg` lists `guild_whitelist`, `guild_blacklist`, `request_whitelist`, `spam_whitelist`, and the `guild_*` settings.
- Changed: unapproved servers get no features and the bot leaves after `guild_pending_days`; `PUBLIC_GUILDS=0` restores
  home-only. Elsewhere, moderation follows that server's Discord permissions and owner tools are seed-only.

**v1.41.0 `slash-repair`**
- Fixed: slash commands could stay missing because a failed home-server sync stopped the global sync from running.
- Fixed: slash commands used from a personal install or another server were refused as "wrong server".
- Fixed: `.changelog` no longer cuts an entry in half.
- New: personal install, `/commands` work from your own account in DMs and any server (`.install`).
- New: `.slashsync [force]` (Root) shows slash status or pushes the commands to Discord on demand.
- Improved: Discord is re-synced once automatically when the install flags change.

Older versions: run `.changelog` in Discord, or see `CHANGELOG_HISTORY` in `config.py`.

## Behaviour notes
- Startup footprint totals every `.py` file; the estop backup stores a zip of the sources
  (`data/backups/estop_bot_<ts>.zip`).
- Spam/flood tuning constants live in `config.py`; the spam/flood state dicts live in `database.py`.
- The bot works fully in the server set by `ALLOWED_GUILD_ID` in `config.py`. Other servers work only after the seed
  approves them (or when listed in `guild_whitelist`); with `PUBLIC_GUILDS=0` the bot leaves every other server.
- In public servers the bot never answers unknown commands, and answers a refusal only when addressed with an `@mention`
  or a slash command, so it doesn't talk over other bots that share the `.` prefix.
- Never put a real `.env` into a zip or a repo you share: it holds the bot token. If one was shared, reset the token
  in the Developer Portal (Bot > Reset Token).


## Shield in public servers (protection, rule tiers, member overrides)

Approved servers get the bot's protection, not just commands. Each server controls it with `.guild`:

| What | Default | Control |
|---|---|---|
| Antiraid (mass joins) | on | `.guild rule shield_raid off` |
| Antiraid autokick (kick brand-new joiners from a confirmed raid) | off | `.guild rule shield_raid_autokick on` |
| Raid lockdown (verification + fresh-account response) | on | `.guild rule shield_lockdown off` |
| Alternate-account guard (age / avatar / rejoin / twin-name score) | on | `.guild rule shield_alt off` |
| Antinuke (mass delete / ban / kick / invite / webhook) | on | `.guild rule shield_nuke off` |
| Compromised-account scanner (join signals + profile-takeover check) | on | `.guild rule shield_scan off` |
| Natural-rule radar (alerts) | on | `.guild rule shield_rules off` |
| Auto-delete critical hits | off | `.guild rule shield_autodelete on` |

Alerts go to the log channel set with `.guild log #channel`. The bot owner can lock any switch with `.guilds lock <id> <rule>`.
Antiraid autokick only ever removes accounts from the join burst that are younger than the bot owner's
`raid_autokick_max_age_hours` (`.config`, home-wide); an older account caught in the same burst is never touched.
It kicks, it never bans, so a false positive is a re-invite away from fixed.

**Raid lockdown and alt guard**
- Both features use the same join listener, so a member is not actioned by both systems in the same event.
- Lockdown starts when the join surge in `raid_join_threshold` / `raid_window_secs` is exceeded. Normal mode times out,
  kicks or quarantines only accounts below `lockdown_max_age_hours`. Seed hard mode applies to all non-exempt joiners.
- `.raidstatus` reports state and settings. Operators can run `.raid lock`, `.raid unlock`, and
  `.raid quarantine <role|off>`; only a seed can run `.raid hard lock` or `.raid hard unlock`.
- Alt guard scores account age and signals, at a configurable threshold, then applies the configured alert / timeout /
  kick / quarantine action. `.altwhitelist add <user-id>` adds a server exception; bot owners can use the global
  `alt_whitelist` list in `.config`.
- Lockdown quarantine mode requires a valid role below Rai's top role with `Manage Roles`; otherwise it safely falls
  back to a timeout and reports that fallback.

**Rule tiers**
- Core (always enforced, never unlockable): respect/harassment, gore, serious offenses, slurs.
- Tier 1 (server owner may allow): spam, ads, DM pushes. `.guild unlock spam|ads|dm on`.
- Tier 2 (bot owner must approve first): NSFW. `.guilds rule <id> allow_nsfw on`, then the server can toggle it.

**Per-member overrides** (server owner / admin): `.guild member @user tier <trial|junior|senior|operator|none>`, `... exempt on|off`, `... cmd <command> on|off`, `.guild members`. See the current state with `.guild shield`.

The home server is unchanged: its written rules, staff-role names and `.config` switches still apply only there.

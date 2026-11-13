# EventClockRK Wiki

**Version 1.1.0 · English documentation**

EventClockRK is a configurable event scheduler for Paper, Spigot and Purpur 1.16 and newer versions. It supports cooldowns, five-field UNIX CRON schedules, YAML persistence, PlaceholderAPI countdowns, Vault playtime rewards, optional AuraSkills boosters and configurable anti-AFK protection.

## Contents
- [Installation](#installation)
- [Core event scheduling](#core-event-scheduling)
- [Quick start: fortnightly KeyAll](#quick-start-fortnightly-keyall)
- [Playtime rewards](#playtime-rewards)
- [Anti-AFK protection](#anti-afk-protection)
- [Global AuraSkills boosters](#global-auraskills-boosters)
- [Placeholders](#placeholders)
- [Commands](#commands)
- [Configuration files](#configuration-files)
- [Compatibility and integrations](#compatibility-and-integrations)
- [Upgrade](#upgrade)
- [Troubleshooting](#troubleshooting)

## Installation

1. Use Java 17 or newer. Recent Minecraft versions may require Java 21.
2. Put `EventClockRK-1.1.0.jar` in the server's `plugins` folder.
3. Start the server and edit the generated YAML files.
4. Use `/ecrk reload` after safe configuration changes.
5. Keep the complete `plugins/EventClockRK/` folder during upgrades.

EventClockRK does not register `/ec`; use `/ecrk` or `/eventclock`.

## Core event scheduling

Events are defined in `plugins/EventClockRK/events/`. Schedules are defined in `schedulers.yml` with one shared timezone.

Supported features include cooldowns, five-field UNIX CRON, schedules every N weeks with a reference date, random event selection, durations, advance alerts, world filtering, minimum online-player requirements, console actions, per-player actions and persistent YAML state.

## Quick start: fortnightly KeyAll

Create `events/keyall.yml`:

```yaml
keyall:
  enabled: true
  repeat: true
  duration: 0
  cooldown: 0
  worlds: []
  min-players-online: 1
  alerts: [300, 60]
  broadcast-message: '&aThe scheduled event has started!'
  actions:
    - 'say Hello from EventClockRK!'
  end-actions: []
  end-broadcast-message: ''
  cancel-broadcast-message: ''
```

Create the schedule in `schedulers.yml`:

```yaml
timezone: America/Lima
keyall-fortnightly:
  times:
    - '15 1 * * 5'
  interval-weeks: 2
  reference-date: '2026-09-11'
  random: false
  events:
    - keyall
```

## Playtime rewards

Enable `playtime-rewards.yml` to pay players through Vault and a compatible economy provider such as EssentialsX Economy.

- Rewards use UUID-based daily storage.
- Tiers use configurable permissions, priorities, rewards and daily limits.
- The highest-priority matching tier is used.
- Deposits are confirmed before the daily total increases.
- Daily totals reset using the configured timezone, such as `America/Lima`.
- Partial sessions are lost on quit or restart; daily earnings are preserved.
- Reloading does not intentionally erase stored earnings.

Required optional dependency: Vault plus an economy provider. If unavailable, only playtime rewards are disabled; event scheduling remains active.

## Anti-AFK protection

Anti-AFK affects only EventClockRK playtime rewards. It does not mark players AFK globally and does not interfere with other plugins.

```yaml
afk:
  enabled: false
  timeout-seconds: 300
  strict-mode: false
  count-movement: true
  count-camera-rotation: true
  count-interaction: true
  count-combat: true
```

With `enabled: false`, connected time is counted as before. With protection enabled, reward progress pauses after the inactivity timeout and resumes from the previous active progress when valid activity occurs.

- Non-strict mode can count real movement, camera rotation, interaction and combat according to the enabled options.
- Strict mode ignores movement and camera rotation; interaction and combat are the explicit activity sources.
- Tiny position/rotation changes are ignored.
- AFK state is cleared on disconnect and sessions still reset on restart.

## Global AuraSkills boosters

Enable `global-boosters.yml` and install AuraSkills. EventClockRK applies only its own temporary multiplier permission attachments and never removes permissions from LuckPerms or other plugins.

Commands:

```text
/ecrk booster status
/ecrk booster queue
/ecrk booster add x2 <buyer> <seconds> <delivery-id>
/ecrk booster add x3 <buyer> <seconds> <delivery-id>
/ecrk booster pause
/ecrk booster resume
/ecrk booster cancel
/ecrk booster clearqueue
/ecrk booster cancelall confirm
/ecrk booster remove <delivery-id>
/ecrk booster test x2 [seconds]
/ecrk booster test x3 [seconds]
```

Use a unique Tebex transaction ID for delivery, for example:

```text
ecrk booster add x2 {username} 86400 {transaction}
```

Boosters support persistent remaining time, FIFO queueing, pause/resume, cancellation and an optional bossbar. Processed delivery IDs remain stored to prevent duplicate purchases.

Example permanent Rockstar bonus with LuckPerms:

```text
/lp group heroe permission set auraskills.multiplier.50 true server=survival
```

## Placeholders

For an event ID such as `keyall`:

```text
%keyall_time%
%keyall_time_seconds%
%keyall_time_short%
%keyall_time_dh%
%keyall_time_dhm%
%keyall_time_dhms%
%keyall_time_hms%
%keyall_time_ms%
%keyall_next_datetime%
%keyall_progress_percent%
%keyall_progress_bar%
%keyall_status%
```

Playtime placeholders use the `eventclockrk` expansion:

```text
%eventclockrk_time_remaining%
%eventclockrk_reward%
%eventclockrk_earned_today%
%eventclockrk_daily_limit%
%eventclockrk_limit_remaining%
%eventclockrk_tier%
```

PlaceholderAPI is optional.

## Commands

Core event commands are available to OP players and the server console:

```text
/ecrk list
/ecrk info <id>
/ecrk forcetrigger <id>
/ecrk resetcooldown <id>
/ecrk pause <id>
/ecrk resume <id>
/ecrk cancel <id>
/ecrk reload
/ecrk playtime
/ecrk playtimeadmin info <player>
/ecrk playtimeadmin reset <player>
```

Booster administration requires the booster administrative permission. Booster status viewing uses its separate view permission.

## Configuration files

- `config.yml` — global prefix, time formats and display settings.
- `messages.yml` — configurable internal messages and labels.
- `schedulers.yml` — shared timezone and CRON schedules.
- `events/` — event definitions.
- `playtime-rewards.yml` — Vault rewards, tiers and anti-AFK settings.
- `playtime-rewards-data.yml` — daily earnings by UUID.
- `global-boosters.yml` — optional booster display settings.
- `global-boosters-data.yml` — active booster, queue and processed delivery IDs.

## Compatibility and integrations

- Paper, Spigot and Purpur 1.16 and newer versions.
- Built against the Spigot 1.16.5 API.
- Java 17 or newer.
- Vault and an economy provider are optional.
- AuraSkills is optional.
- PlaceholderAPI is optional.
- Folia is not supported.

## Upgrade

Stop the server, replace the old JAR with `EventClockRK-1.1.0.jar`, then start the server again. Keep the complete `plugins/EventClockRK/` folder. Existing events, schedules, cooldown state, reward earnings, booster queues and processed IDs must not be deleted.

## Troubleshooting

- If `/ec` opens EnderChest, use `/ecrk`.
- If rewards are disabled, check Vault and the economy provider.
- If boosters are inactive, check AuraSkills and `global-boosters.yml`.
- If a scheduled event does not run, check timezone, online-player requirements, event state and CRON syntax.
- If placeholders remain unchanged, check PlaceholderAPI and expansion conflicts.
- If a YAML file is invalid, fix the reported file while preserving the existing data folder.

## Release notes: 1.1.0

- Added optional Vault playtime rewards.
- Added UUID-based daily earnings persistence.
- Added configurable anti-AFK protection for rewards.
- Added optional global AuraSkills x2/x3 boosters.
- Added persistent FIFO booster queues and Tebex delivery IDs.
- Added pause, resume, cancel, clearqueue and cancelall booster controls.
- Added playtime PlaceholderAPI placeholders.
- Added contextual booster tab completion.
- Preserved the original CRON, cooldown, event and YAML storage systems.

Automated tests pass in the project build. Live compatibility still depends on the exact server version and installed integrations.
# Home Assistant Blueprints

A collection of Home Assistant automation blueprints for enhanced home control.

## Blueprints

### Niko

#### Digital Black Virtual Entities

These blueprints sync virtual entities in Niko Home Control with actual devices via Home Assistant, enabling full control through the Niko Digital Black wall display while keeping state synchronized across all interfaces.

##### Niko Dimmer Sync

Synchronizes a virtual dimmer in Niko Home Control with an actual dimmer (e.g., Philips Hue dimmer).

This blueprint enables control of a dimmer on the Niko Digital Black screen by maintaining sync between:
- **Virtual dimmer**: Niko Home Control virtual dimmer entity
- **Physical dimmer**: Actual dimmer device (e.g., Philips Hue dimmer)

**Features:**
- Two-way or one-directional synchronization
- Syncs brightness, color temperature, and HS color attributes

##### Niko Cover Sync

Symmetric sync between two Niko Home Control virtual covers (test 1: dual virtual only; no HomeKit input).

Either cover may lead. Open/close/stop are forwarded to the peer. Position (0–100%) is synced only after settle — not on every mid-transition % — so slow motors are not fought by echo updates.

Does **not** require the `is_moving` attribute (often missing on Niko virtual covers). Settle uses position quiet for the configured delay, plus leaving `opening`/`closing` when the integration provides those states. If `is_moving` is present, it is used only after an attribute-presence check.

**Features:**
- Two-way synchronization (either side may lead)
- Forwards open/close/stop without mirroring intermediate positions
- Settle-based final position sync (both sides must stay quiet for the settle delay before a write)
- Position deadband (default 3%) so near-equal values do not call `set_cover_position`
- Echo/loop suppression via automation context checks, deadband, and a post-write sync lock (`settle_delay` + `sync_lock_extra`) that drops peer settle/travel chatter
- Inputs: two cover entities (`cover_a` / `cover_b`), settle delay, position deadband, sync lock extra

### UniFi Access

##### UniFi Access + Sonos Doorbell

Announces a UniFi Access doorbell ring on one or more Sonos players until the door opens or a safety timeout is reached.

Requires Home Assistant 2026.7.0 or newer and the official UniFi Access integration. A shared `input_boolean` acts as a global session lock so overlapping rings from other instances of this blueprint are ignored. Sonos playback and grouping are snapshotted before the announcement and restored when the session ends; optional other media players can be muted for the session.

**Features:**
- Chimes selected Sonos players until the door opens or `max_session` elapses
- Global session lock across blueprint instances
- Snapshot/restore of Sonos playback and grouping
- Optional mute of other media players during the session
- Configurable volume, sound file, repeat interval, and maximum session duration

### Template / WIP

##### Blueprint Template

Scaffold for creating new automation blueprints (`template.yaml`). Not intended for end-user import; example inputs only.

## Installation

The blueprints are hosted on GitHub and can be imported directly into Home Assistant:

1. In Home Assistant: **Settings → Automations & Scenes → Create Automation → Choose Blueprint**
2. Click **"Browse Blueprints"** and search for the blueprints by name, or
3. Use the **"Browse Blueprint Community Blueprints"** option

Alternatively, import directly using the repository URL.

## Configuration Examples

### Niko Dimmer Sync
- **Virtual Dimmer**: Select your Niko virtual dimmer entity
- **Physical Dimmer**: Select your actual dimmer device
- **Sync Direction**: Choose two-way, virtual→physical, or physical→virtual

### Niko Cover Sync
- **Cover A**: First Niko virtual cover entity
- **Cover B**: Second Niko virtual cover entity
- **Settle delay**: Default 1.5 seconds (0.5–5s; wait after `current_position` stops changing, and debounce both covers before a settle write). Increase if mid-travel position reports pause long enough to look settled.
- **Position deadband**: Default 3% (1–10); only sync when `|A−B|` exceeds this.
- **Sync lock extra**: Default 2 seconds; after a settle write, ignore peer updates for `settle_delay + sync_lock_extra`.

### UniFi Access + Sonos Doorbell
- **Doorbell event**: UniFi Access doorbell `event` entity
- **Door position sensor**: Binary sensor for the same door (session ends when it opens)
- **Global doorbell session lock**: One shared `input_boolean` helper across all instances
- **Sonos players**: One or more Sonos `media_player` entities to chime
- **Sonos announcement volume**: Volume during the session (default 0.5)
- **Other media players to mute**: Optional players muted for the session
- **Doorbell sound**: Media content ID to play
- **Chime repeat interval**: Wait between chimes (default 5 seconds)
- **Maximum session duration**: Safety timeout (default 2 minutes)

## Usage

For more information on using Home Assistant blueprints, see the [official documentation](https://www.home-assistant.io/docs/automation/using_blueprints/).

## License

These blueprints are provided as-is for personal use.

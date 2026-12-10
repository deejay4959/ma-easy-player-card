# MA Easy Player

A simple, touch-friendly [Music Assistant](https://www.music-assistant.io/) player card for Home Assistant dashboards. It's built for wall tablets, desktop and mobile dashboards: big album art, large buttons, and navigation that doesn't make you dig.

![Now Playing](screenshot.jpg)

| Discover | Search | Artists |
|---|---|---|
| ![Discover](screenshot-discover.jpg) | ![Search](screenshot-search.jpg) | ![Artists](screenshot-artists.jpg) |

**On a phone:**

<img src="screenshot-phone.jpg" alt="Phone layout" width="300">

**Lyrics View:**
![Lyrics](screenshot-lyrics.png)

**Queue Save View:**
![Queue Save](screenshot-queue-save.png)

---

## ⚠️ Please read first: I'm not a developer

I'm a Home Assistant hobbyist, not a programmer. I built this card with a lot of help from Claude (Anthropic's AI assistant) because I couldn't find a music card that was truly easy to use, especially for stopping music, clearing the queue and grouping speakers.

What that means for you:

- **Provided as-is.** It works well in my house, but I can't promise it will work in yours.
- **Support is limited.** I'll read issues when I can, but I can't fix every bug or build every feature request myself.
- **Enhancements are welcome from the community.** If you can code and want to improve it, please open a pull request, or fork it and make it your own. That's the best way this card will get better.

---

## What's new in 2.8.1

- Sharper art now prefers the song's original album over greatest-hits, live and soundtrack albums.

## What's new in 2.8.0

- **Sharper album art.** Live radio like SiriusXM often sends tiny thumbnail art. When the art is narrower than `min_art_width` (400 px by default) and the song has an artist and title, the card looks it up on Apple's iTunes Search, then MusicBrainz / Cover Art Archive, and shows the sharper copy (up to 1200 px). The swap happens as the song starts, with a quick fade. No account or key needed. It's only used when the artist matches; otherwise the original art stays, so talk shows, sports and ads keep their station art. Set `min_art_width: 0` to turn it off. The browser console lists each song whose art was replaced or couldn't be improved.

## What's new in 2.7.2

- **Fix (phones):** the now-playing bar at the bottom no longer covers the last item on a screen. On the Speakers list the bottom speaker's buttons were hidden behind it and couldn't be scrolled clear (issue #2).

## What's new in 2.7.1

- **Experimental: this device as a speaker** (`this_device`, off unless you add it). See [This device as a speaker (experimental)](#this-device-as-a-speaker-experimental). On phones it needs Chrome: the Home Assistant app stops the music a few seconds after the screen locks, and the card now says so in that case.
- New companion file **`ma-easy-player-sendspin.js`**, loaded only when this is turned on.

## What's new in 2.6.2

- **Up next tray works with Tidal** ([#1](https://github.com/deejay4959/ma-easy-player-card/issues/1)): some Tidal songs made the Queue Actions integration (`mass_queue`) reject the whole queue ("expected bool at 'favorite'"), so the tray stayed empty. When that happens, the card now reads the upcoming songs straight from Music Assistant instead.

## What's new in 2.6.1

- **Up next tray with more setups:** if a speaker is playing from a queue that belongs to another player (for example a group it's part of), the tray now shows that queue instead of "empty", and tapping, removing or clearing songs acts on it.
- **Clearer errors:** if the queue can't be loaded, the tray says why instead of showing "Queue is empty", and the reason is logged in the browser console.

## What's new in 2.6.0

- **Choose which menu buttons show:** turn off any of **Discover**, **Playlists**, **Artists**, **Albums**, **Radio** or **Search** that you don't use (`show_discover`, `show_playlists`, `show_artists`, `show_albums`, `show_radio`, `show_search`, all `true` by default). Now Playing always shows. In the visual editor they're in the new **Menu buttons** section. Thanks to the community member who suggested it!
- **Instant mix works with streaming services** ([#1](https://github.com/deejay4959/ma-easy-player-card/issues/1)): if the playing song isn't in your `mix_provider` library (Plex by default), for example a song from Tidal or Spotify, the mix now comes from the service the song is playing from, like Music Assistant's own "endless" mix. Plex users see no change.

## What's new in 2.5.0

- **Volume for IR soundbars and other devices that can't report their level:** a speaker's volume (`volume_entities`) can now point to a number helper (`input_number`) instead of a media player. The volume slider and its − / + buttons show and set that number, using the helper's min to max as 0–100%. An automation then turns each change into volume up or down presses, for example through an IR blaster.
- **Mute icon from a helper** (`mute_states`): map a speaker to an `input_boolean` and the mute icon follows it. Pair it with a `mute_scripts` script that presses mute and toggles the helper, so the icon is right even when the device itself can't say whether it's muted.
- Both options are in the visual editor under the per-speaker sections.

## What's new in 2.4.0

- **Visual editor:** set the card up with Home Assistant's own form instead of YAML. Pick speakers, scripts and switches from dropdowns, flip features on and off, and use number boxes and sliders for timings. Settings are grouped into sections (Speakers, Layout and buttons, Full screen, Lyrics, Playback features, per-speaker scripts and receivers, Advanced), and fields only appear when they apply. Settings left at their defaults stay out of your YAML. Top buttons (`chips`) and one-tap groups (`presets`) are kept exactly as they are and edited with **Show code editor**. Your existing YAML keeps working.
- **Easier to add:** picking the card from the card picker now starts it on your first available Music Assistant speaker.
- **Better editor preview:** in the card editor, the preview shrinks the whole card to fit instead of squeezing its layout.
- **Background blur** (`background_blur`): how soft the album-art background is, from `0` (sharp) to `150`. The default is `70`, the same look as before.
- **Hide "Playing on …"** (`show_playing_on: false`): removes the small line above the song title for a cleaner look.

![Visual editor](screenshot-editor.jpg)

## What's new in 2.3.0

- **Lyrics** (`lyrics: true`): a **Lyrics** button on Now Playing swaps the album art for scrolling, time-synced lyrics. The current line is highlighted and kept in the middle, upcoming lines are dimmed, and lines already sung are dimmer still. Lyrics stay up in full-screen mode. Tap a line to jump the song to that spot. Songs that only have plain (unsynced) lyrics show them as a list you can scroll. Lyrics come from [LRCLIB](https://lrclib.net), a free public lyrics database (the same one Music Assistant uses), so there's nothing to install or sign up for; the screen showing the card just needs internet access. Each screen remembers whether you left lyrics on, or point every card at one `input_boolean` with `lyrics_entity` so lyrics turn on and off everywhere at once, including TV views. With `display_only: true` plus `lyrics: true`, a TV or wall screen shows the lyrics in place of the album art whenever that switch is on. If the highlight runs a little ahead of or behind the singing on your speaker, nudge it with `lyrics_offset` (seconds).
- **Save the queue as a playlist** (`save_playlist: true`): a green **Save** button in the Up next tray saves the current song plus everything up next as a new playlist in your Music Assistant library (needs `mass_queue`). After an Instant mix, the playlist starts at the song the mix was built from, so it includes the mix songs that already played. Otherwise, if songs already played, the card asks whether to include them.
- **Progress and lyrics stay in step on every screen:** the card now corrects for a screen whose clock is a few seconds off from Home Assistant's, so the progress bar and lyrics highlight match across tablets, phones and TVs.
- **Speakers that wake up when you play:** a speaker listed in `before_play_scripts` now stays on the Speakers screen while it's offline (shown as "Asleep · wakes when you play"). Pick it and press play, and its script runs first, for example to start a TV's kiosk app over ADB before the music begins.
- **Name boxes inside the card:** naming a playlist or a one-tap group now uses a box inside the card instead of the browser's pop-up, which could leave a tablet's on-screen keyboard stuck open.

## What's new in 2.2.0

- **Full-screen mode:** on Now Playing, hide the navigation rail and the top buttons so the album art and song fill the screen. Playback controls and volume stay. Tap the expand button to go full screen (on phones it's a **Full screen** button under the volume slider); tap the collapse icon in the top-right corner, or anywhere that isn't a control, to bring the menus back. It's off by default: turn it on with `fullscreen: true`.
- **Auto full screen:** while music is playing on Now Playing, the card goes full screen after 15 seconds without a touch (`fullscreen_idle`). If you leave full screen by hand, it waits 2 minutes before going back (`fullscreen_return`), and new music starting after a pause or stop goes back to the short wait. Set `fullscreen_idle: 0` for manual only (nice on phones).
- **Display-only mode** (`display_only: true`): a view for a TV or a wall screen with just the album art, song info and progress bar. No menus or buttons.
- **Run a script before playing** (`before_play_scripts`): for a speaker that needs a step first, such as switching a receiver to its network input so it accepts AirPlay. The card runs the script and waits for it before starting music on that speaker (play, queue jumps, Move music here, and genre shuffles).
- **Fix: playlists that "could not be found".** Some library items (seen with some YouTube Music playlists) failed to play from the library. The card now retries straight from the streaming service the item came from (needs `mass_queue`).
- **Album art stays square** at any panel size on desktop and tablet, as big as the panel's height allows, with no stretching or cropping.

## What's new in 2.1.2

- **Sync groups follow changes you make in Music Assistant.** If you swap or add a speaker in a Music Assistant sync group, the card picks it up right away. Before, the card remembered a group's speakers the first time it saw the group, so after a swap it could show the group as "+1" or "2 speakers" and treat the group's own speaker as an extra one you had added.
- The card now reads each group's speakers from the group's settings in Music Assistant, because newer Music Assistant versions can report that list as empty elsewhere. The speakers it hides because they belong to a sync group follow the same list.

## What's new in 2.1.1

- **No more duplicate speakers:** newer Music Assistant versions add a second "dashboard" copy of some players (for example two "Family Room TV" entries, one marked "Can't group"). The card now hides those copies. You can still show one by listing it under `include`.

## What's new in 2.1

- **Discover page:** browse your library by genre (tap a genre for its albums, or its shuffle icon to play a random mix of that genre), plus Music Assistant's own suggestion rows such as recently added and favorites.
- **Mute button:** tap the speaker icon beside the volume slider to mute or unmute. It shows a speaker with a line through it while muted, and works even with speakers that don't report their mute state.
- **Volume through another device:** send a speaker's volume to a receiver when the streamer's own volume is fixed (`volume_entities`).
- **IR soundbars and other volume you can't read back:** point a speaker's volume at a number helper and its mute icon at an on/off helper, then let an automation turn changes into IR button presses (`volume_entities` with an `input_number`, `mute_states`).
- **Keep a speaker out of groups** (`no_group`), and the grey "Can't group" label is hidden for those speakers.
- **Hide Stop all music** on a dashboard (`show_stop_all: false`), handy for a simple dashboard for a family member.
- **Small-tablet options:** `compact` (smaller buttons on one row) and `min_height`.
- **Smarter speaker memory:** each dashboard only reuses the last speaker you picked if that dashboard offers it.
- **Fixes:** the Search filter buttons and the one-tap group buttons no longer float in a tall empty box; ignores a speaker that wrongly says it's still playing after a group breaks up; an empty queue no longer causes an error; sync group members are only hidden when the dashboard actually shows that group.

---

## Features

**Now Playing**

- Large album art with a blurred-art colour background that changes with every song
- Big play/pause, previous/next, shuffle, repeat and a dedicated **stop** button
- Tap the progress bar to jump within a song; tap or use − / + to set volume
- Tap the speaker icon beside the volume slider to **mute / unmute**
- **Up next** slide-out tray: tap a song to jump to it, ✕ to remove it, **Clear** to empty the rest of the queue
- **Lyrics:** optional time-synced lyrics in place of the album art, with the current line highlighted (tap a line to jump there)
- **Save as playlist:** optional button that saves what's playing and up next as a Music Assistant playlist
- **Instant mix:** one tap replaces everything after the current song with up to 50 sonically similar songs **from your own library** (see [Instant mix](#instant-mix))
- **Follows the music:** when a speaker starts playing music from Music Assistant, the card switches to it automatically (unless you picked a speaker yourself in the last 2 minutes)

**Browse and play** (one tap plays on the current speaker)

- **Discover:** genre tiles (tap for albums, or the shuffle icon to play the genre) and Music Assistant's suggestion rows, scrolling sideways
- Playlists, Artists, Albums and Radio from your Music Assistant library
- Sort A–Z, Recently played or Most played
- Search across your library and providers, with filters; songs have **+** to add to the queue

**Speakers and grouping**

- Tap the speaker name at the top to open the Speakers screen, then **Select** a speaker to control it
- **Add / Remove** speakers to build a group; only speakers Music Assistant says can group together are offered, the rest show "Can't group"
- **Move music here** transfers the queue to another speaker
- **Ungroup all** in one tap
- **One-tap groups:** group some speakers, tap "Save as one-tap group", and it becomes a button (long-press to delete). You can also define groups in the card config.
- **Stop all music** button on every screen (can be hidden)
- Optional **toggle buttons** next to Stop all music, for things like turning on an amplifier. They can be set to show only when a particular speaker is selected.
- Speakers you mark with `no_group` can still be selected or receive music, but are never offered for grouping

**Layout**

- Left navigation rail with big buttons; a mini player shows on every other screen
- Automatically compacts at tablet width; `compact` and `min_height` options for small tablets
- **Full-screen mode** on Now Playing (button or automatic after a short idle), and a **display-only** mode for TVs and wall screens
- **Phone layout:** a slim row of icon-only section buttons, the player first, and Stop all music and your toggle buttons below the player
- Optional **Home** button at the top of the rail for wall tablets that hide the sidebar

---

## Requirements

| Requirement | Needed for |
|---|---|
| Home Assistant with the **Music Assistant** integration | Everything (required) |
| **Music Assistant Queue Actions** (`mass_queue`) custom integration | The Up next tray, Instant mix, the Discover page, and accurate "can this speaker group?" checks. Optional: the rest of the card works without it. |
| A music provider in Music Assistant that offers **similar tracks** (Plex by default) | Instant mix only |
| Music Assistant 2.7 or newer, a Music Assistant **access token**, and `mass_queue` | This device as a speaker (experimental) only |

---

## Installation

### Through the Marketplace (recommended)

1. Go to **Settings → Marketplace** and select **Add from link** (top right).
2. Enter `https://github.com/deejay4959/ma-easy-player-card` and select **Add**. If asked for a type, choose **Dashboard**.
3. Open **MA Easy Player**, select **Install**, then refresh your browser.

On Home Assistant older than 2026.11, use **HACS** instead: add the same link as a custom repository (category **Dashboard / Lovelace**) and install it.

**Trying a beta:** new versions are sometimes published as pre-releases first. To get them, go to **Settings → Devices & services → Marketplace**, open the **MA Easy Player** device, enable its **Pre-release** entity and turn the switch on.

### Manual

1. Download `ma-easy-player-card.js` and copy it to `/config/www/`.
2. Go to **Settings → Dashboards → Resources** and add `/local/ma-easy-player-card.js?v=2.8.1` as a **JavaScript module**.
   If you use **This device as a speaker**, also copy `ma-easy-player-sendspin.js` into the same folder (no resource needed for it).
3. Refresh your browser (Ctrl+Shift+R).

---

## Configuration

The easiest way: add the card from the card picker (search for **MA Easy Player**) and use the visual editor. Everything below can also be set in YAML with **Show code editor**.

Minimal:

```yaml
type: custom:ma-easy-player-card
entity: media_player.living_room
```

Full example:

```yaml
type: custom:ma-easy-player-card
entity: media_player.living_room          # speaker selected the first time the card loads
stop_all_script: script.stop_all_music    # optional; without it, "Stop all music" stops every playing speaker
volume_step: 5                            # % per − / + press
pinned:                                   # shown first on the Speakers screen
  - media_player.living_room
  - media_player.kitchen
presets:                                  # one-tap groups
  - name: Downstairs
    leader: media_player.living_room
    members:
      - media_player.kitchen
      - media_player.dining_room
exclude:                                  # hide these from the Speakers screen
  - media_player.some_tv
chips:                                    # optional toggle buttons beside "Stop all music"
  - name: Patio amp
    icon: mdi:speaker-wireless
    entity: switch.patio_amp              # on/off state shown on the button; tapped = toggled
    show_for:                             # optional: only show when one of these speakers is selected
      - media_player.living_room
volume_entities:                          # this speaker's volume slider controls the receiver instead
  media_player.living_room_tv: media_player.receiver
no_group:                                 # can be selected / moved to, never grouped
  - media_player.flaky_speaker
home_path: /my-tablet/home                # optional Home button at the top of the rail
fullscreen: true                          # expand button on Now Playing, plus auto full screen
fullscreen_idle: 15                       # seconds with no touches before auto full screen (0 = manual only)
fullscreen_return: 120                    # wait after you leave full screen by hand
lyrics: true                              # Lyrics button on Now Playing (time-synced, from LRCLIB)
lyrics_entity: input_boolean.music_lyrics # optional: one switch for lyrics on every screen
save_playlist: true                       # Save button in the Up next tray
background_blur: 40                       # softer or sharper album-art background (0-150, default 70)
min_art_width: 400                        # find sharper art when it's narrower than this (0 = off)
show_playing_on: true                     # the "Playing on …" line above the song title
show_radio: false                         # hide menu buttons you don't use (show_discover, show_playlists,
show_albums: false                        #   show_artists, show_albums, show_radio, show_search)
before_play_scripts:                      # run a script (and wait for it) before music starts on a speaker
  media_player.receiver_airplay: script.receiver_to_network
```

TV or wall display (no menus or buttons):

```yaml
type: custom:ma-easy-player-card
entity: media_player.living_room
display_only: true
lyrics: true                              # optional: show lyrics here when the switch is on
lyrics_entity: input_boolean.music_lyrics
include:
  - media_player.living_room
```

| Option | Type | Default | Description |
|---|---|---|---|
| `entity` | string | first Music Assistant player | Speaker to control on first load. After that, each browser remembers the last speaker you picked, as long as this dashboard offers that speaker. |
| `stop_all_script` | string | none | Script to run for **Stop all music**. |
| `show_stop_all` | boolean | `true` | Set to `false` to hide the **Stop all music** button. |
| `volume_step` | number | `5` | Volume change per − / + press. |
| `pinned` | list | `[]` | Speakers listed first on the Speakers screen. |
| `presets` | list | `[]` | One-tap groups (`name`, `leader`, `members`). |
| `exclude` | list | `[]` | Speakers hidden from the Speakers screen. |
| `include` | list | none | If set, **only** these speakers appear on the Speakers screen. |
| `volume_entities` | map | none | Send a speaker's main volume slider to a different device, e.g. `media_player.living_room_tv: media_player.receiver` when the TV streamer's own volume is fixed and the receiver does the volume. The target can also be an `input_number` (its min to max is the slider's 0–100%), for a device you can only step by IR: an automation watches the number and presses volume up or down by the change. |
| `mute_scripts` | map | none | Tapping the speaker icon next to the volume slider mutes/unmutes the speaker (or its `volume_entities` device). To do more, map a speaker to a script, e.g. one that mutes a receiver and another speaker together. |
| `mute_states` | map | none | Show a speaker's mute icon from an `input_boolean`, e.g. for a soundbar muted by IR, where nothing reports whether it's muted. Pair it with a `mute_scripts` script that presses mute and toggles the helper. |
| `no_group` | list | `[]` | Speakers that can be selected or receive music with **Move music here**, but are never offered for grouping (handy for a speaker that drops out of groups). |
| `chips` | list | `[]` | Toggle buttons beside Stop all music. Each has `name`, `icon`, `entity` (whose state lights the button), and optionally `script` (run instead of toggling `entity`), `active_states` (states that count as on, default `[on]`), `show_for` (speakers that must be selected for the button to appear), and `volume_entity` / `volume_label` (adds a second volume slider while the button is on). |
| `home_path` | string | none | Adds a Home button that goes to this dashboard path. |
| `follow_playing` | boolean | `true` | Switch automatically to the speaker that starts playing. |
| `instant_mix` | boolean | `true` | Set to `false` to hide the Instant mix button. |
| `mix_provider` | string | `plex` | Music Assistant provider whose "similar tracks" feature builds the mix. |
| `mix_size` | number | `50` | Maximum number of songs in an instant mix. |
| `genre_min_tracks` | number | `15` | Discover: genres with fewer songs than this are hidden. |
| `genre_limit` | number | `24` | Discover: most genre tiles to show (biggest first). |
| `genre_shuffle_size` | number | `100` | Discover: songs queued when you shuffle a genre. |
| `discover_rows` | number | `12` | Discover: most Music Assistant suggestion rows to show. |
| `discover_exclude` | list | `[]` | Discover: suggestion rows to hide, by name or id. |
| `ma_url` | string | this host, port 8095 | Discover: address of your Music Assistant server, used for artwork. |
| `compact` | boolean | `false` | Smaller buttons on one row, for small tablets. |
| `min_height` | number | `640` | Minimum card height in pixels; lower it for small screens. |
| `fullscreen` | boolean | `false` | Adds an expand button on Now Playing that hides the menus and top buttons (controls and volume stay). |
| `fullscreen_idle` | number | `15` | Seconds with no touches, while music plays on Now Playing, before the card goes full screen by itself. `0` = manual only. |
| `fullscreen_return` | number | `120` | After you leave full screen by hand, seconds to wait before it goes back on its own. |
| `display_only` | boolean | `false` | TV / wall view: only album art, song info and the progress bar. No menus, buttons or touch controls. |
| `before_play_scripts` | map | none | Speaker → script to run (and wait for) before music starts on that speaker, e.g. switching a receiver's input. |
| `lyrics` | boolean | `false` | Adds a **Lyrics** button on Now Playing that shows time-synced lyrics from LRCLIB in place of the album art. Needs internet access on the screen. Also works with `display_only` (shown whenever lyrics are switched on). |
| `lyrics_entity` | string | none | An `input_boolean` that turns lyrics on and off for every card that uses it (tablets, phones and TV views together). The Lyrics button toggles it. Without it, each screen remembers its own choice. |
| `lyrics_offset` | number | `0` | Seconds to shift the lyrics highlight. Positive if the lyrics lag behind the singing, negative if they run ahead. |
| `save_playlist` | boolean | `false` | Adds a **Save** button in the Up next tray that saves the queue as a new Music Assistant playlist. Needs `mass_queue`. |
| `background_blur` | number | `70` | How soft the album-art background behind Now Playing is, in pixels. `0` shows the art sharp (it stays dimmed so text is readable); up to `150`. |
| `min_art_width` | number | `400` | Album art narrower than this (in pixels) is swapped for a sharper copy from iTunes or MusicBrainz / Cover Art Archive when the artist matches. Mainly helps SiriusXM and other live radio. `0` turns it off. |
| `show_playing_on` | boolean | `true` | Set to `false` to hide the "Playing on …" line above the song title (Now Playing, full screen and display-only views). |
| `show_discover`, `show_playlists`, `show_artists`, `show_albums`, `show_radio`, `show_search` | boolean | `true` | Set any to `false` to hide that button from the menu. Now Playing always shows. |
| `config_entry_id` | string | auto-detected | Only needed if you run more than one Music Assistant instance. |
| `this_device` | boolean | `false` | **Experimental.** Adds a **This phone / This browser** row to the Speakers screen, to use the device showing the card as a speaker. See [This device as a speaker (experimental)](#this-device-as-a-speaker-experimental). |
| `ma_token` | string | none | Music Assistant access token for `this_device`. Leave it out and each device asks once and keeps the token to itself (recommended: a token in the card config can be read by anyone who can edit the dashboard). |
| `this_device_url` | string | `ma_url` | Music Assistant address the device connects to. Only needed if it differs from `ma_url`, for example an `https` address. |
| `sendspin_library` | string | auto | Where to load `ma-easy-player-sendspin.js` from. By default: next to the card file, then the matching GitHub release on jsDelivr. |

**Tip:** the card is designed to fill a large area. It works best in a **panel** view or a large grid area on a wall-tablet dashboard.

---

## Instant mix

Instant mix asks Music Assistant for songs that are similar to the one playing, using a provider's **similar tracks** feature. It then replaces everything after the current song with that mix.

- It needs `mass_queue` installed.
- By default it uses **Plex** (Plex's sonic analysis gives great results). If your library is on another provider that supports similar tracks, set `mix_provider` to that provider's name. I've only tested Plex.
- If the playing song isn't in that provider's library (for example a song from Tidal or Spotify), the mix comes from the service the song is playing from instead, the same way Music Assistant's own "endless" mix works. Those songs stream from that service.
- If no service can find similar songs, the card tells you instead of guessing.

---

## This device as a speaker (experimental)

With `this_device: true`, the Speakers screen gets a **This phone** (or **This browser**) row. **Turn on** makes the device showing the card a Music Assistant speaker (Sendspin, the same way Music Assistant's own web player works), and it shows up in Home Assistant so you can play to it and group it like any other speaker.

**Before you try it on a phone:** the Home Assistant app pauses its page when the screen locks, so the music stops a few seconds later. In **Chrome** it keeps playing with the screen off and shows lock-screen controls. Open your dashboard in Chrome and use **Add to home screen** for a one-tap shortcut. For screen-off listening in the Home Assistant app itself, a native app such as MassDroid works better.

Other things to know:

- The first time on each device it asks for a **Music Assistant access token** (Music Assistant → your profile → Long-lived access tokens → Create) and a name. The token stays on that device. Each browser or app on a phone is its own speaker.
- It connects straight to Music Assistant (`ma_url`, usually `http://…:8095`), so it works from Home Assistant's local address at home. Over an `https` address (for example Nabu Casa) the browser blocks it unless `this_device_url` is also `https`.
- Browsers only allow sound after you touch the page, so after a reload, tap the card once.
- Needs `mass_queue`. When turned off, Music Assistant removes the speaker until you turn it on again.

---

## Known limitations

- **Library, search and Discover artwork over HTTPS.** Artwork comes straight from your Music Assistant server (usually `http://…:8095`, or whatever you set in `ma_url`). If you open your dashboard over HTTPS (for example through Nabu Casa), the browser may block those images and you'll see coloured tiles instead. Now Playing artwork always works because it goes through Home Assistant.
- **Mute on speakers that don't report it:** some players (for example Music Assistant sync groups) never tell Home Assistant whether they're muted. The card remembers what it set, but each screen remembers separately, so a speaker muted from one screen won't show as muted on another.
- **One-tap groups saved from the card live in that browser only.** Put groups you want everywhere in `presets`.
- **Sync groups:** speakers that belong to a Music Assistant sync group are hidden individually and shown as the group. The card reads a group's speakers through Music Assistant Queue Actions (`mass_queue`). Without it, the card remembers a group's speakers in each browser, so after you change a group's speakers in Music Assistant, close and reopen the app (or clear that site's data) if the group shows an extra speaker.
- Grouping only works between speakers Music Assistant itself can sync.
- **Lyrics** depend on LRCLIB having the song. Live versions, remasters and less-known tracks sometimes have only plain lyrics, or none. Timing follows the position your speaker reports, so it can drift a little on some speakers and groups (see `lyrics_offset`).
- **Saved playlists** live in Music Assistant only. They aren't copied to Spotify, YouTube Music or other providers, and the card can't delete them (remove extras in the Music Assistant app).

---

## Contributing

Pull requests are very welcome, and so are forks. Please keep the spirit of the card: **simple, big, obvious controls.** If you open an issue, include your Home Assistant and Music Assistant versions, and any errors from your browser console.

## Credits

- Built by a Home Assistant hobbyist with help from Claude (Anthropic)
- Inspired by the Music Assistant community's "Custom Lovelace UI" discussion (#2601) and other community player cards
- Uses the Music Assistant integration and the Music Assistant Queue Actions (`mass_queue`) integration
- **This device as a speaker** bundles [sendspin-js](https://github.com/Sendspin/sendspin-js) 5.0.0 (Apache License 2.0, Open Home Foundation) and the noble cryptography libraries (MIT, Paul Miller) in `ma-easy-player-sendspin.js`

## License

MIT, see [LICENSE](LICENSE).

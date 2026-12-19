# RTM WIN — compatibility list

JSON files, one per emulated machine (and one for the 32-bit app), read directly by the RTM WIN iOS app.

| file | machine |
|---|---|
| `pc.json` | PC (Windows) titles, 32- and 64-bit |
| `rtmhub.json` | PC (Windows) titles as the RTMHub app runs them: `pc.json`'s list plus RTMHub3DEngine's results (each with the device it was seen on in `testOnDevice`) |
| `pc-32bit.json` | PC (Windows) 32-bit titles, as the 32-bit app (RTMHub32) runs them |
| `xbox360.json` | Xbox 360 titles |
| `xbox360-rc.json` | Xbox 360 titles, as RTM EMU's 360 RC runs them (recompiled on the device by the universal recompiler: any disc the player installs) |
| `xbox360-native.json` | Xbox 360 titles, as the RTM-Native app's 360 RC runs them (the same universal recompiler, in its own app) after a full install: the game's pixel and vertex shaders built at install. Each note gives the full install's time as the app estimates it for an iPhone Air. The app's "Full Install" tab |
| `xbox360-native-no-shader.json` | the same, installed without shaders (as tested up to 2026-12-16): the list `xbox360-native.json` was until 2026-12-18. The app's "Quick Install" tab |
| `ps4.json` | PS4 titles, as RTM EMU's PS4 SE runs them |
| `ps4-rtmx4.json` | PS4 titles, as the RTMX4 app runs them (PS4 PG's catalog and PS4 SE); `unchecked` entries are the target list, not yet run |
| `vita-rc.json` | PS Vita titles, as RTM EMU's VITA RC runs them (recompiled on the device: only games its kit has a pack for) |
| `vita.json` | PS Vita titles, as RTM EMU's VITA runs them (the Vita3K-based emulator) |

The app fetches these over HTTPS from `raw.githubusercontent.com` on the
`main` branch, so **an edit merged here reaches every installed app** without a
release. That is the point of keeping them in their own repository.

## Shape

```json
{
  "schemaVersion": 1,
  "platform": "pc",
  "platformName": "PC (Windows)",
  "updated": "2026-09-07",
  "entries": [
    {
      "id": "steins-gate-2010",
      "title": "Steins;Gate",
      "isVN": true,
      "is2D": true,
      "steamAppID": 412830,
      "year": 2010,
      "arch": "x86",
      "status": "playable",
      "notes": "UI glitchy"
    }
  ]
}
```

| field | required | meaning |
|---|---|---|
| `id` | yes | stable, lowercase, hyphenated. **Never reuse or rewrite one** — the app keys on it |
| `title` | yes | the title as a player would recognise it |
| `isDemo` | no | `true` for a demo or trial. The app's Compatibility page leaves demos out and shows the full game instead, so every demo needs its full game as an entry of its own (its own `id` and `steamAppID`, the demo's `status`, notes starting `Tested with the demo`) until the full game is tested itself. The Library still matches a demo the player has added to its demo entry. Left out, a title counts as not a demo |
| `isVN` | no | `true` for a visual novel. Left out, a title counts as not one |
| `isJRPG` | no | `true` for a JRPG: a story-driven role-playing game in the Japanese console style, with turn-based, tactical or action-RPG battles (Final Fantasy, Dragon Quest, Persona, Trails, Ys, Disgaea, FRONT MISSION). Games made outside Japan count when Steam players tag them JRPG and they play that way (Epic Battle Fantasy 4, Banner of the Maid). Not for action games, soulslikes, card or board games, metroidvanias, or visual novels with light RPG parts. A demo takes its full game's value. Left out, a title counts as not one |
| `is2D` | no | `true` when the game is drawn from 2D art (illustrations, sprites, pixel art), even if its engine places that art in 3D; `false` for a 3D world. The app's Compatibility page filters on these flags: JRPGs (`isJRPG`), Visual Novels (`isVN`) and Dual-Sub Visual Novels (`isVN`, `is2D` and `isSimulSub` all `true`). Left out, a title counts as not 2D |
| `isSimulSub` | no | `true` when the game can show text in two languages on screen at the same time (e.g. Japanese and English together), not just switch between them. Left out, a title counts as not having it |
| `steamAppID` | no | the game's Steam app id (the number in its store URL). The app's Steam tab uses it for the "Verified games" filter, so a demo gets the **demo's** id, not the full game's. Leave it out for titles that are not on Steam |
| `year` | no | release year, shown beside the title |
| `arch` | PC only | `x86` (32-bit) or `x64` (64-bit); the app shows it on the game's details |
| `status` | yes | see below |
| `notes` | no | one short phrase, e.g. `UI glitchy` |
| `downloadSource` | no | where the tested copy came from: `Steam` or `GOG` |
| `testOnDevice` | no | the device the status was observed on, e.g. `iPhone Air` |

### `status`

| value | meaning |
|---|---|
| `playable` | reaches gameplay and can be played through |
| `runnable` | reaches gameplay, but with a limit that keeps it from counting as playable: a very long load, a gamepad needed, or only its opening checked |
| `in-menu` | boots and reaches menus, but not gameplay |
| `intro` | shows logos or an intro and goes no further |
| `boots` | starts but produces nothing usable |
| `unplayable` | does not start |
| `unchecked` | listed but not run yet; nothing is known about it |

An unrecognised status is not an error: the app shows it verbatim in a neutral
style rather than dropping the entry, so a new value can be introduced here
before the app knows about it.

## Editing

`schemaVersion` is what protects installed apps from a breaking change. Adding
a field or a `status` value does **not** need a bump — old apps ignore what they
do not understand. Renaming or removing a field, or changing what one means,
**does**: bump it, and expect apps built before the bump to refuse the file
rather than misread it.

Keep `updated` current; the app shows it, and a stale date is how a reader tells
a quiet list from an abandoned one.

`appVersion` (optional, `rtmhub.json`) is the RTMHub version the list's results
were tested with, e.g. `"2.0.4"`. An app older than it shows a note on its
Compatibility page asking the player to update, because some results need fixes
that older apps do not have. Raise it when a result depends on a new release,
and push that change only once the release is in players' hands: an app told to
update to a version that is not out yet has nothing to update to.

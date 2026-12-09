# Etiquette sounds: sources and licences

All audio but the lobby's waltz, the backrooms' music and the calibration's clicks comes from OpenGameArt and is free to redistribute in the pack. CC-BY items need the credit line below somewhere players can see it (server /credits, website or pack description). CC-BY-SA items: the edited file is shared under the same licence.

Shared key and tempo: **F# major pentatonic, 84 bpm, 3/4**, to match the plugin's note-block decor. Shifts are done with ffmpeg rubberband in `tools/build_sounds.sh`.

| Pack file (`assets/etiquette/sounds/…`) | Event key | Source | Author | Licence | Edit |
|---|---|---|---|---|---|
| music/arena_waltz.ogg | `etiquette:music.arena` | [Broken Carousel Waltz](https://opengameart.org/content/broken-carousel-waltz) | aroldv | CC-BY 4.0 | G → F# (−1), 86 → 84 bpm, 213.5 s |
| music/lobby_waltz.ogg | `etiquette:music.lobby` | composed for Etiquette, rendered with the [FluidR3 GM](https://packages.debian.org/fluid-soundfont-gm) soundfont | Etiquette; soundfont by Frank Wen | soundfont MIT | F# major, 75 bpm, 16 bars, 38.4 s loop (768 ticks; `LobbyWaltz` keeps its beat) |
| music/midnight_waltz_1.ogg to _4 | `etiquette:music.midnight_1` to `_4` | composed for Etiquette (`tools/etiquette-midnight-waltz.py`), rendered with the FluidR3 GM soundfont | Etiquette; soundfont by Frank Wen | soundfont MIT | D# minor, 126 bpm, 32 bars (45.71 s) each and 2 s to ring out over the next |
| music/clouddrop_01.ogg to _24, clouddrop/b000.ogg to b371.ogg | `etiquette:music.clouddrop_1` to `_24`, `etiquette:clouddrop.lead.000` to `.371` | Clouddrop (Bandcamp) (1.7, the third record), from the 128 kbps Bandcamp stream, separated into stems with Demucs (htdemucs) | Jamie Paige | CC BY-NC-SA 4.0: our cut and its stems are shared under the same licence | the 4:08 cut, song bars 9-62 and 92-130, 90 bpm, D major; the bed (drums, bass, 12% of the rest) in 4-bar files (10.67 s, plus 80 ms of the next to ring over it); the melody and voices one file per beat (0.67 s + 40 ms). Vorbis q4 |
| piano/0.ogg to 10 | `etiquette:piano.0` to `.10` | the same tool and soundfont | as above | soundfont MIT | the keys of the lobby's piano, F#4 to F#6, pentatonic |
| music/backrooms.ogg | `etiquette:music.backrooms` | composed and synthesised for Etiquette (`tools/etiquette-backrooms.py`) | Etiquette | own work | 32 s loop (640 ticks), out of key on purpose |
| music/backrooms_pipes.ogg | `etiquette:music.backrooms_pipes` | composed and synthesised for Etiquette (`tools/etiquette-backrooms.py`) | Etiquette | own work | 32 s loop (640 ticks), out of key on purpose |
| music/backrooms_pools.ogg | `etiquette:music.backrooms_pools` | composed and synthesised for Etiquette (`tools/etiquette-backrooms.py`) | Etiquette | own work | 32 s loop (640 ticks), out of key on purpose |
| music/beat_check.ogg | `etiquette:music.beat_check` | synthesised for Etiquette (`tools/etiquette-beat-check.py`) | Etiquette | own work | 20 clicks, 600 ms apart, for /etiquette calibrate |
| music/arena_alt_boneyard.ogg | `etiquette:music.arena_alt` | [Skeleton Waltz Theme](https://opengameart.org/content/skeleton-waltz-theme) | Wolfgang_ | CC-BY 4.0 | none (A minor, 80 bpm: not in the shared key) |
| sfx/law_reveal.ogg | `etiquette:law.reveal` | [Orchestral Stinger – Dramatic Entrance](https://opengameart.org/content/orchestral-stinger-dramatic-entrance) | tcarisland | CC-BY 4.0 | −3 → ends on F# major, cut to 6.5 s |
| sfx/law_warning.ogg | `etiquette:law.warning` | [Realization](https://opengameart.org/content/realization) | jdagenet | CC-BY-SA 3.0 | +3 → D# minor |
| sfx/witch_notice.ogg | `etiquette:witch.notice` | [The Chaos Has Risen](https://opengameart.org/content/the-chaos-has-risen) | jdagenet | CC-BY 3.0 | −1 → D# minor, cut to 7 s |
| sfx/eliminated.ogg | `etiquette:player.eliminated` | [Music Box Game Over III](https://opengameart.org/content/music-box-game-over-iii) | KLY (Kim Lightyear) | CC-BY 3.0 | +2 → D# minor |
| sfx/butterfly.ogg | `etiquette:butterfly.flutter` | [Shimmer glitter magic](https://opengameart.org/content/shimmer-glitter-magic) | The Berklee College of Music | CC-BY 3.0 | none (B, in key) |
| sfx/round_win.ogg | `etiquette:round.win` | [85 Short music jingles](https://opengameart.org/content/85-short-music-jingles) (PIZZA10) | Kenney | CC0 | −1 → F# |
| sfx/lobby_ready.ogg | `etiquette:lobby.ready` | [Bell dings/chimes](https://opengameart.org/content/bell-dingschimes) (ding 2) | PWL | CC0 | +2 → F# |
| sfx/shove1-2.ogg | `etiquette:player.shove` | [Swishes Sound Pack](https://opengameart.org/content/swishes-sound-pack) (9, 3) | artisticdude | CC0 | slowed an octave for a heavier whoosh |
| sfx/snip1.ogg | `etiquette:tile.snip` | [Scissors](https://opengameart.org/content/scissors) | themightyglider | CC0 | trimmed |
| sfx/snip2-3.ogg | `etiquette:tile.snip` | [Various scissors](https://opengameart.org/content/various-scissors) | sinny | CC0 | trimmed |
| sfx/tile_fall1-2.ogg | `etiquette:tile.fall` | [Various Paper Sound Effects](https://opengameart.org/content/various-paper-sound-effects) | Luckius | CC0 | trimmed |
| amb/paper_rustle.ogg | `etiquette:ambient.paper` | [Various Paper Sound Effects](https://opengameart.org/content/various-paper-sound-effects) + [10 Book Page Flips](https://opengameart.org/content/10-book-page-flips) | Luckius, StarNinjas | CC0 | mixed into a quiet 12 s loop |
| sfx/law_build.ogg | `etiquette:law.build` | derived from the Law reveal stinger above | tcarisland | CC-BY 4.0 | reversed reverb swell, exactly 4 beats (2.857 s): play it 4 beats before `law.reveal` |
| amb/drone.ogg | `etiquette:ambient.drone` | derived from Broken Carousel Waltz + sine F#2/C#3 | aroldv | CC-BY 4.0 | smeared 12x, low-passed, 48-beat loop (34.29 s), stereo bed |
| amb/decor_hum.ogg | `etiquette:decor.hum` | [Reversing Time / Stuck in Time](https://opengameart.org/content/reversing-time-stuck-in-time) | isaiah658 | CC0 | −6 → F#, quiet seamless 21 s loop |

## Credit line (CC-BY items)
Music: "Broken Carousel Waltz" by aroldv (CC-BY 4.0); "Skeleton Waltz Theme" by Wolfgang_ (CC-BY 4.0). SFX: "Orchestral Stinger – Dramatic Entrance" by tcarisland (CC-BY 4.0); "Realization" and "The Chaos Has Risen" by jdagenet (CC-BY-SA 3.0 / CC-BY 3.0); "Music Box Game Over III" by Kim Lightyear (CC-BY 3.0); "shimmer_1" by The Berklee College of Music (CC-BY 3.0). All via OpenGameArt.org. CC0 sounds by Aureolus_Omicron, Kenney, PWL, artisticdude, themightyglider, sinny, Luckius, StarNinjas, isaiah658.

## Depth pass (after Luna's "too flat" note)
`tools/depth.py` runs after `build_sounds.sh`: stereo hall reverb on the non-positional stings (law reveal/warning, witch notice, eliminated, round win, lobby ready; Minecraft keeps stereo files as stereo at the listener), a small room on the mono positional foley, light space on the two waltzes, plus `law_build` and `drone`. `tools/spatial_preview.py` renders a headphone preview that places and moves the sounds around the listener (the note-block decor in it is a synthesised stand-in).

Play stings with no position (or at the player); play shove/snip/fall/butterfly/paper/decor_hum at their world location so the client spatialises them.

## Rebuild
Source bundle: `run/sources/etiquette_audio_sources.zip` in the repo on Luna's Mac (gitignored). Unzip, extract the inner zips to `oga/x/<name>/` and the 7z, then `bash tools/build_sounds.sh <oga dir> <out dir>` and `python3 -I tools/depth.py <out dir>/pack/assets/etiquette/sounds <out dir>/previews`. Needs ffmpeg with rubberband and libvorbis.

Not used (downloaded, rejected): Dissonant Waltz (too clashing for the "melodic, not cacophony" brief), Music Box Monster, ambient eerie loops (independent.nu), Thud Underfoot, Kenney other jingles, 80 CC0 RPG SFX.

## Synthesised in code (original, no licence needed)
`tools/layers.py`: inst/{musicbox,celesta,harp,pizz,bell_low,glass}, layer/{pulse,ostinato,shimmer,clock}, event/{near_miss,void_fall,heartbeat,join}. All in F# major pentatonic on the 84 bpm clock.

`tools/etiquette-music-key.py`: inst/music_key, the Music Box Key keepsake's own notes.

## Mixed from CC0 sources
sfx/law_card_flip.ogg (`etiquette:law.card_flip`, replaces vanilla `item.totem.use`): [10 Book Page Flips](https://opengameart.org/content/10-book-page-flips) (StarNinjas) + [Bell dings/chimes](https://opengameart.org/content/bell-dingschimes) (PWL) + [Pleasing Bell](https://opengameart.org/content/pleasing-bell-sound-effect) (Spring Spring), all CC0.

Arena music re-timed on Dec 4: tempo factor 0.98243 (was 0.9753), start trimmed 45 ms, so it runs at 84.0 bpm with beat 1 at 0 s; 214.25 s = 300 beats.

## Crisp set (1.7)
`sounds/crisp/**`: synthesised for Etiquette (`tools/etiquette-crisp-sounds.py`), own work, no samples.

# Etiquette sounds: sources and licences

All audio but the lobby's waltz, the backrooms' music and the calibration's clicks comes from OpenGameArt and is free to redistribute in the pack. CC-BY items need the credit line below somewhere players can see it (server /credits, website or pack description). CC-BY-SA items: the edited file is shared under the same licence.

Shared key and tempo: **F# major pentatonic, 84 bpm, 3/4**, to match the plugin's note-block decor. Shifts are done with ffmpeg rubberband in `tools/build_sounds.sh`.

| Pack file (`assets/etiquette/sounds/…`) | Event key | Source | Author | Licence | Edit |
|---|---|---|---|---|---|
| music/arena_waltz.ogg | `etiquette:music.arena` | [Broken Carousel Waltz](https://opengameart.org/content/broken-carousel-waltz) | aroldv | CC-BY 4.0 | G → F# (−1), 86 → 84 bpm, 213.5 s |
| music/lobby_waltz.ogg | `etiquette:music.lobby` | composed for Etiquette, rendered with the [FluidR3 GM](https://packages.debian.org/fluid-soundfont-gm) soundfont | Etiquette; soundfont by Frank Wen | soundfont MIT | F# major, 75 bpm, 16 bars, 38.4 s loop (768 ticks; `LobbyWaltz` keeps its beat) |
| music/midnight_waltz_1.ogg to _4 | `etiquette:music.midnight_1` to `_4` | composed for Etiquette (`tools/etiquette-midnight-waltz.py`), rendered with the FluidR3 GM soundfont | Etiquette; soundfont by Frank Wen | soundfont MIT | D# minor, 126 bpm, 32 bars (45.71 s) each and 2 s to ring out over the next |
| music/clouddrop_01.ogg to _24, clouddrop/b000.ogg to b371.ogg | `etiquette:music.clouddrop_1` to `_24`, `etiquette:clouddrop.lead.000` to `.371` | Clouddrop (Bandcamp) (1.7, the third record), from the 128 kbps Bandcamp stream, separated into stems with Demucs (htdemucs) | Jamie Paige | CC BY-NC-SA 4.0: our cut and its stems are shared under the same licence | the 4:08 cut, song bars 9-62 and 92-130, D major; the bed (drums, bass, 12% of the rest) in 4-bar files; the melody and voices one file per beat. 1.7.3 re-cut (run/clouddrop-check): 90.14 bpm, parts of exactly 213 ticks + a 10 ms crossfade, the last part bar 130 + song bars 18-20 (flowing back into bar 9), voices from their send tick + 30 ms crossfade. Vorbis q7 |
| music/lobby_clouddrop.ogg, music/switch/*_clouddrop_*.ogg | `etiquette:music.lobby_clouddrop`, the record-switch pieces | "Cadmium Colors [Instrumental]" (Bandcamp single) (1.7.3: the lobby's loop for guests on the Clouddrop record) | Jamie Paige | all rights reserved on Bandcamp; used with Luna's agreement | the final chorus's 8-bar band loop (album bars 135-143), joined in the singer's breath on beat 2 with a correlation-compensated crossfade, stretched from 148 to 150 bpm so 16 bars are exactly 38.4 s (768 ticks); wraps sample-continuously. run/clouddrop-lobby/build_v7.py; switch pieces from tools/etiquette-lobby-switch.py. Vorbis |
| piano/48.ogg to 84 | `etiquette:piano.48` to `.84` (MIDI note: C3 to C6) | [Accurate-Salamander Grand Piano](https://www.ir.isas.jaxa.jp/~cyamauch/AccurateSalamander/) V6.2beta2 (Yamaha C5), velocity layer 9, from the [Salamander Grand Piano](https://freepats.zenvoid.org/Piano/acoustic-grand-piano.html) | Alexander Holm; remaster by Chisato Yamauchi | CC-BY 3.0 | the keys of the lobby's piano, every note C3 to C6, equal temperament at A440: trimmed to 3 s, pitch-corrected, made mono, Vorbis q4 (run/piano-v5, gen_keys.py). Credit line: Piano samples: "Salamander Grand Piano" by Alexander Holm, remastered as "Accurate-Salamander Grand Piano" by Chisato Yamauchi, CC-BY 3.0. Trimmed, pitch-corrected and re-encoded for this pack. |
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
Music: "Broken Carousel Waltz" by aroldv (CC-BY 4.0); "Skeleton Waltz Theme" by Wolfgang_ (CC-BY 4.0). SFX: "Orchestral Stinger – Dramatic Entrance" by tcarisland (CC-BY 4.0); "Realization" and "The Chaos Has Risen" by jdagenet (CC-BY-SA 3.0 / CC-BY 3.0); "Music Box Game Over III" by Kim Lightyear (CC-BY 3.0); "shimmer_1" by The Berklee College of Music (CC-BY 3.0). All via OpenGameArt.org. CC0 sounds by Aureolus_Omicron, Kenney, PWL, artisticdude, themightyglider, sinny, Luckius, StarNinjas, isaiah658. Piano samples: "Salamander Grand Piano" by Alexander Holm, remastered as "Accurate-Salamander Grand Piano" by Chisato Yamauchi, CC-BY 3.0. Trimmed, pitch-corrected and re-encoded for this pack.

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

## The SS seal breaking (1.7.3, SSS fake-out)
`sounds/curtain_call/crack_1` to `crack_3` and `shatter` (`etiquette:curtain.call.crack_1` to `_3`, `etiquette:curtain.call.shatter`): three cracks on the held breath's heartbeats and the shatter as the third S slams on. Made by `tools/etiquette-curtain-cracks.sh` from Freesound's HQ previews (downloaded into git-ignored `run/sfx-crack`): trimmed, mono, loudness-normalised, Vorbis q5. All CC0, no credit needed.

| Pack file | Freesound id | Title | Author | Licence | Edit |
|---|---|---|---|---|---|
| crack_1.ogg | [608677](https://freesound.org/s/608677/) | Small Crack | eben-frostey | CC0 | first 0.55 s |
| crack_2.ogg | [422623](https://freesound.org/s/422623/) | Crack and Crunch | Aurelon | CC0 | 0.22 to 0.67 s |
| crack_3.ogg | [418194](https://freesound.org/s/418194/) | Hard Glass Impact | deleted_user_3656686 | CC0 | first 0.55 s |
| shatter.ogg | [524999](https://freesound.org/s/524999/) + [221528](https://freesound.org/s/221528/) | ceramic cup shatters on tile floor; Glass Break | geraldfiebig; unfa | CC0 | layered, 1.6 s |

## Curtain Call S ranks (1.7.3)
`sounds/curtain_call/fanfare_*` (`etiquette:curtain.call.fanfare_*`): renders with the [FluidR3 GM](https://packages.debian.org/fluid-soundfont-gm) soundfont (MIT, Frank Wen). `roll_*`, `tapestop` and `sss_still` came with them in the S-tier set.

`sounds/curtain_call/cheer_s`, `cheer_s_plus`, `cheer_ss`, `cheer_ss_plus`, `cheer_sss` (`etiquette:curtain.call.cheer_*`, replacing the 1.7.3 TTS cheers): real crowds mixed from these Freesound recordings. CC-BY 4.0 items need the credit line.

| Freesound id | Title | Author | Licence | Length | What it is |
|---|---|---|---|---|---|
| [734973](https://freesound.org/people/Jorge_M_Rodrigues/sounds/734973/) | Audience applauding at the end of concert, saying "Bravo" | Jorge_M_Rodrigues | CC-BY 4.0 | 50.9 s | concert audience applauds, shouts of bravo (per title) |
| [179874](https://freesound.org/people/temawas/sounds/179874/) | Ending BRAVO applause.wav | temawas | CC-BY 4.0 | 29.5 s | big final applause, BRAVO shouts (per title) |
| [268103](https://freesound.org/people/ohmygod327/sounds/268103/) | Applause bravo _ Chinese | ohmygod327 | CC0 | 16.9 s | small hall, mostly women scream and applaud; tagged bravo |
| [334941](https://freesound.org/people/Kubuzz/sounds/334941/) | Applause | Kubuzz | CC0 | 7.4 s | concert hall applause; tagged bravo |
| [388423](https://freesound.org/people/molkko/sounds/388423/) | Applause ~15 seconds | molkko | CC-BY 4.0 | 15.5 s | ~200 people clap, some bravo shouts |
| [328362](https://freesound.org/people/lupalenzuela/sounds/328362/) | chicas_aplauden | lupalenzuela | CC-BY 4.0 | 61.7 s | applause / ovation; tagged bravo |
| [504647](https://freesound.org/people/tosha73/sounds/504647/) | Ovation.wav | tosha73 | CC0 | 80.5 s | concert ovation; tagged bravo |
| [786495](https://freesound.org/people/mindpressltd/sounds/786495/) | Complete Hall Applause Audio | mindpressltd | CC0 | 284.8 s | theatre applause with cheers, bravos and whistles (stitched, 4:45) |
| [438393](https://freesound.org/people/craigsmith/sounds/438393/) | G28-33-Audience Cheers and Applauds.wav | craigsmith | CC0 | 65.4 s | mixed theatre crowd shouting bravo, ole |
| [752053](https://freesound.org/people/qubodup/sounds/752053/) | Standing Ovation | qubodup | CC0 | 156.6 s | Schaubühne Berlin standing ovation, phone recording |
| [233583](https://freesound.org/people/RoivasUGO/sounds/233583/) | Cheering and Whistle | RoivasUGO | CC-BY 4.0 | 41.2 s | pub crowd yelling and cheering, one whistle |
| [340173](https://freesound.org/people/Cell31_Sound_Productions/sounds/340173/) | Crowd_Clapping_Whistles_Int_x2.wav | Cell31_Sound_Productions | CC-BY 4.0 | 23.9 s | theatre audience clapping with whistles |
| [861527](https://freesound.org/people/kevp888/sounds/861527/) | 250603_201156-11_FR_Long_cheering | kevp888 | CC-BY 4.0 | 77.7 s | ~1000 people cheering in a concert hall, 75 s |
| [135191](https://freesound.org/people/makosan/sounds/135191/) | Theatre Applause.wav | makosan | CC0 | 16.4 s | theatre applause after dance show, cheering, whistling |
| [807725](https://freesound.org/people/christos71/sounds/807725/) | Applause (Theatre Audience - Indoors) | christos71 | CC0 | 99.0 s | small full-house theatre applause, whistling at 0:21 |
| [752052](https://freesound.org/people/qubodup/sounds/752052/) | Noisy Roaring Applause | qubodup | CC0 | 156.6 s | same ovation, crowd-facing channel, loud/roaring (some clipping) |
| [397434](https://freesound.org/people/FoolBoyMedia/sounds/397434/) | Crowd Cheer | FoolBoyMedia | CC0 | 20.4 s | crowd cheers a sports win, clapping |
| [829453](https://freesound.org/people/itmightgetloud/sounds/829453/) | CRWDReac-SOCCER_Millerntor Stadium Crowd Reaction Excited 01_PHILIPP FEIT_FCSP 29.546_Sound Of Sankt Pauli | itmightgetloud | CC0 | 63.1 s | football stadium, 29,546 fans roar and shout |
| [130568](https://freesound.org/people/benfree/sounds/130568/) | RoaringCrowd.wav | benfree | CC0 | 19.3 s | rock concert audience roaring, thunderous |
| [629884](https://freesound.org/people/kyles/sounds/629884/) | crowd large cheer arena stadium hockey game Montreal Canadiens Habs chant applause whistle.flac | kyles | CC0 | 24.0 s | hockey arena large cheer, chant, applause, whistle |
| [455660](https://freesound.org/people/kyles/sounds/455660/) | applause cheer large ext crowd encore for big concert +Habs chant and surge when band comes back on Parc Jean Drapeau Montreal, Canada.flac | kyles | CC0 | 57.9 s | big outdoor concert encore cheer, Habs chant, surge |
| [702933](https://freesound.org/people/Robo9418/sounds/702933/) | Vintage Bar Band Crowd Chanting More | Robo9418 | CC0 | 48.7 s | small bar crowd chanting for more, clapping (tape hiss) |
| [44748](https://freesound.org/people/thanvannispen/sounds/44748/) | crowd_applause_we_want_more.wav | thanvannispen | CC-BY 4.0 | 86.0 s | ~1500 people applaud, chant WE WANT MORE |
| [191527](https://freesound.org/people/tim.kahn/sounds/191527/) | encore cheering.wav | tim.kahn | CC-BY 4.0 | 72.0 s | couple hundred people cheer and yell for an encore |
| [324369](https://freesound.org/people/Zihris/sounds/324369/) | Applause_encore.aif | Zihris | CC0 | 78.3 s | Toto concert encore applause |
| [574850](https://freesound.org/people/TRP/sounds/574850/) | Small Club crowd cheers for encore, Jan 04.flac | TRP | CC0 | 75.7 s | small club crowd cheers for an encore |
| [263679](https://freesound.org/people/avakas/sounds/263679/) | Football stadium fans sing after a near miss | avakas | CC-BY 4.0 | 48.8 s | stadium fans chant/sing, say bravo, hip-hip hurray |
| [654084](https://freesound.org/people/Dan_AudioFile/sounds/654084/) | Football-match_Chanting-crowd_Ambience .stereo.wav | Dan_AudioFile | CC-BY 4.0 | 14.8 s | football crowd chanting, then stadium ambience |
| [130994](https://freesound.org/people/spazo25/sounds/130994/) | OHIO Chant.mp3 | spazo25 | CC0 | 42.6 s | stadium O-H-I-O chant |

Credit line (CC-BY 4.0 crowds): "Audience applauding at the end of concert, saying "Bravo"" by Jorge_M_Rodrigues (https://freesound.org/people/Jorge_M_Rodrigues/sounds/734973/); "Ending BRAVO applause.wav" by temawas (https://freesound.org/people/temawas/sounds/179874/); "Applause ~15 seconds" by molkko (https://freesound.org/people/molkko/sounds/388423/); "chicas_aplauden" by lupalenzuela (https://freesound.org/people/lupalenzuela/sounds/328362/); "Cheering and Whistle" by RoivasUGO (https://freesound.org/people/RoivasUGO/sounds/233583/); "Crowd_Clapping_Whistles_Int_x2.wav" by Cell31_Sound_Productions (https://freesound.org/people/Cell31_Sound_Productions/sounds/340173/); "250603_201156-11_FR_Long_cheering" by kevp888 (https://freesound.org/people/kevp888/sounds/861527/); "crowd_applause_we_want_more.wav" by thanvannispen (https://freesound.org/people/thanvannispen/sounds/44748/); "encore cheering.wav" by tim.kahn (https://freesound.org/people/tim.kahn/sounds/191527/); "Football stadium fans sing after a near miss" by avakas (https://freesound.org/people/avakas/sounds/263679/); "Football-match_Chanting-crowd_Ambience .stereo.wav" by Dan_AudioFile (https://freesound.org/people/Dan_AudioFile/sounds/654084/), licensed under CC BY 4.0.

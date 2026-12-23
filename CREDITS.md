# Credits

## Third-party models
| Asset | Author | Link | Use |
|---|---|---|---|
| Free Pack – Gun (FN Five-seven, HK MP5, M16A1, AK-47, Barrett M82A1) | PolyOne Studio | https://polyonestudio.gumroad.com/l/qbafpm | The five weapons (`Assets/PolyOne`, unmodified; fixes go in our own copies such as `HK_MP5_Body_Fixed.fbx`) |

## Typeface
| Asset | Author | License | Use |
|---|---|---|---|
| Rye | Sorkin Type Co | SIL Open Font License 1.1 (`Assets/Fonts/OFL.txt`) | UI titles and signs |

## Sounds
All from [Freesound](https://freesound.org). Processed (trimmed, converted to mono, faded and normalized)
for the game; the originals are in `AudioSource/raw/`.

| Title | Author | Link | License | Use |
|---|---|---|---|---|
| Single Pistol Gunshot 3.wav | morganpurkis | https://freesound.org/s/385811/ | CC0 | FiveSeven shot |
| MP5 submachine gun down the street.aif | Franki-01234 | https://freesound.org/s/201671/ | CC0 | MP5 shot |
| AK47 Fire into Street.aif | Franki-01234 | https://freesound.org/s/201670/ | CC0 | AK47 shot |
| M16 Single Shot 5.flac | qubodup | https://freesound.org/s/162403/ | CC0 | M16A1 shot |
| Sniper Rifle | SuperPhat | https://freesound.org/s/514228/ | CC0 | Barrett shot |
| Assault Rifle Reload | Kodack | https://freesound.org/s/256912/ | CC0 | Rifle reload |
| pistol reload sound.mp3 | GFL7 | https://freesound.org/s/276959/ | CC0 | Pistol reload |
| Retro Small Bomb Explosion | modusmogulus | https://freesound.org/s/792520/ | CC0 | Explosive rounds (HQ preview) |
| Metal Ping 4.wav | JarredGibb | https://freesound.org/s/217462/ | CC0 | Target hit (HQ preview) |

## Ambience
All from [Freesound](https://freesound.org), under CC0. We use the HQ preview (OGG) rather than the
original, which requires signing in; for background ambience the quality is more than enough. Processed
(excerpt, crossfaded loop, mono and normalized); the originals are in `AudioSource/raw/`.

| Title | Author | Link | License | Use |
|---|---|---|---|---|
| G28-21-Crowd Walla at Outdoor Event.wav | craigsmith | https://freesound.org/s/438381/ | CC0 | Background crowd murmur |
| Mechanical Fun Fair Ride.wav | sertuser | https://freesound.org/s/661925/ | CC0 | Carousel and Ferris wheel |
| S41-28 Carnival Ambiance; mainly voices; barkers calling to crowd.wav | craigsmith | https://freesound.org/s/675012/ | CC0 | Barkers (left stall) |
| S12-01 Crowd reactions; oohs; ahh; cheering; laughing; moderate emotion; exterior.wav | craigsmith | https://freesound.org/s/675056/ | CC0 | Crowd reactions (stalls) |

## Music
All from [OpenGameArt](https://opengameart.org). Processed (2 ms fades at the loop seam and
loudness normalization) for the game; the originals are in `AudioSource/raw/`.

| Title | Author | Link | License | Use |
|---|---|---|---|---|
| Carnival Rides | Écrivain | https://opengameart.org/content/carnival-rides | CC0 | Menus |
| Children's March Theme | CleytonKauffman | https://opengameart.org/content/childrens-march-theme | CC0 | Level 1 (Forest) |
| Underwater Theme II | CleytonKauffman | https://opengameart.org/content/underwater-theme-ii | CC0 | Level 2 (Seabed) |
| Determined to Fly | OwlishMedia | https://opengameart.org/content/determined-to-fly | CC0 | Level 3 (Sky) |
| Marionettes | Bobjt | https://opengameart.org/content/marionettes | CC0 (also CC-BY 3.0; we use the CC0 one) | Level 4 (The Circus), before the reveal |
| ring master black (battle, slow version) | Bobjt | https://opengameart.org/content/ring-master | CC0 | Boss fight |

## Boss fight effects (our own)
Synthesized in code for the game, with no third-party samples: horn-blast inhale, horn blast, stun,
minion warning, hit taken, pie splat, heart recovered, phase change, victory fanfare and defeat trombone
(`Assets/Audio/Boss`). The generator is `AudioSource/Synth/boss_sfx.py` (numpy + scipy).
The level transition effects (curtain, knocks behind the curtain, sign and countdown, `Assets/Audio/Transition`)
are generated the same way with `AudioSource/Synth/transition_sfx.py`.
The armoury effects (cash register, light bulb and mouse hover, `Assets/Audio/Armory`) use `AudioSource/Synth/armory_sfx.py`.

## Our own UI art
Hearts, vignette, pie splatter and bar fill (`Assets/UI/Boss`) are generated with
`ArtSource/UI/hud_sprites.py` (Pillow). The shop icons (`Assets/UI/Icons`) are rendered from
`ArtSource/Icons.blend`, and the boss projectiles (pie, ball and club) are in `ArtSource/Booth.blend`.

<p align="center"><img src="docs/logo.png" alt="avatar aura" width="640"></p>

Desktop tool for Xbox 360 avatars for use with [AvatarEditorRecomp](https://github.com/panedivitasei/AvatarEditorRecomp)

This is a fork of [panedivitasei/avatar-aura](https://github.com/panedivitasei/avatar-aura) with import fixes:
- Items whose file table reserves more blocks than the package holds now import (was `claims absurd size`).
- The executable check looks for a real PE header, so compressed model data no longer trips it by chance.
- A game's award icon is only asked for once, and an icon already in the closet is kept.
- The award icon window lists the games of loaded awards, so an icon can be set before the first import.

**Export**
- Load your saved avatar and preview it with materials and animations.
- Plays every AE face and body animation. 
- Mouth, eyes and brow expressions, rendered from your avatar.
- Pose your avatar within the app.
- Export your avatar to a common format. 
- Support for props.

**Import**
- Reads STFS containers and `.bin` files with a live preview. 
- Adds the items and the Avatar Award relevant game icon to your closet.

## Requirements

- Windows 10 or later
- [AvatarEditorRecomp](https://github.com/panedivitasei/AvatarEditorRecomp)

## Building

1. Install Rust.
2. `cargo build --release`

## Credits

[Project Aura](https://project-archives.etc.cmu.edu/2010/spring/aura/)

[360css](https://github.com/Tarmo1/360css)


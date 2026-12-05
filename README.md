# Etiquette resource pack

The resource packs of the Potato Minigames server (its main pack and the Etiquette minigame's pack). They're hosted
here so every player's game can download them over HTTPS. The server sends each player the link to the pack it needs.

This repository holds only the built packs: no code. Each pack is `packs/<sha1>.zip`, named by its SHA-1, so a link
always points to exactly one version. Only the packs in use are kept (the CDN copy at cdn.jsdelivr.net
refuses a repository over 50 MB). The packs are built and published from the plugin's repository with its
`tools/publish-packs.sh`, so please don't edit them here by hand.

## Credits and licences

The Etiquette pack's music and sounds come from OpenGameArt.org. Their authors and licences are listed in
[CREDITS.md](CREDITS.md). The CC-BY items are credited there, and the edited CC-BY-SA files in the pack are shared
under the same licence (CC-BY-SA 3.0).

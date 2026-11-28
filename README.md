# VideoGameMuseum

**The Pixel Vault** is a small static website: a video game museum with one exhibit hall for each of my three favorite video games. It is hosted on an Amazon EC2 instance with the nginx web server.

## Pages

| File | Purpose |
|------|---------|
| `index.html` | Museum lobby and entry point. Links to all three game pages. |
| `game1.html` | Hall 01: Grand Theft Auto V. Links back to `index.html`. |
| `game2.html` | Hall 02: Minecraft. Links back to `index.html`. |
| `game3.html` | Hall 03: Valorant. Links back to `index.html`. |

## Other files

| File | Purpose |
|------|---------|
| `styles.css` | Shared stylesheet for every page. |
| `logo.svg` | Site logo and browser tab icon. |
| `hero.svg` | Lobby illustration of the museum gallery. |
| `gta-city.svg`, `gta-trio.svg` | Illustrations for the Grand Theft Auto V hall. |
| `mc-world.svg`, `mc-craft.svg` | Illustrations for the Minecraft hall. |
| `val-arena.svg`, `val-roles.svg` | Illustrations for the Valorant hall. |

## Notes

- Plain HTML and CSS only. No JavaScript.
- Everything is self-contained: no CDNs, remote fonts or remote images.
- All links and file references use relative paths.
- All files live in one folder with no subdirectories.
- All illustrations are original artwork made for this site.
- Fan-made project. Not affiliated with Rockstar Games, Mojang Studios or Riot Games.

## Viewing the site

Double-click `index.html` to open it in any web browser, or visit `http://PUBLIC_IP_ADDRESS/VideoGameMuseum` while the EC2 instance is running.

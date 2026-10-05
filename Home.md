<p align="center"><img alt="ZenKit" src="https://raw.githubusercontent.com/Nynxz/ZenKit/main/docs/assets/brand/logo.svg" width="160"></p>

# ZenKit

ZenKit is a UX layer for ComfyUI. It adds dockable panels, a taskbar, full-screen apps and
themes, and gives plugins one shared toolkit (`window.ZenKit`) so they look and work alike.

> These docs describe the upcoming release. Anything marked **unreleased** is not on `main` or
> npm yet.

## Start here

| I want to…                                  | Read                                                |
| ------------------------------------------- | --------------------------------------------------- |
| Install ZenKit and its plugins              | [Installing](Installing)                         |
| Add a panel or app to ComfyUI               | [Your first plugin](Your-First-Plugin)           |
| Put Vue widgets inside my nodes             | [Nodekit pack pattern](Nodekit-Pack-Pattern)     |
| Use the themed components                   | [UI components](UI-Components)                   |
| Make my plugin work when ZenKit isn't there | [Working without ZenKit](Working-Without-ZenKit) |
| Know which package to import                | [Packages](Packages)                             |

## Guides

- [Panels and workspaces](Panels-and-Workspaces): floating, docked and tiled windows, taskbar widgets
- [Apps and routing](Apps-and-Routing): full-screen apps with their own routes
- [Themes](Themes): tokens, theme packs and writing your own
- [Backgrounds](Backgrounds): canvas backgrounds, finishes and effects
- [Channels and media](Channels-and-Media): the media bus, media refs, drag and drop, the viewer
- [Jobs](Jobs): progress for long-running work, from Python or TypeScript
- [Capabilities](Capabilities): actions other plugins and agents can call
- [Storage and bus](Storage-and-Bus): persistence, events and branding

## Reference

- [API reference](API-Reference): every `window.ZenKit` member and `@nynxz/zenkit-client` export
- [UI components](UI-Components): props, events and slots for `@nynxz/zenkit-ui`
- [Plugins](Plugins): what ships in this repo
- [Contributing](Contributing): repo layout, dev loop and releases

> These pages are generated from [`docs/wiki`](https://github.com/Nynxz/ZenKit/tree/main/docs/wiki)
> in the main repo. Edit them there; changes made directly in the wiki get overwritten.

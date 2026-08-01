# Flowerpot VP2 Lamp Icon for Home Assistant

A custom icon shaped after the Verner Panton "Flowerpot" VP2 pendant lamp
by &Tradition: a short suspension cord, a small rounded neck joint, a
bell-shaped main shade with soft rounded shoulders, and a small curved
bottom rim. Geometry is derived directly from &Tradition's own official
icon artwork, scaled and enlarged for legibility at typical Home Assistant
icon sizes.

## Install via HACS

1. HACS -> Frontend -> menu (top right) -> Custom repositories
2. Add this repo URL, category: "Plugin"
3. Install "Flowerpot VP2 Lamp Icon"
4. Add the resource if HACS doesn't do it automatically:
   Settings -> Dashboards -> Resources -> Add Resource
     URL: /hacsfiles/flowerpot-icons/flowerpot-icons.js
     Type: JavaScript Module
5. Reload the frontend (hard refresh, Ctrl/Cmd+Shift+R)

## Use it

    icon: flowerpot:lamp

Works anywhere `mdi:` works -- entity rows, badges, dashboard cards, custom
cards. Color follows currentColor automatically, same as any mdi icon, so
it adapts to light/dark theme and icon_color settings with no extra
configuration.

## Raw image files (flowerpot-lamp-black.svg / -white.svg)

Standalone SVGs, not part of the icon-font system above. Use these
directly (e.g. Picture Entity / Picture Elements cards, or dropped in
`/config/www/`) in contexts where you need an explicit fixed color rather
than automatic theme-based coloring -- for example a raw `<img>`
reference, which does not respect currentColor the way `icon:` syntax
does.

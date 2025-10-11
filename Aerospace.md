# Aerospace (WM)

Aerospace is a i3-like tiling window manager. It has integrations with sketchybar, and has custom keybinds.

Of course, you might ask: "Why don't you use [yabai](https://github.com/koekeishiya/yabai)?" And that's a great question.

Simple answer is: I don't want to disable SIP. Optionally disabling Gatekeeper and Quarantine is enough, and I don't want your Mac to become an infestation of malware.

Simple simple answer is: I don't know how to disable SIP in a shell script. There probably is no way anyway.

Of course, then you might ask: "Why don't you not disable SIP?" And that's a... not so great question.

You really want those slow animations when switching spaces? Really???

You can switch to yabai if you want, as it has much better "ricing" support. I don't really like the trade-offs though.

## Configuration Tips

Don't use this without thinking and auditing it!

Basically, I took the default config in Aerospace docs and tweaked it a bit.

Again, I'm not giving you the link. Searching on the web is important!

Notes:

- Instead of `tiles`, you can set `default-root-container-layout` to `accordion`.
- Tweak the app rules however you want with `aerospace list-apps`.
- The only keybinds that are not in skhd are here.

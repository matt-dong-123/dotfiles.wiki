# Themes

Alright, this is the big boy. Here's what to do if you want to create a custom theme.

1. Create omacase/themes/theme-name.
2. Find a corresponding .tmTheme and put it in .config/bat/themes.
3. Run `bat cache --build`.
4. In theme-name, create `bat` which contains `--theme="<name-of-tmTheme>"`
5. In theme-name, copy `borders` from the default themes. The 0xff values are RGB colors, change those.
6. Find a corresponding btop theme from <https://github.com/aristocratos/btop/tree/main/themes>. Put it in theme-name and rename it to `btop.theme`.
7. Go to <https://github.com/kovidgoyal/kitty-themes/tree/main/themes> and pick a corresponding kitty theme. Put it in theme-name and rename it to `kitty-theme.conf`.
8. In .config/nvim/lua/plugins/themes.lua, add the lazy.nvim plugin spec for your desired theme.
9. In theme-name, create `neovim.lua` which contains `vim.cmd.colorscheme '<documented-in-colorscheme's-repo>'`
10. In theme-name, copy `opencode.json` from the default themes.
11. Run `opencode`, then input `/themes` and enter. Pick your theme and replace the key of `"theme"` with your theme (in the json file).
12. This is the most tedious step. In theme-name, copy `sketchybar.lua` from the default themes. Change all the 0xff values (yes I know).
13. Go to <https://wezterm.org/colorschemes> and find your theme. In theme-name, copy `wezterm.lua` from the default themes. Change `config.color_scheme` to the EXACT name of your theme.
14. Go to <https://github.com/yazi-rs/flavors> and find your theme. In theme-name, copy `yazi.toml` from the default themes. Change flavor.dark to your theme, which will be documented in the flavor's docs.
15. Get a wallpaper which fits your theme. Set it in theme-name as `backgrounds/default.png` (notice the format used). Obviously, you can add more wallpapers. Tip: If you can't find a wallpaper, use <https://wallrice.xyz/>

Whew! That was a lot. Hopefully you understand. If you didn't, 🤷

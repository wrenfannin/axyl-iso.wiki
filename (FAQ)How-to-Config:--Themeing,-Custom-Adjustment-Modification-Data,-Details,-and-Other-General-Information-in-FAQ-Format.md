# "How should one interpret this specific wiki page?"
**Rather literally. I'm running i3 because I like C bunches, but my answers ~~should~~ still apply to other axyl environments**

**For example, the i3 config file `~/.config/i3/alacritty.fonts.yml` and the xmonad config file `~/.xmonad/alacritty/fonts.yml` serve the exact same purpose to each file's respective environment. Therefore equivalence can be safely assumed for the following config directories:**
  
-- `~/.config/i3/` = `~/.config/bspwm/` = `~/.dwm/` = `~/.xmonad/` = `~/.config/qtile/` = `~/.config/leftwm/`

**Users may want to make symlinks connected to a single directory to make a single change consistent across all environements**

<!--TODO: Add section for how to make such symlink directory thing b/c I forgot-->

***
***



# "How do I switch to (insertSomeOtherWM)?"
**This is very easy. You need only enter `pacman -S axyl-bspwm` in a terminal then log out and select the new WM you just installed.**

***
***
# "How do I change the theme of my window manager?"
**This is not so easy, but there is better documentation available as well:**

1.) i3wm  - `lxappearance` is a helpful command here. (See `~/.config/i3/config` file for starters; [i3wm docs](https://i3wm.org/docs/) for enders and everything else)

2.) bspwm - Still try `lxappearance`.

3.) dwm   - try gtk themes? I'm guessing.

4.) xmonad- See [Official docs](https://xmonad.org/documentation.html). "That was easy. xmonad rocks!" See also [Github](https://github.com/xmonad/xmonad)

***
***
# "How do I change the font?"
**Answering alphabetically for convenience:**
  
1.) Alacritty - See your `~/.config/i3/alacritty/fonts.yml` file, lines 1-25 for size and type

2.) Dmenu     - See your `/usr/local/bin/` directory. 

              - `colors` specifies (shocker) colors on lines 5-34 for dmenu.

              - `def-dmenu` specifies font type and size on line 5(Dmenu [S]+D).

              - `def-nmdmenu` specifies font type and size on line 5(Network Dmenu [S]+N).

              - `def-ssdmenu` specifies font type and size on line 5(Screenshot Dmenu [S]+S).

              - `edit-configs` specifies font type and size on line 8(Edit Configs [Alt]+E).

              - `j4-dmenu` specifies font type and size on line 5(j4-Dmenu [Alt]+F1 or [S]).

              - `lock` specifies font type on line 50(Lock [Ctrl]+[Alt]+L).

              - `neofetch` specifies...a whole bunch of things i guess(???).

              - `powermenu` specifies font type and size on line 5(Power Menu [S]+X).

              - `quick-links` specifies font type and size on line 9(Quick Links [Alt]+L).


3.) Dunst     - See your `~/.config/i3/dunstrc` file, line 2 (and lines 103-106 for the curious) for size and type.

4.) i3wm      - See your `~/.config/i3/config` file, line 10 for size and type

5.) Polybar   - See your `~/.config/i3/polybar/config` file, lines 47-50 for size and type

6.) Thunar    - Try running `lxappearance` from dmenu to apply font settings to Thunar.

6.) Xfce4-term- See your `~/.Xresources` file, I think. Idk, I don't really use it sorry. Will update if it bothers.

**Arch wikis should suffice for everything else:fonts(https://wiki.archlinux.org/title/Fonts) 
configuration(https://wiki.archlinux.org/title/Font_configuration)**

***
***
# "How do I change the colors?"
**This will prolly be messy for awhile, but here's to trying alphabetically again:**

1.) Alacritty - See your `~/.config/i3/alacritty/colors.yml` file for a default Nord color layout.

2.) Cava      - See your `~/.config/cava/colorschemes/` directory for a handful of NvChad/vim color layouts.

3.) Conkeww   - See your `~/.config/i3/bin/autostart.sh` file, line 16 for a sed command that applies another default Nord color layout.

4.) Dmenu     - This was mentioned in the previous question, See your `/usr/local/bin/colors` file.

5.) Dunst     - See your `~/.config/i3/dunstrc` file, lines 169-183 specify different fg, bg, and frame colors.

6.) Geany     - Open Geany, then select the "View" dropdown to find the 2nd option -- "Change Color Scheme..." will show a handful of color layouts

--If this isn't dark enough for you, here's a css hack I found on askUbuntu's stack exchange:

**Copy the css file `/usr/share/geany/geany.css` to your config directory with the command - `cp /usr/share/geany/geany.css ~/.config/geany/geany.css`**

**Then add the following code block to the top of the `~/.config/geany/geany.css` file:**
```
/* Add these rules to the top of geany.css file to make dark */

* {
    background-color: rgb(25, 25, 25);
    border-color: rgb(25, 25, 25);
    color: rgb(150, 150, 150);
}

button,
button *,
*:hover,
*:hover>* {
    background-color: rgb(150, 150, 150);
    color: rgb(25, 25, 25);
}
```
--For some reason Geany will look in the config folder for this file and use it preferentially which is cuil.

--See stackexchange reference: https://askubuntu.com/questions/983110

7.) i3wm      - See your `~/.config/i3/config` file, lines 38-46 specify different border, bg, and text colors.

8.) Neovim    - See your `~/.config/i3/bin/autostart.sh` file, line 45 for a sed command that reapplies a default Nord theme to your chadrc file, full path - `~/.config/nvim/lua/custom/chadrc.lua`.

9.) Polybar   - See your `~/.config/i3/polybar/colors` file for a default color layout.

10.) Ranger    - See your `~/.config/ranger/rc.conf` file, line 26 for a colorscheme select option I guess.

11.)Thunar    - Try running `lxappearance` from dmenu to apply a theme to Thunar.

12.) Vim       - See your `~/.vim_runtime/` directory probably, Idk, really.

13.) Xfce4-term- See your `~/.Xresources` file, I think. Idk, I don't really use it sorry. Will update if it bothers.

***
***
# "How can I change the `conkeww` keybind info?"
**This is very easy. See your `~/.config/conkeww/` directory for all the config files. See the `README.md`. The file `conkeww-panes.yuck` will easily let the user add more entries after the the general structure/pattern is understood.**
***
***
# "How can I change the statusbar in neovim?"
**1.) Make a file `~/.config/nvim/lua/custom/abc.lua` and paste only the following into the file:**
```
-- custom/abc.lua must return a table

local st_modules = require "nvchad_ui.statusline.modules"

return {
   mode = function()
--      return st_modules.mode() .. " col: %c,"
--      return st_modules.mode() .. "%F%m%r%h%w [FORMAT=%{&ff}] [TYPE=%Y] [POS=%l,%v][%p%%] %{strftime(\"%d/%m/%y - %H:%M\")}"
--      return st_modules.mode() .. "%F%m%r%h%w (%{&ff}){%Y}[%l,%v][%p%%] %{strftime(\"%d/%m/%y - %H:%M\")}"
--      return st_modules.mode() .. "%<%F%h%m%r%h%w%y %{&ff} %{strftime(\"%d/%m/%Y-%H:%M\")}%= col:%c%V ascii:%b pos:%o lin:%l,%L %P"
--      return st_modules.mode() .. "%<%F%h%m%r%h%w%y %{&ff} %{strftime(\"%c\",getftime(expand(\"%:p\")))}%= lin:%l,%L col:%c%V pos:%o ascii:%b %P"
--      return st_modules.mode() .. "[%n] %<%F   [%M%R%H%W%Y][%{&ff}]  %= line:%l/%L col:%c   %p%%   @%{strftime(\"%H:%M:%S\")}"
      return st_modules.mode() .. "[%n] %<%F   [%M%R%H%W%Y][%{&ff}]  %= line:%l/%L pos:%o col:%c   %p%%   ascii:%b %P"
   end,
}
```
**2.) Next, open/create your `~/.config/nvim/lua/custom/chadrc.lua` file, and we're going to ensure our new statusbar overrides the default display by verifying that our `M.plugins` block looks as follows(All backets paired closed):**
```
M.plugins = {
   override = {
      ["NvChad/ui"] = {
   statusline = {
       separator_style = "default",
       overriden_modules = function()
           return require "custom.abc"
       end,
   },
      },
   },
}
```
***
***
# "How can I edit the custom `dmenu` scripts? Can I make my own?"
**All custom dmenu scripts are found in `/usr/local/bin/` directory -- `colors` has each wm theme layout.**

**You can make your own custom dmenu scripts by copying, editing and renaming the `/usr/local/bin/powermenu` script**

--Users will need to add custom scripts to their `~/.config/sxhkd/sxhkdrc` file for keybind config/use.

**ATTENTION :**
before installing the theme you must install these programs:
    [Polybar Github Page](https://github.com/polybar/polybar) : Ofcourse, the bar itself
    [Rofi github page](https://github.com/davatorium/rofi) : For App launcher, network, power and style menus
    [Pywal Github Page](https://github.com/dylanaraps/pywal) : For pywal support
    [networkmanager-dmenu github page](https://github.com/firecat53/networkmanager-dmenu) : For network modules


after that, you have to put the "polybar" folder in your .config/polybar folder.
then you have to launch.sh with ./.config/polybar/polybar/launch.sh

LAUNCH POLYBAR WITH THE THEME AT STARTUP
for that you will have to add this line to your .config/awesome/rc.lua :
awful.spawn.with_shell("./.config//polybar/polybar/launch.sh")

Translated with www.DeepL.com/Translator (free version)

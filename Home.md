## Presentation
Little big mouse is a tool to allow correct mouse crossing from screen to screen when using multiple monitors whith various Dpi scaling.

## Download
https://github.com/mgth/LittleBigMouse/releases

## Size tab 
to control Monitor physical size when not accurately found, border size may be adjusted here too.

## Location Tab 
To adjust screens placement.

Here, you might want to click on the ruler icon to show rulers for fine adjustment.
Select a screen for reference and drag blue rulers accurately. 
You may use mouse wheel to zoom screens in order to compensate distance.


## VCP tab 
Allow to adjust RGB and Lightness/contrast for each screen.

## Options
**Auto Update** : Automatically check for a new version online at startup.
 
**Load at startup** : Automatically load after user login.

**Allow overlaps** : Screens might overlap (essentially to allow border overlap), /!\ behaviour not defined when work areas overlap too.

**Allow discontinuity** : Allows gaps between screens

**Adjust Speed** : Change mouse speed to get a consistent actual mouse speed with different dpi.

**Adjust Pointer** : Adjust pointer size when monitor changes

**Horizontal loop** : allow mouse pointer to enter by right border when exiting by left and conversely as in pac-man's world.

**Vertical loop** : same with up and down borders (can be very tricky)

_those two might be used only if Windows Dpi scaling turned off : every screen is 100%_

_Please note that for now those options will setback pointer ans speed to default system one._

**Allow Corner crossing** : When corners does not exactly match you can cross anyway. This works by calculating mouse direction and find next crossed border in this direction.

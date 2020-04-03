## v0.1.3.3

* Fixed a bug that had LaMesa-coroners spawn under a bridge on Los Santos Freeway
* Fixed a bug that caused radialmenu to be stuck open when opening chat
* Changes to tow and coroner-scripts to hopefully improve their behavior
* Sorted __resource.lua-config options
* Added three tow truck-stations

## v0.1.3.2

* Rewrote coroner and tow stuck check. They will hopefully do their duty way more reliable.

## v0.1.3.1

* Fixed a bug related to multicharacter-scripts in ESX / vRP that caused a crash of radialmenu.


## v0.1.3 The Console Peasant Update

* Added controller support for radialmenu and warmenu
* Integrated Warmenu and Radialmenu into PD5M
* Finished ESX- and vRP-permissions. Every menu should be permission-guarded now
* Fixed a bug in radialmenu that could mess up the controls of other 
menus
* Completely rewrote armories and garages
* Added large config sections so you can customize most aspects of 
armories and garages
* Changed the crosshair-function not to use the SniperScope but a sprite
* Changed the help-function to also display controller-buttons
* Fixed a bug that made it impossible to pull over cars with trailers


## v0.1.2 Yet another Config Update

* Config files were expanded yet again. Features great customability for stations and is now a lot cleaner than before.
* vRP-integration thanks to ChieF TroN. To activate it uncomment the files in __resource.lua.
* Bugfix: Improved performance by not performing a large amount of distance-checks in while-loops with Wait(0).
* Bugfix: Coroners and Towtrucks should now more reliably drive away from stations. Please report issues about it stating  the exact location that caused the bug.

## v0.1.1.1

* ESX-integration thanks to MobTV.
* Bugfix: Stealing cars is possible again.
* Bugfix: Pullover is more reliable on intersections with traffic lights.

## v0.1.1 The Config Update

* Config files were greatly expanded and now feature many variables to tweak the ped-generation of the resource.
* Probabilities for peds possessing weapons, using drugs, drinking, and fleeing / fighting have been increased.
* Fixed a bug where imprisoned peds were still stuck to a player for everyone else.

## v0.102

* Fix: Pack-function should work on most police vehicles now.
* Fix: Error messages for the garages are now written in english.
* Fix: Fixed variable names so the resisting-function is functioning properly for peds in vehicles.
* Fix: Fixed an error that allowed players in cars to be interacted with.
* Fix: Disabled controller input for radialmenu.
* Fix: Grab-function now properly works on peds that have been arrested by other players.

## v0.101

* Fixed radialmenu not working as intended. This was related to me not uploading every changed file. Whoopsie.

## v0.1 Initial Release

* Basic functions
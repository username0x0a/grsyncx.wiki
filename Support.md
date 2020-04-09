# A short intro to _grsyncx_

_grsyncx_ is developed to be an easy-to-use synchronize and backup tool. The main purpose is to ease the use of `rsync` (stable and very well tested UNIX tool) and synchronize files on your Mac to backup location. And of course restore files from such locations as well. It's not required to know `rsync` but it will ease the use and understanding of _grsyncx_. But it is though, possible to use _grsyncx_ by just filling in a source and destination paths using the default parameters.

If your plan is to use _grsyncx_ as your main tool for backup of files, please investigate and understand the limits of it. _grsyncx_ is very easy to use, yet having quite a lot of options to toggle, but it's not primarily meant to be a Time Machine alternative due to the extended features set Time Machine has. If making a one-time, 1:1 clone of your data is the right way you can handle some data, you can use _grsyncx_ with no hesitation.

Caution: before a real execution of a task please perform a Simulation run. This can be accessed by pressing a Chess figure button in the app window's title bar. Please pay attention to the info in the display when the simulate run is completed. A drop down display presents the result.

## Before you start

_grsyncx_ is a sandboxed (if installed from the Mac App Store) macOS app and the first to do is ask for permission to read certain locations. This can be set up in _System Preferences_ → _Security & Privacy_ → _Privacy_ tab → _Full Disk Access_ by adding the app to the list.

## Executing synchronization tasks

As easy as the application UI is, the only required steps to perform is picking a Source and Destination locations to be used for synchronization process.

Any additional settings you may want to use can be picked using the respective checkboxes. If you're unsure about a meaning of any particular option, feel free to hover the mouse cursor over it to invoke a tooltip with a brief description.

All tasks can be aborted at any time by selecting the Stop button.

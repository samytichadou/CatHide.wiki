**CatHide-Addon-for-Blender**

This Addon aims to simplify UI hiding in the 3D viewport Toolshelf.

In Blender, when you install several addons, the Toolshelf (t-menu) of the 3D view is quickly flowded with different categories and panels, and becomes unreadable and unintuitive.
This addon gives a simple solution to choose what panels/categories to display.

For now in Blender, this is quite uneasy to do, what this addon do is to register unregister the selected panels.
It's really a dirty practice, but for now, it seems to be the only one working.

His main features for now are : 

- **Category Toolshelf Hiding (thumbnails) by simply checking unchecking their specific checkboxes**
- **Category Toolshelf reordering(thumbnails) by moving the panels in the ui list, and applying, you can give a specific order to the thumbnails. A known issue is the uilist won't always reflect this order. I'm not sure about a fix for this problem, it depends on the registration order which can change in blender**
- **Specific Panel Toolshelf Hiding, to get rid off one particular Panel in the Toolshelf, by checking unchecking checkboxes**
- **Panel Details shown, when a panel is selected, it displayed the context of this panel, and its origin (module)**
- **Reset operators to re-display all Categories and Panels**
- **Pinned in hidden or unhidden state for Category and N-Panels, it prevents them to be reset by operators like applying a preset or reseting. It also gives priority to category : if a panel is in a pinned category, it will heritate its state from it**
- **N-Panels feature : hide or unhide 3D view N-Panels
- **Preset feature, store custom created feature in the .blend file, to quickly apply a specific configuration**
- **Quick view of preset content, allow the user to quickly see what categories and panel are going to be hide, showed and in what order (categories only) by applying this preset**
- **Copy presets to other scenes : it allows to quickly copy selected or all preset from one scene to another**
- **Startup Presets : it allows to add a preset as startup for a blend file, meaning every time the blend file is opened, the preset is applied**

See [Roadmap](https://github.com/samytichadou/CatHide-Addon-for-Blender/wiki/Roadmap) for upcoming features

User Manual for v1.4 of the addon : 
[Manual](https://www.dropbox.com/s/r514coro8507819/CatHide%20User%20manual%20v1.4.pdf?dl=0)

Video Demonstrations : 

[Basic use of Category Hiding](https://www.youtube.com/watch?time_continue=1&v=bhAWhrdG0Rw)

[Preset Feature v1.1](https://www.youtube.com/watch?v=fJ-j-2kGqxA)

[v1.3 new version features](https://www.youtube.com/watch?v=oot-A3Bpkd8&feature=youtu.be)
# Reporting a Bug or Suggest an Improvement

---

* [Reporting a Bug](#reporting-a-bug)
* [Suggest an Improvement](#suggest-am-improvement)

---

## Reporting a Bug

A good bug report should contain the following information:

* Version of the MCA Selector
* Version of the Minecraft world
* Version of Java used to run the MCA Selector
* Operating System
* How to reproduce the bug (if needed with screenshots and world files)
* Debug log in case of a crash (the debug log can be enabled in the settings dialog)

## Suggest an Improvement

Suggesting an improvement should be detailed and in the scope of this application. The MCA Selector is **not** MCEdit.
The goal is manipulation, deletion and merging of Minecraft worlds on the **chunk** level, not on block level.
The entire UI is built on that concept. Suggesting a feature to import e.g. `.schematic` files will not be realized
because the UI is not built for this and it would not fit into this program.

Here is an example suggestion:

> The NBT editor does not show any message about the loading status of the currently selected chunk.
> It should display the following messages:
> 
> * "loading..." (for when the chunk is still loading)
> * "region file does not exist, please reload the map" (for when a region file does not exist)
> * "chunk does not exist" (for when the region file exists but the chunk is empty)

---
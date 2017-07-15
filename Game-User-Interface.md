## Title Screen

For the Title Screen I designed a very simple UI. It includes:

* An **advertising** button, linking to [pigdev's itch.io page](https://pigdev.itch.io)
* An animated **moon** representing the game's main event
* An **achievements and skins** button which will change the scene to the [AchievementsScreen](https://goo.gl/ceqkft)
* A sound interface which contains a **sound** button to mute and unmute, and a **slider** to manually set the volume which can also be achieved by using the <kbd>KEY_VOLUMEUP</kbd> and <kbd> KEY_VOLUMEDOWN </kbd>
* **Play** and **credits** buttons, respectively changing the current scene to [PlayScreen](https://goo.gl/V4i3ct) and [CreditsScreen](https://goo.gl/xdtM2T)
* Three **languages** buttons which will [localize](https://goo.gl/dLE4RV) the game to the respective language:
  * **Brazillian Portuguese**
  * **American English**
  * **Japanese**

Check the basic design at the [Menu Layout](https://goo.gl/fNq3rr) page.

The implementation in Godot follows some rules:
1. Everything is a `Control` or inherited nodes
1. No manual positioning, everything is done using [Control](http://docs.godotengine.org/en/stable/classes/class_control.html?highlight=control)  and [Containers](http://docs.godotengine.org/en/stable/classes/class_container.html#class-container)
1. Use `resolution_changed(resolution, manager)` signal of the [ScreenMargin](https://goo.gl/gDWaaL) class to communicate which node should be `Control.hide()` or `Control.show()`

The current result, which is kinda responsive looks like that:

![Current GUI Implementation](https://goo.gl/xf9yn5)
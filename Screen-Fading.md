# Overview
The _Screen Fading_ module of the Unity 2D Template adds a simple way to manage screen fades in your game/project.

## The ScreenFadeManager
The "ScreenFadeManager" script is the central point of functionality for this module.

In order for the manager to function as intended.
- The ScreenFadeManager script should be attached to a screen-space canvas that covers the whole viewport
- There should only be one ScreenFadeManager in any given scene.

You can use any method of your choosing to acquire a reference to the ScreenFadeManager, but once you have a reference you can use the following methods:

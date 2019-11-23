# Table of Contents
* [Requirements](https://github.com/DanielEverland/ScriptableObject-Architecture/wiki/Quick-Start#requirement)
* [Installation Instructions](https://github.com/DanielEverland/ScriptableObject-Architecture/wiki/Quick-Start#installation-instructions)
* [Tutorial](https://github.com/DanielEverland/ScriptableObject-Architecture/wiki/Quick-Start#tutorial)

# Requirement
The first thing you should do, is ensure your Unity editor version is compatible with SO-A. You currently need Unity version **2017.3 or higher**

# Installation Instructions
There are three ways you can install SO-A. Here's a short guide that explains the pros and cons of each method

#### [Unity Package Manager **(2018.1+)**](https://github.com/DanielEverland/ScriptableObject-Architecture/wiki/Quick-Start#unity-package-manager-instructions)
 **+** Get updates as soon as they're ready.

 **+** Has an in-editor manager for updates.

 **+** Assets are kept in a separate section, which reduces clutter in project-view

 **+/-** Assets will be locked, so you can't modify the source code in any way. Whether this is a good or bad thing is up to you

 **-** Not properly supported until 2018.1

#### [Unity Asset Store](https://github.com/DanielEverland/ScriptableObject-Architecture/wiki/Quick-Start#unity-asset-store-instructions)
 **+** Has an in-editor manager for updates.

 **-** Updates can take several days to be published, due to manual verification step by Unity.

#### [Manual Installation](https://github.com/DanielEverland/ScriptableObject-Architecture/wiki/Quick-Start#manual-installation-1)
 **-** Installation and updating can be tedious

 **-** No in-editor way to check for updates.

## Unity Package Manager Instructions
1. Ensure you're using Unity 2018.1 or higher
2. Open your asset folder

![](https://i.imgur.com/7vSxieI.png)

3. Open the "Packages" folder

![](https://i.imgur.com/ioVxKoR.png)

4. Open the "manifest.json" file in a text editor

![](https://i.imgur.com/9QCa1ca.png)

5. Add the following to your dependencies

`"com.danieleverland.scriptableobjectarchitecture": "https://github.com/DanielEverland/ScriptableObject-Architecture.git#release/stable",`

![](https://i.imgur.com/imj6qI2.png)

6. Save changes. Unity will automatically import the package.

## Unity Asset Store Instructions
1. Open the Unity Asset Store window

![](https://i.imgur.com/a1svp6d.png)

2. Search for "ScriptableObject-Architecture"

![](https://i.imgur.com/YCQWuKf.png)

3. Select the ScriptableObject-Architecture package and click on "IMPORT"

![](https://i.imgur.com/Op3RbPL.png)

4. Import all assets

![](https://i.imgur.com/80dJh2z.png)

## Manual Installation
1. Navigate to the [GitHub Release Page](https://github.com/DanielEverland/ScriptableObject-Architecture/releases)

2. Open the newest release and click on the .unitypackage file

![](https://i.imgur.com/D3Xf4J7.png)

3. In Unity, click on Assets > Import Package > Custom Package...

![](https://i.imgur.com/Fugx1Vb.png)

4. Select the downloaded .unitypackage file

![](https://i.imgur.com/OhDn8JJ.png)

5. Import all assets

![](https://i.imgur.com/PXDoNWL.png)

# Tutorial
**Under Construction**

Throughout this tutorial I'll take you through the step-by-step instructions for using the following features of ScriptableObject-Architecture

* Variables
* Clamped Variable
* References
* Events
* Typed events
* Runtime sets

This will also give you a fundamental understanding of how using scriptable objects can improve your architecture in terms of decoupling systems and debugging them.

In order to keep the length of this tutorial manageable, I will only describe code and concepts relating to SO-A specifically. Everything else, like how to register collisions in Unity, code snippets for code that makes the player move etc. will not be covered. The entire repository is available [in the branch called "tutorial"](https://github.com/DanielEverland/ScriptableObject-Architecture/tree/tutorial), though, in case you want to check it out.

## Creating a Player
- Player (Variables - Max Health, Clamped Variables - Current Health, References)

## Adding a healthbar
- Health UI (Events - OnDamagedEvent, decoupling)

## Taking damage
- Damage Indicator (Typed event)

## Placing cubes
- Placing Cubes (Runtime sets)
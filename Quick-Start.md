# Requirement
The first thing you should do, is ensure your Unity editor version is compatible with SO-A. You currently need Unity version **2017.3 or higher**

# Installation Options
There are three ways you can install SO-A, although using the package manager is highly recommended. It's recommended because updates through the asset store have to go through a manual verification system, which can take several days to complete, and manual installation can be tedious to update. The package manager allows you to get updates the second they're available, without the tediousness of having to manage assets manually. It also doesn't clutter your project window with SO-A assets, since they're kept in a separate view for all your other packages.

* **Recommended:** [Unity Package Manager **(2018.1+)**](https://github.com/DanielEverland/ScriptableObject-Architecture/wiki/_new#unity-package-manager-instructions)
* [Unity Asset Store](https://github.com/DanielEverland/ScriptableObject-Architecture/wiki/_new#unity-asset-store-instructions)
* [Manual Installation](https://github.com/DanielEverland/ScriptableObject-Architecture/wiki/_new#manual-installation)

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
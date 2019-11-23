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
* References
* Events
* Typed events
* Runtime sets

This will also give you a fundamental understanding of how using scriptable objects can improve your architecture in terms of decoupling systems and debugging them.

In order to keep the length of this tutorial manageable, I will only describe code and concepts relating to SO-A specifically. Everything else, like how to register collisions in Unity, code snippets for code that makes the player move etc. will not be covered. The entire repository is available [in the branch called "tutorial"](https://github.com/DanielEverland/ScriptableObject-Architecture/tree/tutorial), though, in case you want to check it out.

## Creating a Player
The first thing we're going to do is create two assets. These assets will define the maximum- and current amount of health the player has. These are both what SO-A calls 'variables', as they store data, and both will be of the type `float`. 

First, we'll create the max health variable. To do so, simply right-click somewhere in your project and select Create > Variables > float.

![](https://i.imgur.com/OcLxyec.png)

We're going to name this asset "PlayerMaxHealth" and set its value to 100

![](https://i.imgur.com/S6XzgxT.png)

We're going to do the exact same thing for our players current health, but leave it blank, since it'll be managed by code.

![](https://i.imgur.com/wAQXOKH.png)

Great! Now we need to tie this together with some code. For now the only responsibility of this piece of code is to set the current health to maximum when the game starts, but we'll expand it later on to add more complex behaviour.

This leads us to SO-A's next concept: references. References are what allows us to reference some value from our code without knowing where it comes from - all we care about is reading and writing to it, the rest is handled entirely from Unity's inspector. We're dealing with data of the type `float`, so we want to use the reference type called `FloatReference`.

We simply create a component that includes the following snippet

```Csharp
[SerializeField]
private FloatReference currentHealth = null;
[SerializeField]
private FloatReference maxHealth = null;

private void Awake()
{
    currentHealth.Value = maxHealth.Value;
}
```

In order to couple our assets to these values, we simply drag them into the inspector

![](https://i.imgur.com/ZSl5tJv.gif)

Let's move on to something more complex. We want to be able to know when the player dies, but it doesn't really make sense the variable's value every frame. Instead we're going to introduce a new concept: event listeners. Event listeners automatically subscribe to an event (or a variable, in this case), and will let you know when said event is raised. If you subscribe to a variable, the event is raised whenever the value of the variable changes.

First step is to add a `GameEventListener` component to our player, which is our event listener, obviously.

![](https://i.imgur.com/xEsUG3O.png)

Next, we drag our current health variable into the field called "Event"

![](https://i.imgur.com/a8bEqC6.gif)

Alright, now we want to couple this event listener to our script. First, we create a function in our player health component the event listener can call - the important part here is that the protection level of the function is public, otherwise the event listener component won't be able to see it.

```csharp
public void HealthChanged()
{
}
```

Next step is to couple the event listener with this function. This step uses a Unity feature called UnityEvents, so I'll skip the details, but you basically drag the component that contains the function, and then select the function from the dropdown.

![](https://i.imgur.com/iDUeRgg.gif)

Last step is to add functionality to our function. If the current health is zero or below, we destroy it.

```csharp
public void HealthChanged()
{
    if (currentHealth.Value < 0)
        Destroy(gameObject);
}
```

Alrighty, everything's setup and done. If you did this the conventional way you would already at this point encounter an issue - there's nothing in our game that damages the player, so we're not able to test if this works. This is where SO-A's strength shows, since we're already able to test this, simply by using the inspector.

![](https://i.imgur.com/EdOxLC4.gif)

This is a very important aspect of SO-A; the ability to debug systems by manipulating them directly. We're able to test that this system works, simply by changing the values which it composes of - we're not reliant on different systems, like enemy AI, in order to make sure that player death works.

Next up: adding a healthbar.

## Adding a healthbar
I've added a healthbar and made sure that it works like you'd expect

![](https://i.imgur.com/6kY8aU2.gif)

Time to couple this with our health value.

To do this we actually only need a very simple component. The component will, every frame, calculate its fill value by dividing the current health with the maximum health.

We can improve this system by only doing this calculation when the player's health changes. I'll leave that up to the reader as an assignment.

```csharp
[SerializeField]
private Image fillImage = null;
[SerializeField]
private FloatReference currentHealth = null;
[SerializeField]
private FloatReference maxHealth = null;

private void Update()
{
    fillImage.fillAmount = currentHealth.Value / maxHealth.Value;
}
```

That's it! We can now test the healthbar again, but this time instead of manipulating the fill image directly, we simply manipulate the player's health in the inspector. 

![](https://i.imgur.com/VefdIBl.gif)

Note how versatile this is - the player doesn't even have to be present in the scene for this to work, you can test this in a scene that only contains the healthbar.

## Placing cubes
- Placing Cubes (Runtime sets)
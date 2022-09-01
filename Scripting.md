# Important Classes

## GameObject

> `GameObject` class is used to represent anything which can exist in a Scene.

GameObjects are the building blocks for scenes in Unity, and act as a container for functional components which determine how the GameObject looks, and what the GameObject does.

GameObjects are active by default, but can be deactivated, which turns off all components attached to the GameObject. This generally means it will become invisible, and not receive any of the normal callbacks or events such as `Update` or `FixedUpdate`.

The GameObject’s active status is represented by the checkbox to the left of the GameObject’s name. You can control this using `GameObject.SetActive`.

You can also read the current active state using `GameObject.activeSelf`, and whether or not the GameObject is actually active in the scene using `GameObject.activeInHierarchy`. The latter of these two is necessary because whether a GameObject is actually active is determined by its own active state, plus the active state of all of its parents. If any of its parents are not active, then it will not be active despite its own active setting.

Some of Unity’s systems, such as _Global Illumination, Occlusion, Batching, Navigation, and Reflection Probes_, rely on the **static** status of a GameObject. You can control which of Unity’s systems consider the GameObject to be static by using `GameObjectUtility.SetStaticEditorFlags`.

Tags provide a way of marking and identifying types of GameObject in your scene and Layers provide a similar but distinct way of including or excluding groups of GameObjects from certain built-in actions, such as rendering or physics collisions.

You can modify tag and layer values via script using the `GameObject.tag` and `GameObject.layer` properties. You can also check a GameObject’s tag efficiently by using the `CompareTag` method, which includes validation of whether the tag exists, and does not cause any memory allocation.

## Creating and Destroying GameObjects (derrived from `UnityEditor.Object`)

- GameObject can be created using the `Instantiate` method which makes a new copy of an existing object.

- `Destroy` method that will destroy an object after the frame update. Note that the 'Destroy' function can destroy individual components without affecting the GameObject itself.

``` c#
Destroy(this); // destroy script

Destroy(gameObject); // destroy game object
```
To create instances of Unity’s built-in primitives, use `GameObject.CreatePrimitive`, which instantiates a primitive of the type that you specify. The available primitive types are `Sphere`, `Capsule`, `Cylinder`, `Cube`, `Plane` and `Quad`.

```c#
GameObject.CreatePrimitive(PrimitiveType.Cube);
```

## Access to components

```c#

AddComponent<Type>();

GetComponent<Type>();

```

## Finding child GameObjects

```c#

// because all GameObjects implicitly have a Transform
foreach (Transform t in transform) {}

```

You can also locate a specific child object by name using the `Transform.Find` method:

```c#
transform.Find("Frying Pan");
```

## Finding GameObjects by Name or Tag

```c#
GameObject player;
GameObject chef;
GameObject[] stoves;

player = GameObject.Find("MainHeroCharacter");
chef   = GameObject.FindWithTag("Chef");
stoves = GameObject.FindGameObjectsWithTag("Stove");
```

## Sending and Broadcasting messages

`BroadcastMessage` allows you to send out a call to a named method, without being specific about where that method should be implemented. You can use it to call a named method on every MonoBehaviour on a particular GameObject or any of its children. You can optionally choose to enforce that there must be at least one receiver (or an error is generated).

`SendMessage` is a little more specific, and only sends the call to a named method on the GameObject itself, and not its children.

`SendMessageUpwards` is similar, but sends out the call to a named method on the GameObject and all its parents.

# MonoBehaviour

> The `MonoBehaviour` class is the base class from which every Unity script derives, by default. It provides the framework which allows you to attach your script to a GameObject in the editor, as well as providing hooks into useful Events such as `Start` and `Update`.

- Allows you to start, stop, and manage Coroutines.
- Provides access to a large collection of event messages, which allows you to execute your code based on what is currently happening in your project.

# Object

> `Object` acts as a base class for all objects that Unity can reference in the editor. Classes which inherit from `UnityEngine.Object` have special functionality which means they can be dragged and dropped into fields in the Inspector, or picked using the Object Picker next to an Object field.

The `Object` class provides a few methods which allow you to `Instantiate` and `Destroy` them properly, as well as finding references to Objects of a specific type.

When creating your own objects via scripting, you typically do not want to inherit directly from `Object`. Instead, you should inherit from a class designed to be more specific to your goal:

- `MonoBehaviour` if you want to write a custom component which you can add to a GameObject, to control what the GameObject does or provide some functionality relating to it.

- `ScriptableObject` if you want to create custom assets which can store serialized data.

Both of these inherit from Unity’s `Object` class, but provide extra functionality to suit those purposes.

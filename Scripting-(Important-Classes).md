# GameObject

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

# Vectors

Vectors are a fundamental mathematical concept which allow you to describe a direction and magnitude. Unity provides the Vector2, Vector3 and Vector4 classes for working with 2D, 3D, and 4D vectors.

## Addition 

When two vectors are added together, the result is equivalent to taking the original vectors as “steps”, one after the other. Note that the order of the two parameters doesn’t matter, since the result is the same either way.

![image](https://user-images.githubusercontent.com/7611372/187887966-25616b91-7759-4018-b8fb-5924ad152c25.png)

If the first vector is taken as a point in space then the second can be interpreted as an offset or “jump” from that position.

If the vectors represent forces then it is more intuitive to think of them in terms of their direction and magnitude (the magnitude indicates the size of the force). Adding two force vectors results in a new vector equivalent to the combination of the forces. This concept is often useful when applying forces with several separate components acting at once.

## Subtraction

Vector subtraction is most often used to get the _direction and distance from one object to another_. If one point in space is subtracted from another, then the result is a vector that “points” from one object to the other. This vector’s magnitude is equal to the distance between the two positions.

![image](https://user-images.githubusercontent.com/7611372/187888426-36bedea2-1ef4-4251-b24e-83959c5b7c0c.png)

> Note that the order of the two parameters **does** matter with subtraction

> You can normalize a vector by dividing it by its own magnitude

If you only need to use the distance for comparison (for a proximity check, say) then **you can avoid the magnitude calculation** altogether. The `sqrMagnitude` property gives the square of the magnitude value, and is calculated like the magnitude but without the time-consuming square root operation. Rather than compare the magnitude against a known distance, you can compare the squared magnitude against the squared distance.

```c#
// This is much more efficient than using the true magnitude in the comparison.
vec.sqrMagnitude < dist * dist
```

## Scalar Multiplication and Division

The meaning of this is that a scalar only has “scale” or magnitude whereas a vector has both magnitude and direction.

Multiplying a vector by a scalar results in a vector that points in the same direction as the original. However, the new vector’s magnitude is equal to the original magnitude multiplied by the scalar value.

Likewise, scalar division divides the original vector’s magnitude by the scalar.

These operations are useful when the vector represents a movement offset or a force. They allow you to change the magnitude of the vector without affecting its direction.

When any vector is divided by its own magnitude, the result is a vector with a magnitude of 1, which is known as a normalized vector. If a normalized vector is multiplied by a scalar then the magnitude of the result will be equal to that scalar value. This is useful when the direction of a force is constant but the strength is controllable.

## Dot Product

The dot product takes two vectors and returns a scalar. This scalar is equal to the magnitudes of the two vectors multiplied together and the result multiplied by the cosine of the angle between the vectors. When both vectors are normalized, the cosine essentially states how far the first vector extends in the second’s direction (or vice-versa - the order of the parameters doesn’t matter).

![image](https://user-images.githubusercontent.com/7611372/187889935-54480030-55bc-4ca0-a6d5-53ecb5ae7555.png)

The dot product is useful if you want to calculate the amount of one vector’s magnitude that lies in the direction of another vector.

> The dot product is a mathematically simpler operation than calculating the cosine, so it can be used in place of the `Mathf.Cos` function or the vector magnitude operation in some circumstances (it doesn’t do exactly the same thing but sometimes the effect is equivalent). However, calculating the dot product function takes much less CPU time and so it can be a valuable optimization.

```c# 
/*
For example, a car’s speedometer typically works by measuring the rotational speed of the wheels. The car may not be moving directly forward (it may be skidding sideways, for example) in which case part of the motion will not be in the direction the car is facing - and so won’t be measured by the speedometer. The magnitude of an object’s rigidbody.velocity vector will give the speed in its direction of overall motion but to isolate the speed in the forward direction, you should use the dot product
*/
var fwdSpeed = Vector3.Dot(rigidbody.velocity, transform.forward);
```

> The direction can be anything you like but the direction vector must always be normalized for this calculation. Not only is the result more correct than the magnitude of the velocity, it also **avoids the slow square root operation involved in finding the magnitude**.

## Cross Product

The cross product is only meaningful for 3D vectors. It takes two 3D vectors as input and returns another 3D vector as its result. The result vector is **perpendicular **to the two input vectors. You can use the “right hand screw rule” to remember the direction of the output vector from the ordering of the input vectors.

> The magnitude of the result is equal to the magnitudes of the input vectors multiplied together and then that value multiplied by the sine of the angle between them.

> Like the dot product, it is very efficient mathematically and can be used to optimize code that would otherwise depend on slower transcendental functions such as sine and cosine.

## Computing a Normal/Perpendicular vector

A “normal” vector (ie. a vector perpendicular to a plane) is required frequently during mesh generation and is also useful in path following and other situations.

Given three points in the plane, say the corner points of a mesh triangle, you can find the normal as follows:

- Pick one of the three points
- Subtract it from each of the two other points separately (resulting in two new vectors, “Side 1” and “Side 2”)
- Calculate the cross product of the vectors “Side 1” and “Side 2”
- The result of the cross product is a new vector that is perpendicular to the plane.

![image](https://user-images.githubusercontent.com/7611372/187892399-bd158483-2ff3-42ae-9b01-83b3a89694a1.png)

```c#
Vector3 a;
Vector3 b;
Vector3 c;

Vector3 side1 = b - a;
Vector3 side2 = c - a;

Vector3 normal = Vector3.Cross(side1, side2);
```

For meshes, the normal vector must also be normalized. This can be done with the normalized property, but there is another trick which is occasionally useful. You can also normalize the perpendicular vector by dividing it by its magnitude:

```c#
float perpLength = perp.magnitude;
perp /= perpLength;
```

> The area of the triangle is equal to `perpLength / 2`.

# Quaternion

Unity uses the `Quaternion` class to store the three dimensional orientation of GameObjects, as well as using them to describe a relative rotation from one orientation to another.

When dealing with handling rotations in your scripts, you should use the `Quaternion` class and its functions to create and modify rotational values. There are some situations where it is valid to use Euler angles, but you should bear in mind:

- You should use the Quaternion Class functions that deal with Euler angles
- Retrieving, modifying, and re-applying Euler values from a rotation can cause unintentional side-effects

When you read the `.eulerAngles` property, Unity converts the Quaternion's internal representation of the rotation to Euler angles. Because, there is more than one way to represent any given rotation using Euler angles, the values you read back out may be quite different from the values you assigned. This can cause confusion if you are trying to gradually increment the values to produce animation.

## Creating Rotations:

- `Quaternion.LookRotation`
- `Quaternion.Angle`
- `Quaternion.AngleAxis`
- `Quaternion.FromToRotation`

## Manipulating Rotations:

- `Quaternion.Slerp`
- `Quaternion.Inverse`
- `Quaternion.RotateTowards`

`Transform` class also provides methods which allow you to work with the `Quaternion` rotations:

- `Transform.Rotate`
- `Transform.RotateAround`

Wrong:

```c#
// rotation scripting mistake #1
// the mistake here is that we are modifying the x value of a quaternion
// this value does not represent an angle, and does not produce desired results

void Update ()
{
    var rot = transform.rotation;
    rot.x += Time.deltaTime * 10;
    transform.rotation = rot;
}

// rotation scripting mistake #2
// Read, modify, then write the Euler values from a Quaternion.
// Because these values are calculated from a Quaternion,
// each new rotation might return very different Euler angles, which might suffer from gimbal lock.

void Update ()
{
    var angles = transform.rotation.eulerAngles;
    angles.x += Time.deltaTime * 10;
    transform.rotation = Quaternion.Euler(angles);
}
```

Correct:

```c#
// Rotation scripting with Euler angles correctly.
// Store the Euler angle in a class variable, and only use it to
// apply it as an Euler angle, but never rely on reading the Euler back.

float x;
void Update ()
{
    x += Time.deltaTime * 10;
    transform.rotation = Quaternion.Euler(x,0,0);
}
```

# ScriptableObject

A ScriptableObject is a data container that you can use to save large amounts of data, independent of class instances. One of the main use cases for ScriptableObjects is to reduce your Project’s memory usage by avoiding copies of values. This is useful if your Project has a Prefab that stores unchanging data in attached MonoBehaviour scripts.

Every time you instantiate that Prefab, it will get its own copy of that data. Instead of using the method, and storing duplicated data, you can use a ScriptableObject to store the data and then access it by reference from all of the Prefabs. This means that there is one copy of the data in memory.

Just like MonoBehaviours, ScriptableObjects derive from the base Unity object but, unlike MonoBehaviours, you can not attach a ScriptableObject to a GameObject. Instead, you need to save them as Assets in your Project.

The main use cases for ScriptableObjects are:

- Saving and storing data during an Editor session
- Saving data as an Asset in your Project to use at run time
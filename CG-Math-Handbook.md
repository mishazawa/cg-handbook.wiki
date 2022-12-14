# Vector math

Vector - expression of direction and length. 
```ts
const vector = vec(x, y, z);
vector.length
```
## Operations with vectors
### Addition
![image](https://user-images.githubusercontent.com/7611372/202461509-4fc881d6-ad2c-4e74-b994-fb48d59ac6fb.png)


```js
v1 = vec(1, 0, 0);
v2 = vec(0, 1, 0);

/*
v3.x = v1.x + v2.x
v3.y = v1.y + v2.y
v3.z = v1.z + v2.z
*/

v3 = v1 + v2;
// 1, 1, 0
```
### Subtraction
Basically, just addition with negative values.

### Multiplication / division
Changing length of vector
```js
v1 = vec(10, 10, 0);

v2 = v1 / 10; // or v1 * 0.1
// 1, 1, 0
```

### Normalization and magnitude
Normalized vector which is 1 unit length.

Magnitude - length/size of vector.

```js
v = vec(5, 5, 5)
v.length // 8.66025

v1 = normalize(v)// 0.57735, 0.57735, 0.57735
v1.length // 1
```
### Dot product

Dot product is projection of length of vector to another vector.

![image](https://user-images.githubusercontent.com/7611372/202464977-18c9a3d6-ee87-4491-a1a4-5530a85ac782.png)

```js
v1 = vec(1, 0, 0);
v2 = vec(0, 1, 0);
v3 = vec(-1, 0, 0);

dot(v1, v2); // 0
dot(v1, v1); // 1
dot(v1, v3); // -1
```

### Cross product

Cross product calculates perpendicular vector to another two vectors.

![image](https://user-images.githubusercontent.com/7611372/202467877-50be9ed2-7171-4c9b-923a-eff29785cb2d.png)

```js
v1 = vec(1, 0, 0);
v2 = vec(0, 1, 0);
v3 = cross(v1, v2); // 0, 0, 1
```

# Trigonometry
## Radians/degrees

PI = length of circle divided by its diameter.

```js
PI rad = 180 degrees
2PI = 360
```

### Conversion

```js
rad = deg * PI / 180

deg = rad * 180 / PI
```
## `sin`, `cos` & `tan`

![image](https://user-images.githubusercontent.com/7611372/202475393-f1efca6d-5d7c-4484-af3b-961bb0c6097d.png)

### `secant`, `cosecant` & `cotan`
Just inverted `sin`, `cos` and `tan`.

```js
secant   = 1/sin(rad)
cosecant = 1/cos(rad)
cotan    = 1/tan(rad)
```

### Unit circle 
![image](https://user-images.githubusercontent.com/7611372/202477157-989816ad-88f8-4cd3-a75c-d17688e4ceb7.png)

```js
x = radius * cos(sampled_angle);
y = radius * sin(sampled_angle);
```

<img width="300" alt="image" src="https://user-images.githubusercontent.com/7611372/202478478-714d452d-1c82-4427-b0e8-cae6fd4ceb91.png">

```js 
// draw circle
for (let i = 0; i < 360; i++) {
  const irad = degToRad(i);
  pos = r * vec(cos(irad), sin(irad));
  point(pos);
}
```

<img width="539" alt="image" src="https://user-images.githubusercontent.com/7611372/202481295-56e1d56f-d00e-4ffc-9c61-ecc734b82d9d.png">

```js
// draw wave
for (let i = 0; i < 360; i++) {
  const irad = degToRad(i);
  pos = amp * vec(irad, sin(irad));
  point(pos);
}
```
## Inverse trigonometry (to estimate angle value)

Inverse trigonometric functions are used to convert from Cartesian coordinates (x, y) to polar coordinates (r, θ). For example, if you have a point (x, y) in Cartesian coordinates and you want to rotate it by some angle θ, you can use the inverse trigonometric functions to convert the point to polar coordinates (r, θ), perform the rotation, and then convert the point back to Cartesian coordinates. This allows you to easily apply rotations to points and other geometric objects in a two-dimensional space.

<img width="264" alt="image" src="https://user-images.githubusercontent.com/7611372/202486524-14449b98-7cd9-434d-a8ec-5984dbe82fd6.png">


```js 
angle = asin(b/a) // sin (0 - 90)
angle = acos(c/a) // cos (0 - 180)
angle = atan(b/c) // tan (0 - 90) =/
```

### Atan2 to estimate 0 - 360

The atan2 function is a variant of the inverse tangent function that is used to compute the angle of a point relative to the origin (0, 0) in a two-dimensional coordinate system. Unlike the standard inverse tangent function, which only gives the angle of a point on the positive x-axis, the atan2 function can compute the angle of a point for any position in the plane.

```js
angle = atan2(b, c); // atan2(y, x)
```

# Quaternion

Representation of rotation.

```js
vec4(x, y, z, w)
```
### Houdini

```vex
v@v = {1, 0, 0};
vector4 q = quaternion($PI/2, {0, 1, 0});

@N = qrotate(q, @v);
```

<img width="341" alt="image" src="https://user-images.githubusercontent.com/7611372/202493177-c346cd5e-46f5-4ff5-a4d2-ad28c2c7509f.png">


### Three.js

```js
const quaternion = new THREE.Quaternion();
quaternion.setFromAxisAngle( new THREE.Vector3( 0, 1, 0 ), Math.PI / 2 );

const vector = new THREE.Vector3( 1, 0, 0 );
vector.applyQuaternion( quaternion );
```

### Dihedral

A `dihedral` operation is a type of symmetry that involves a reflection across a plane, followed by a rotation about an axis that is perpendicular to that plane.

To apply a dihedral operation to a vector, you can follow these steps:

1. Determine the plane of reflection and the axis of rotation. This is important because it will determine the direction of the reflection and the amount of rotation.

2. Reflect the vector across the plane of reflection. This can be done by multiplying the vector by a matrix that represents the reflection.

3. Rotate the vector about the axis of rotation. This can be done by multiplying the vector by a matrix that represents the rotation.

4. Repeat the reflection and rotation steps as needed to achieve the desired dihedral symmetry.

```
vector v1 = {1, 0, 0};
vector v2 = {0, 1, 0};

vector4 q = dihedral(v1, v2);

@P = qrotate(q, @P);

```
<img width="428" alt="image" src="https://user-images.githubusercontent.com/7611372/202494756-a5dd486e-58e0-4fd4-b8c3-90a5ef8a9b87.png">

# Matrices / Transformations

Grid of numbers.
In 2D space, a transformation matrix is a 3x3 matrix that defines how a point in the plane is mapped to a new position. In 3D space, a transformation matrix is a 4x4 matrix.

### Identity matrix

```
1 0 0 0
0 1 0 0
0 0 1 0
0 0 0 1
```

```vex
matrix m = ident();
```

```js
const m = new THREE.Matrix4();
```

## Operations with matrices

### Determinant

Used to check is matrix has inverse matrix variant.

### Inverse

Used to reverse transformations.

The inverse of the matrix representing the transformation is the matrix that undoes the transformation. For example, the inverse of a matrix that represents a rotation in 3D space is the matrix that represents the opposite rotation.

To find the inverse of a matrix, we need to find a matrix that, when multiplied by the original matrix, yields the identity matrix.

In general, finding the inverse of a matrix can be computationally expensive, especially for large matrices. Therefore, in computer graphics, it is often more efficient to use the transpose of a matrix to represent the inverse of a transformation. This is because the transpose of a matrix is often the matrix that represents the inverse of the original transformation.

```
@P *= inverse(4@mat);
```

### Transpose

Swap rows with columns.

Transpose of a rotation matrix is the same as its inverse. This is because rotation matrices are orthogonal matrices, which means that the transpose of a rotation matrix is also its inverse.

If a matrix includes a translation component in addition to the rotation component, then the transpose of the matrix is not the same as its inverse. In this case, a simplified inversion algorithm can be used, involving a transpose and an adjustment of the translation term. 

In general, to invert a matrix that encodes complex transformations, a full inversion function must be used. This can be computationally expensive, especially for large matrices.

### Multiplication scalar

Just each number multiplied.

```
[A A A]       [kA kA kA]
[A A A] * k = [kA kA kA]
[A A A]       [kA kA kA]
```

### Multiplication vector

Same as multiplication with matrix, aka **column matrix**.

```
// column based (OpenGL)
M*vec = res

// row based (DirectX, Houdini)
vec*M = res
```

### Multiplication matrix

Operation order is matter. TRS ≠ RTS ≠ SRT.

**ROW x COLUMN**

```
[a b] * [e f] = [a*e + b*g][a*f + b*h]
[c d]   [g h]   [c*e + d*g][c*f + d*h]
```

#### Identity matrix

```
[a b] * [1 0] = [a b]
[c d]   [0 1]   [c d]
```

### Transformation matrix

To apply a transformation to a point, the point is represented as a column vector, and the transformation matrix is multiplied by the vector to produce a new vector representing the transformed point. The specific elements of the transformation matrix determine the type of transformation that is applied. For example, a translation transformation matrix will contain elements that specify the distances by which the point should be moved in the x, y, and z directions.

```js
// Position

1 0 0 0
0 1 0 0
0 0 1 0
x y z 1

// Rotation
r r r 0
r r r 0
r r r 0
0 0 0 1

// Scale

x 0 0 0
0 y 0 0
0 0 z 0
0 0 0 1
```



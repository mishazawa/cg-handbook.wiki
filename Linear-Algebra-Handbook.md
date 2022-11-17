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


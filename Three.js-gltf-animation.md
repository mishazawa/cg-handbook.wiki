## Create and animate model



## Load glb

```ts
// helper fn
// to load glb model
// https://threejs.org/docs/#examples/en/loaders/GLTFLoader
const load = url => new Promise((res, rej) => new GLTFLoader().load(url, data => res(data), null, rej));

// ...

// inside scene initialization

// load model
const model = await load(URL_MODEL) as Object3D;

// extract mesh from glb (it can be array of meshes or tree)
const mesh = model['scene'] as Mesh;

// f.e. extract clip by name 
// model.animations -> Array<THREE.AnimationClip>
// https://threejs.org/docs/#api/en/animation/AnimationClip
const currentClip = AnimationClip.findByName(model.animations, "ExampleAnimation");

// attach mesh to animation
// https://threejs.org/docs/#api/en/animation/AnimationMixer
const mixer = new AnimationMixer(mesh);

// get reference for clip to use his methods
// https://threejs.org/docs/#api/en/animation/AnimationMixer.clipAction
const action = mixer.clipAction(currentClip);

// add mesh to scene
scene.add(mesh);

// ...

// to play animation it should be updated each frame
// https://threejs.org/docs/#api/en/animation/AnimationMixer.update
function update(deltaTime) {
    mixer.update(deltaTime);
}

// ...

// somewhere in code trigger animation
// https://threejs.org/docs/#api/en/animation/AnimationAction
action.reset().play();
```

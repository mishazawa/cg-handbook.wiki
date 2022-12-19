# Forward rendering

FR is a rendering pipeline that performs the shading of pixels as it processes the geometric information for a frame. In a forward renderer, the rendering process is typically done in a single pass, where the renderer traverses the geometric primitives in the scene and performs the necessary shading calculations for each pixel as it goes.

In contrast to a [deferred rendering](#Deferred-rendering), a forward renderer does not store the geometric and material information for a frame in intermediate buffers. Instead, it performs the shading calculations directly on the final pixel colors for the frame. This can make forward rendering more efficient for simple scenes with few light sources, as there is no need to perform an additional lighting pass.

However, forward rendering becomes less efficient as the complexity of the scene increases, particularly in the presence of many light sources. In these cases, the renderer may need to perform the shading calculations multiple times for each pixel, leading to slower rendering times. Forward rendering also tends to be less flexible in terms of the types of lighting and shading effects that can be achieved, as the renderer does not have access to as much information about the geometry and materials in the scene.

Forward rendering is still widely used in many rendering applications, particularly for real-time rendering in games and other interactive applications. However, it has largely been superseded by more advanced rendering techniques such as deferred rendering and physically based rendering, which offer improved performance and visual quality for more complex scenes.

# Deferred rendering

DR is a rendering pipeline that delays the shading of pixels until all geometric and lighting information for a frame has been processed. In a deferred renderer, the rendering process is typically split into two stages: a geometry pass and a lighting pass.

In the geometry pass, the renderer processes all the geometric information for a frame and stores it in a set of buffers known as g-buffers. These g-buffers typically store information such as surface normals, depth, and material properties for each pixel in the frame.

In the lighting pass, the renderer uses the information stored in the g-buffers to compute the final pixel colors for the frame. This process involves calculating the lighting contributions from all the light sources in the scene, as well as any other visual effects such as shadows and reflections.

Deferred rendering has several advantages over traditional forward rendering pipelines. It allows for more efficient rendering of complex scenes with many light sources, as the lighting calculations can be done independently for each pixel and parallelized on modern graphics hardware. It also allows for greater flexibility in the types of lighting and shading effects that can be achieved, as all the necessary geometric and material information is available during the lighting pass.

Deferred rendering can also be more complex to implement and may not be well-suited for certain types of rendering tasks, such as those that require real-time alpha blending or transparent rendering.

# Reverse rendering

RR is a technique used to visualize the process of rendering a 3D scene by rendering it in reverse order, starting with the final pixel colors and working backwards through the rendering pipeline.

Reverse rendering can be useful for understanding the various steps involved in rendering a 3D scene and for debugging rendering issues. It can also be used as a creative tool to generate unique visual effects by manipulating the rendering process in unconventional ways.

To implement reverse rendering, the renderer would need to store the intermediate rendering results for each step in the rendering pipeline and then use these results to recreate the rendering process in reverse order. This can be a complex and computationally intensive task, and may not be practical for real-time rendering applications.
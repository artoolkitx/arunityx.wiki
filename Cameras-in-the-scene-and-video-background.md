At runtime, artoolkitX for Unity creates objects in the scene to render the camera feed behind your AR content. We call this the "video background". For a monocular camera, a single Unity Texture2D and a gameobject and components to render the texture are created during `ARXController.StartAR()`, and dynamically updated each loop through `ARXController.UpdateAR()`.

The video background requires its own layer. You specify this layer via the setting on ARXController:

<img width="605" alt="Unity Editor view of ARXController component, showing the layer setting under video settings" src="https://github.com/artoolkitx/arunityx/assets/5752887/056e5bc0-7e61-4e14-8830-c0e2c8e114b8">

The video background will be created in this layer, and associated with a 2D orthogonal camera which renders only this layer. While any Camera with ARXCamera component attached will have its culling mask set so as to not render the content of this layer, if you have other camera cameras in the scene you should unset this layer on their culling mask:

<img width="1139" alt="Unity Editor view of an extra Camera component showing its culling mask with video background layer unchecked" src="https://github.com/artoolkitx/arunityx/assets/5752887/5c38581b-1eaf-4e7b-bb73-ec59b427906c">

Since the video background image is not usually wanted in the Unity Editor scene view, it is recommended to hide the layer from the scene view using the Layers inspector. Click the "eye" icon so it is crossed out.

<img width="262" alt="Unity Editor layers inspector with AR background layer hidden" src="https://github.com/artoolkitx/arunityx/assets/5752887/73476836-2e1c-4448-a698-26967453c880">

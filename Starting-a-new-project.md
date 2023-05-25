## Getting and installing the arunityX package

1. Download the latest arunityX package release from GitHub at https://github.com/artoolkitx/arunityx/releases/latest.
<img width="1148" alt="image" src="https://user-images.githubusercontent.com/5752887/228722283-b93d89e2-c89c-42f4-8b2f-0cfc548dcd1c.png">
2. If starting with a new Unity project, the "3D" template is most appropriate.
<img width="1136" alt="image" src="https://user-images.githubusercontent.com/5752887/228721762-b13e25db-2d34-4afc-98c1-b706a253cca1.png">
3. From Unity, choose Unity's "import custom package" menu item:
<img width="558" alt="image" src="https://user-images.githubusercontent.com/5752887/228721891-a48da77a-ba79-4027-a135-b2e8d26e4439.png">
4. Navigate to wherever you downloaded the package:
<img width="529" alt="Select the downloaded arunityX.unitypackage" src="https://user-images.githubusercontent.com/5752887/234728459-e4f1eb02-b471-40b2-81d7-da8a0b5452d7.png">
5. Choose which parts of the package to import in Unity's dialog, then click "import.
<img width="826" alt="Choose which parts of the package to import in Unity's dialog" src="https://user-images.githubusercontent.com/5752887/234728580-ecd023a4-0de8-4eef-9ad2-6723196c5ad0.png">

## Add essential artoolkit objects in the scene

1. There are a handful of essential components you should add into your scene. The key component that results in loading of the ARX plugin is `ARController`. Generally, this is most conveniently added to an empty gameobject in your scene. Once added, Unity will also add an `ARVideoConfig` object.
2. Locate the root object of your scene which is the "origin" for the part of your scene which you wish to manipulate via artoolkit. Add an instance of the `AROrigin` component to this object. 
3. Add an instance of `ARCamera` to the object containing the Unity `Camera` object.

## Add trackables and components to objects you want to move.
artoolkit supports two common modes of building an AR scene:
* GameObjects are considered "attached" to trackables, and moved around in the scene match the relative position of the trackables to the scene origin in the scene. This is the most common choice. In this choice, you will use `ARTrackedObject` components in the scene.
* As an alternative, the camera can be moved directly relative to a trackable in the scene. Sometimes, this is preferable if you have a single trackable. In this choice, you will use a single `ARTrackedCamera` component in the scene.

In either case, you will need to define what real-world objects should be tracked; so-called "trackables". artoolkit offers a choice between 2D planar images, or square markers with a border. For square markers, the interior of the marker can be defined by a 2D barcode (of varying types) or simple images (with some restrictions).

To define the trackable at design time, simply add one or more `ARTrackable` components. Usually, these are best kept grouped on the same GameObject as the ARController. If you want to defined trackables at runtime in code, take a look at the source for `ARTrackable.cs` for the factory methods including `ARTrackale.Add2D()`, `ARTrackale.AddSquareBarcode()` and `ARTrackale.AddSquarePattern()`.

When adding each `ARTrackable`, be sure to set it's "tag" value. This is a string which is used to link the `ARTrackable` to the `ARTrackedObject` or `ARTrackedCamera` in the scene.

If you want to move objects in the scene to match the trackable motion, next add an `ARTrackedObject` to the root of the object in the scene, and set its tag to the tag of the `ARTrackable` you want it to track. `ARTrackedObject` causes the object's transform to be updated at runtime.

If you prefer to move the camera relative to a single trackable, instead add an `ARTrackedCamera` to the main `Camera` object in your scene and set its tag to the tag of the `ARTrackable` you want it to be moved relative to. `ARTrackedCamera` causes the transform of the Camera's GameObject to be updated at runtime.

## Additional setup.

_The following paragraph applies only to versions 1.1.10 and older. Script execution order is automatically set as of artoolkitX for Unity v1.1.11._
1. Set script execution order/
One additional setting to ensure that `ARController`'s `Update()` method runs before `ARTrackable`'s, is to explicitly set the script execution order of `ARController` to a value below 0. E.g.:
<img width="819" alt="sSetting the script execution order for ARController in the Unity project settings to -100" src="https://user-images.githubusercontent.com/5752887/234725945-83be2226-c650-416d-b764-ab2e5c102556.png">

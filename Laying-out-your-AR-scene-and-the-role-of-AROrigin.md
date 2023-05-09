artoolkitX for Unity has a flexible model of scene layout. While the `ARTrackable` component collects the raw transform between the physical camera and the marker, it is the combination of the `AROrigin`, `ARTrackedObject`, and `ARCamera` components that apply this transform to move game objects and the Unity camera around in the Unity scene.

_artoolkitX also supports a simplified model of scene construction which is suitable for use only with a single marker via the `ARTrackedCamera` component. It does not use the `AROrigin` component. That will be discussed separately later, below._

A simple scene is constructed by placing an `AROrigin` component at the root of the portion of the scene containing our AR content. E.g., as in the "SimpleScene" scene provided with the "Example Scenes" folder:

<img width="1030" alt="Unity Editor screenshot showing scene root with an AROrigin component added to it" src="https://github.com/artoolkitx/arunityx/assets/5752887/16d58f10-f34f-4773-b525-a741cd815527">

`AROrigin` has one parameter configurable in the Unity Editor, "ARTrackable find mode". In the default "Auto all" setting, the first trackable detected will be treated as the origin of the AR coordinate system for the purposes of representing the local pose (position and orientation) of tracked objects and the camera in the scene. If it is lost, and another trackable found, the second trackable will become the origin. This is the most simple and flexible behaviour.

`AROrigin` by itself does nothing; it just designates the origin point of the scene and selects a trackable. The actual movement of the Unity camera around in the scene is achieved by attaching an `ARCamera` component to the Unity camera:

<img width="1030" alt="Unity Editor screenshot showing Unity Camera with an ARCamera component added to it" src="https://github.com/artoolkitx/arunityx/assets/5752887/7109df83-9e3f-42b1-96f3-2c2258775114">

Each tracking frame, `ARCamera` updates the pose of the camera to which it is attached so that the spatial relationship between it and the AROrigin matches exactly the relationship between the real-world webcam and marker.

## Locking the origin to a particular trackable.

Usually, which trakable or marker is considered the origin for scene layout purposes is not critical; so long as at least one trackable is in view of the webcam, the desired behaviour is usually to update the virtual camera pose. However, in some circumstances, you might want a particular trackable to be the origin. E.g., you might be using a multi-marker (multiple square markers) as a base, as in this "Magic Lens" example:

<img width="636" height="506" alt="Screen shot of an AR object above a multimarker base pattern" src="https://github.com/artoolkitx/arunityx/assets/5752887/b8001b78-7f25-4f26-b07e-bcf818c980e0">

When you wish only a particular trackable (or any one of a set of particular trackables) to be eligible to become the base marker for the purposes of camera positioning, you can change `AROrigin`'s "Find mode" to "auto by tag", and enter the string tag(s) of one or more `ARTrackable`s which can act as the origin. If more than one is provided, they will be searched for in order (so the second entry in the list will only be used if the first cannot be found, and so on).

Note that when "auto by tag" is selected, and none of the trackables can be seen, then other trackables visible to the webcam will not be updated.

There is a third mode for `AROrigin`'s find mode, "Manual". In this mode, it is up to the user to programmatically set the trackable using methods `AROrigin.AddTrackable(ARTrackable trackable, bool atHeadOfList = false)` some time after `Start()` has been called.

## Using ARTrackedObject to move objects around the scene.

Generally, the main thing you want to use AR tracking for is to move objects around in the scene, not just the camera. To have a game object's movement associated with the pose of an AR trackable, add an `ARTrackedObject` component to it:

<img width="1200" alt="Unity Editor screenshot showing gameobject with an ARTrackedObject component added to it" src="https://github.com/artoolkitx/arunityx/assets/5752887/604075eb-4567-4409-adba-a8f08f3ad4ce">

Note the configuration of the `ARTrackedObject`; it will take its pose from the `ARTrackable` which it finds using the "tag" string (n.b. this "tag" just refers to the field of the same name in `ARTrackable`, and is unrelated to Unity's own gameobject tag system). In this case, this object will be linked to the `ARTrackable` which has the tag "hiro":

<img width="1184" alt="image" src="https://github.com/artoolkitx/arunityx/assets/5752887/4c9bb280-6655-4d8b-aed5-feb2c14dd736">

When there is a single tracked object in the scene, at runtime its pose will be set to 0 relative to the AROrigin. 

## More than one tracked object

The power of the AROrigin/ARCamera/ARTrackedObject combo comes from when there is more than one trackable in the scene. In this case, objects which are not the "base trackable" will have their pose set relative to the base trackable. This makes it simple to calculate their relative pose in the scene.

## An alternative for simple scenes: `ARTrackedCamera`.

For simple scenes involving just a single tracking target, there is an alternative to using the AROrigin/ARCamera/ARTrackedObject combo. In such scenes, you can just attached an `ARTrackedCamera` component to the Unity camera and leave AROrigin and ARTrackedObject out of the scene. In this case, the `ARTrackedCamera` will directly update the pose of the camera relative to the trackable linked by the "tag" parameter.

While this approach is less flexible, it might suit some projects.
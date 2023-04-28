The "2D" tracker allows runtime creation of 2D texured trackables without any pre-processing of the image ahead-of-time. This represents a significant advantage compared to the original NFT (natural feature tracker) trackables from earlier ARToolKit versions.

In arunityX, creation of a 2D trackable at runtime is achieved by placing the desired image into the filesystem on the device, and then passing the path to the image and the real-world image width (in Unity units, usually metres) to a factory method `ARTrackable.Add2D`.

```
void addMyTrackable()
{
    string myImageURL = "https://github.com/artoolkitx/arunityx/raw/master/Documentation/Marker%20images/pinball.jpg";
    float myImageWidth = 0.188f; // 188 mm wide.
    string myImageTrackableTag = "pinball";

    StartCoroutine(DownloadAndAdd2D(myImageURL, myImageWidth, (t) => {
        t.Tag = myImageTrackableTag;
        // Do other things with the trackable:
    });
}

IEnumerator DownloadAndAdd2D(string url, float width, Action<ARTrackable> onSuccess)
{
    string downloadPath = Path.Combine(Application.temporaryCachePath, Path.GetRandomFileName);
    using (www = UnityWebRequest.Get(url))
    {
        www.downloadHandler = new DownloadHandlerFile(downloadPath);
        yield return www.SendWebRequest();
        if (www.result == UnityWebRequest.Result.Success)
        {
            // Attaches the ARTrackable component to the same GameObject as the ARController instance.
            ARTrackable t = ARTrackable.Add2D(downloadPath, width);
            onSuccess(t);
        }
    }
}
```

Once the `ARTrackable` has been added, a typical use case is to link it to the pose of an object in the scene. In the example below, it is assumed that the scene already contains an `AROrigin` component attached to the root of our scene, and an `ARCamera` somewhere in the scene. We then locate the root of our AR scene by finding the `AROrigin` component, create a new `GameObject` under it and add an `ARTrackedObject` component to it, and finally link its pose (the position and orientation) to our `ARTrackable` by setting the `Tag` field on the `ARTrackedObject` to the same value we set on the `ARTrackable` above. This code fits below "Do other things with the trackable" above:
```
// Do other things with the trackable:
AROrigin root = FindObjectOfType<AROrigin>();
GameObject go = new GameObject("myTrackedObject");
// Place the object in the scene. No need to set position, rotation, or and scale
// as those will be set by ARTrackedObject.
go.transform.parent = root.transform;
ARTrackedObject to = go.AddComponent<ARTrackedObject>();
to.Tag = myImageTrackableTag;
```
The "2D" tracker allows runtime creation of 2D texured trackables without any pre-processing of the image ahead-of-time. This represents a significant advantage compared to the original NFT (natural feature tracker) trackables from earlier ARToolKit versions.

In arunityX, creation of a 2D trackable at runtime is achieved by placing the desired image into the filesystem on the device, and then passing the path to the image and the real-world image width (in Unity units, usually metres) to a factory method in ARTrackable, `Add2D`.

```
string myImageURL = "https://github.com/artoolkitx/arunityx/raw/master/Documentation/Marker%20images/pinball.jpg";
float myImageWidth = 0.188f; // 188 mm wide.
string myImageTag = "pinball";

StartCoroutine(DownloadAndAdd2D(myImageURL, myImageWidth, (t) => {
    t.Tag = myImageTag;
    // Do other things with the trackable.
});

IEnumerator DownloadAndAdd2D(string url, float width, string trackableTag, Action<ARTrackable> onSuccess)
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
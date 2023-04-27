1. Import the Unity package
<img width="426" alt="Selecting Unity's import custom package menu item" src="https://user-images.githubusercontent.com/5752887/234726384-10ca07bc-5362-4511-b964-248b768937cc.png">
<img width="529" alt="Select the downloaded arunityX.unitypackage" src="https://user-images.githubusercontent.com/5752887/234728459-e4f1eb02-b471-40b2-81d7-da8a0b5452d7.png">
<img width="826" alt="Choose which parts of the package to import in Unity's dialog" src="https://user-images.githubusercontent.com/5752887/234728580-ecd023a4-0de8-4eef-9ad2-6723196c5ad0.png">


2. Set script execution order/
One additional setting to ensure that `ARController`'s `Update()` method runs before `ARTrackable`'s, is to explicitly set the script execution order of `ARController` to a value below 0. E.g.:
<img width="819" alt="sSetting the script execution order for ARController in the Unity project settings to -100" src="https://user-images.githubusercontent.com/5752887/234725945-83be2226-c650-416d-b764-ab2e5c102556.png">

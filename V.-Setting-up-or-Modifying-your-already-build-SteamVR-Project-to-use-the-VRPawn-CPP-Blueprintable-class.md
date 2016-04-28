1) To create a SteamVR Project from scratch, simply follow the steps outlined in [this guide](https://docs.unrealengine.com/latest/INT/Platforms/SteamVR/QuickStart/2/index.html) from the Unreal Engine docs. **EXCEPT** creating a new Pawn for VR use.


2) Create a new Pawn by going to the **VRPawn** class under **C++ Classes**, right-click and select "**Create Blueprint class from VRPawn**" then follow the on-screen instructions:

![](https://github.com/1runeberg/blobs/blob/master/VR_CPP/2016-04-28%2010_24_28-Start.png)

Then set your VR **GameMode** to use this newly generated **VR_Pawn**.

3) If you already have a project with a VR Pawn that you want to use, the simply open your Pawn, and click on **Class Settings**:

![](https://github.com/1runeberg/blobs/blob/master/VR_CPP/2016-04-28%2010_23_04-VR_Pawn.png)

And in the Details pane, under the class options, change the **Parent Class** to **VRPawn**:

![](https://github.com/1runeberg/blobs/blob/master/VR_CPP/2016-04-28%2010_23_28-VR_Pawn.png)
1) Open the **VR_Pawn** Blueprint class in this demo project (this blueprint class was generated from the VRPawn C++ Class). THe Motion Controllers are nto part of the class only the RootComponent is. That means you need to add the MotionCrollers and their meshes manually. This gives you the flexibility of adding either just one or two motion controllers to your VR Project including using either static meshes or skeletal animated meshes:

![](https://github.com/1runeberg/blobs/blob/master/VR_CPP/2016-04-28%2010_20_55-VR_Pawn.png)

For more info on how to setup Motion Controller Components, you can check out [the instructions](https://docs.unrealengine.com/latest/INT/Platforms/VR/MotionController/index.html) from the UE Docs.

2) Have a look at the sample new VR blueprint functions in action:

![](https://github.com/1runeberg/blobs/blob/master/VR_CPP/2016-04-28%2010_21_42-VR_Pawn.png)

* Key thing is that in the Tick event, you need to execute the UpdateGrabbedObject node (under the new VR category) so that your grabbed objects follow along your controller.

* Grabbing action can be initiated based on the appropriate motion controller event. You can use this nice button mapping guide for the Vive Controller made by redditor [puzzabug](https://www.reddit.com/user/puzzabug) as a reference: [http://imgur.com/jgdRuzt](http://imgur.com/jgdRuzt)
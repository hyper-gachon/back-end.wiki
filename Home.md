Welcome to the back-end wiki!

# HyperGachon
Enjoy a more comfortable school life using AR glasses

# Project
**Gachon University Graduation project**<br/><br/>
![image](https://github.com/hyper-gachon/back-end/assets/52482199/1311a601-7aa4-4aa8-bc67-fa2682c75818)
<br/>Hypergatheon is a project that aims to deliver location-based information more effectively to people through the use of AR glasses.<br/><br/>

![image](https://github.com/hyper-gachon/back-end/assets/72659825/ed8989dd-3cc2-4d41-80e5-e254bcb0d49f)<br/>
XREAL uses NRSDK to develop mixed reality experiences. Using a simple development process and a high-level API, NRSDK offers a set of powerful MR features and enables your XREAL glasses to understand the real world.<br/><br/>

![image](https://github.com/hyper-gachon/back-end/assets/72659825/9511d598-43b2-4322-afc1-fb92179ca6f5)<br/>
### **Features**<br/>
**6DoF Tracking** technology uses the two SLAM cameras located on both sides of the XREAL glasses to identify feature points, tracking how these points move over time. Combining the movement of these points with readings from the glasses’ IMU sensors, NRSDK accurately tracks both the position and orientation of the glasses as it moves through environment. 6DoF tracking also provides developers with real-time mapping constructions and 3D point clouds, giving the applications information on the physical structures of the environment.<br/>

**Plane Detection** enables Xreal glasses to detect flat surfaces (both horizontal and vertical) in the environment, such as a table or a wall. The transformation of the plane is continuously updated. When the glasses move around, the plane can be extended, and multiple planes can merge into one when they overlap.<br/>

**Image Tracking** allows apps to recognize images and build augmented reality experiences around them. By adding additional images to the database, multiple images can be detected in a session, including the customized ones.<br/>

**Hand Tracking** recognizes gestures and tracks joint poses of hands in real-time. Sharing the same coordinate systems with the glasses tracking, joint pose data accurately matches actual joint positions and orientations, allowing interactions with virtual objects in a highly immersive manner.<br/>

**Depth Mesh** utilizes advanced visual algorithms and tracking cameras to generate a 3D representation of the environment. By analyzing the visual data, it calculates the depth and geometry of objects, constructing continuous mesh matching a diverse array of surfaces of the environment. Depth mesh enhances the level of interactions between virtual objects and the real world, providing a significant boost to real-time occlusion rendering and collision detection between virtual and physical contents. As the glasses move, the mesh is dynamically updated, reflecting changes in the environment and offering real-time spatial awareness for applications.<br/>

**Spatial Anchor** provides the ability to create anchors that can be shared across different sessions and devices. These anchors are used to accurately place and maintain virtual objects at physical locations, even if the user relaunches the application.<br/><br/>

The information about the operating environment for this project can be found in **[this link](https://xreal.gitbook.io/nrsdk/nrsdk-fundamentals/quickstart-for-android)**.<br/>
In addition to information about the operating environment, the **[NRSDK](https://xreal.gitbook.io/nrsdk)** also provides guidance on how to utilize the functionalities of the AR glasses offered by XREAL, including example code demonstrations.<br/>
### Example<br/>
![image](https://github.com/hyper-gachon/back-end/assets/72659825/20e58928-eba6-403c-ac1e-e694df79a155)<br/>
![image](https://github.com/hyper-gachon/back-end/assets/72659825/351089d6-f3b7-484a-b7c7-589fb0210bd1)<br/>
**Example Code**<br/><br/>
`//returns true if a Trigger button is currently being pressed`<br/>
`NRInput.GetButton(ControllerButton.TRIGGER);`

`//returns true if a Trigger button was pressed down this frame`<br/>
`NRInput.GetButtonDown(ControllerButton.TRIGGER);`

`//returns true if a Trigger button was released this frame`<br/>
`NRInput.GetButtonUp(ControllerButton.TRIGGER);`

`//Add button down listeners for right controller's trigger button`<br/>
`NRInput.AddDownListener(ControllerHandEnum.Right, ControllerButton.TRIGGER, () => { Debug.Log("do sth"); });`

`//Add pressing listeners for right controller's trigger button`<br/>
`NRInput.AddPressingListener(ControllerHandEnum.Right, ControllerButton.TRIGGER, () => { Debug.Log("do sth"); });`

`//Add button up listeners for right controller's trigger button`<br/>
`NRInput.AddUpListener(ControllerHandEnum.Right, ControllerButton.TRIGGER, () => { Debug.Log("do sth"); })`<br/>

### Other Controller Events

`/// Event invoked whenever a controller device is connected.`<br/>
`public static Action OnControllerConnected;`

`/// Event invoked whenever a controller device is disconnected. `<br/>
`public static Action OnControllerDisconnected;`

`///  Event invoked before controller devices are going to recenter. <`<br/>
`public static Action OnBeforeControllerRecenter;`

`///  Event invoked whenever controller devices are recentering. `<br/>
`internal static Action OnControllerRecentering;`

`///  Event invoked whenever controller devices are recentered. `<br/>
`public static Action OnControllerRecentered;`

`/// Event invoked whenever controller devices states are updated. `<br/>
`public static Action OnControllerStatesUpdated;`<br/>

### Change Controller Behaviour

`//Set interaction method to Gaze`<br/>
`NRInput.RaycastMode = RaycastModeEnum.Gaze;        `

`//Hide Reticle Visual `<br/>
`NRInput.ReticleVisualActive = false;`

`//Hide Laser Visual`<br/>
`NRInput.LaserVisualActive = false;`

`//Hide Controller Model`<br/>
`NRInput.ControllerVisualActive = false;`

`//Disable Controller Vibrationn`<br/>
`NRInput.HapticVibrationEnabled = false;`

`//Trigger Haptic Vabration of 0.1s `<br/>
`NRInput.TriggerHapticVibration(0.1f);`

`//Recenter controller Raycast`<br/>
`NRInput.RecenterController();`<br/>

### Getting Controller Data<br/>

`//Getting available features for current controller, such as magenetometer, remaining battery, haptics, etc.`<br/>
`NRInput.GetControllerAvailableFeature();`

`//Get controller's position. For current XREAL device, this will always return Vector3.Zero`<br/>
`NRInput.GetPosition();`

`//Get controller's rotation`<br/>
`NRInput.GetRotation();`

`//Get controller type: Phone controller or computing unit controller`<br/>
`ControllerType controllerType = NRInput.GetControllerType();`

`//Whether the controller's touch pad is being touched`<br/>
`NRInput.IsTouching();`

`//Getting a Vector2 touch value. Vector2.Zero if not touched`<br/>
`NRInput.GetTouch();`

`//Get controller's gyroscope data`<br/>
`NRInput.GetGyro();`

`//Get controller's accelerometer data`<br/>
`NRInput.GetAccel();`

`//Get controller's magnetometer data`<br/>
`NRInput.GetMag();`

`//Get controller's remaining battery`<br/>
`NRInput.GetControllerBattery();`

`//Getting the dominant hand`<br/>
`ControllerHandEnum domainHand = NRInput.DomainHand;`

`//You could pass in a dominant hand for most of the functions above`<br/>
`NRInput.GetRotation(NRInput.DomainHand);`
        
`//Whether the feature is supported by controller`<br/>
`NRInput.GetControllerAvailableFeature(ControllerAvailableFeature.CONTROLLER_AVAILABLE_FEATURE_POSITION);`<br/>
`NRInput.GetControllerAvailableFeature(ControllerAvailableFeature.CONTROLLER_AVAILABLE_FEATURE_GYRO);`

# Team member
- 오진영: backend, api, GPS setting

- 서한결: crawling, nreal visualizing
- 김주혜: frontend - Advertising Registration Page
- 강은식: nreal, GPS tracking
- 반재현: plan
- 오명석: docs



***

***

***

***

***

# FTC Webcam Controls

## Introduction 

This basic tutorial describes 7 webcam controls available in the FTC SDK.  It includes an example, using 2 of these controls to potentially improve TensorFlow recognition in Freight Frenzy.
# FTC Webcam Controls

## Introduction 

This basic tutorial describes 7 webcam controls available in the FTC SDK.  It includes an example, using 2 of these controls to potentially improve TensorFlow recognition in Freight Frenzy.

Hats off to [rgatkinson](https://github.com/rgatkinson) and [Windwoes](https://github.com/Windwoes) who developed these FTC webcam controls.

## Software Overview

The FTC SDK contains a superinterface called CameraControl, which contains 4 interfaces:
- ExposureControl
- GainControl
- FocusControl
- PtzControl

Similar to Java classes, Java interfaces provide methods and variables.  A webcam can be controlled using methods of these 4 interfaces.

PtzControl allows control of 3 related features: virtual pan, tilt and zoom.  ExposureControl also contains a feature called auto-exposure priority, or AE Priority.  Together there are **7 webcam controls** discussed in this tutorial.

The official documentation is found in the [FTC Javadocs](https://javadoc.io/doc/org.firstinspires.ftc).  Click the link for **RobotCore**, then click the **CameraControl** link in the left column.

<p align="center">[[/images/020-RobotCore.png|RobotCore]]
<br><i><b>FTC RobotCore Javadoc API</b></i><p>

That page provides links to the 4 interfaces listed above.

The methods described here can be used in Android Studio or OnBot Java.  They can also be provided to FTC Blocks programmers by creating myBlocks, covered in a separate [myBlocks tutorial](https://github.com/WestsideRobotics/FTCmyBlocks/wiki).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Exposure Control

Exposure is the amount of light that reaches the webcam sensor.  It is an important part of how bright or dark your image appears.

The FTC interface ExposureControl uses a single value to control exposure.  It's called duration, in units of time that you specify, typically `TimeUnit.MILLISECONDS`.
For example, at a frame rate of 60 frames per second (fps), exposure duration is 1/60 of a second, or 1/60 x 1000 = 16 milliseconds.  This basic tutorial does not address frame rate.
Here are the methods to manage exposure:
- setExposure() has two parameters: duration and time unit
- getExposure() has one parameter: time unit

The webcam may support minimum and maximum allowed values of exposure.  These can be retrieved with:
- getMinExposure(TimeUnit.MILLISECONDS)
- getMaxExposure(TimeUnit.MILLISECONDS)

There are no `set()` methods for min and max exposure; these are hard-coded in the webcam's firmware.  Note that firmware settings may vary among different versions of the same webcam model.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Exposure Control Mode

A webcam may operate in one of various exposure modes.  

Many common FTC webcams offer only some of these modes.  To directly control the exposure, set the webcam to Manual mode.

The SDK supports these values of ExposureControl.Mode:
- AperturePriority 
- Auto 
- ContinuousAuto 
- Manual 
- ShutterPriority 
- Unknown 

Mode is managed with these ExposureControl methods:
- setMode(ExposureControl.Mode._mode_)
- getMode()

Full details, and a few other methods, are described in the [ExposureControl Javadoc](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/7.0.0/org/firstinspires/ftc/robotcore/external/hardware/camera/controls/ExposureControl.html).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Gain Control

Gain is a digital camera setting that controls the amplification of the signal from the webcam sensor.  This amplifies the whole signal, including any associated background noise.

Gain can be managed in coordination with exposure.  Raising exposure and keeping gain low, can provide a bright image and low noise.  On the other hand, longer exposure can cause motion blur, which may affect target tracking performance.  In some cases, reducing exposure duration and increasing gain may provide a sharper image, although with more noise.

The FTC interface GainControl uses a single value to control gain.  It's used for amplification, and thus has no units -- it's just a number of type integer.  Its methods are:
- setGain(int gain)
- getGain()

As with exposure, the webcam may support minimum and maximum allowed values of gain.  These can be retrieved with:
- getMinGain()
- getMaxGain()

There are no `set()` methods for min and max gain; these are hard-coded in the webcam's firmware.  Note that firmware settings may vary among different versions of the same webcam model.

Full details are described in the [GainControl Javadoc](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/7.0.0/org/firstinspires/ftc/robotcore/external/hardware/camera/controls/GainControl.html).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Example 1: Exposure's effect on TFOD recognition

We interrupt this tutorial to demonstrate the two webcam interfaces described so far: ExposureControl and GainControl.

These 2 examples assume you are already using TensorFlow Object Detection (TFOD) in the Freight Frenzy game.  Namely you have a TFOD model and OpMode that are working reasonably well.  The model may have been supplied with the FTC SDK, or created with the [FTC Machine Learning toolchain](https://ftc-ml.firstinspires.org/).

Here we will discuss only the Duck game element.  **Can the exposure and/or gain controls improve the chance of a fast, accurate TFOD detection?**

We first try exposure alone.  Setting gain to zero, we apply TFOD to webcam images at various exposure values.

<p align="center">[[/images/200-Gain0Exp00-to-20.png|Gain 0 Exp 00 to 20]]

<p align="center">[[/images/210-Gain0Exp23-to-40.png|Gain 0 Exp 23 to 40]]

<p align="center">[[/images/220-Gain0Exp45-to-55.png|Gain 0 Exp 45 to 55]]
<p>

**Five fresh readings** were taken at each exposure setting.  Namely the test OpMode was opened (INIT) each time for a new TFOD initialization and webcam image processing.

This chart shows TFOD confidence levels; 'instant' is defined here as recognition within 1 second.

<p align="center">[[/images/250-chart-gain=0.png|Chart - Gain 0]]
<br><i><b>Five readings at each exposure level</b></i><p>

Higher exposure does improve recognition, then performance suddenly drops.  Then at higher levels, this TFOD model begins to "see" a Cube, not a Duck.  Not good!

So, there does seem to be a range of exposure values that gives better results. Note the sharp drop-off at both ends of the range: below 25 and above 40.  In engineering, a **robust** solution can withstand variation.  Using a value in the middle of the improved range, can reduce the effects of unforeseen variation.  But this range varies with ambient lighting conditions, which may be quite different at the tournament venue.

This data is the result of a very particular combination of: webcam model (Logitech C270), distance (12 inches), lookdown angle (30 degrees), TFOD model (FTC SDK 7.0 default), ambient lighting, background, etc.  **Your results will vary, perhaps significantly.**

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Example 2: Gain's effect on TFOD recognition

Now we adjust only gain.  We set Exposure to a fixed value of 15, selected because it was a poor performer in Example 1.  **Can gain help?**

<p align="center">[[/images/300-Exp15Gain000-to-035.png|Exp 15 Gain 000 to 035]]

<p align="center">[[/images/310-Exp15Gain040-to-060.png|Exp 15 Gain 040 to 060]]

<p align="center">[[/images/330-Exp15Gain070-to-100.png|Exp 15 Gain 070 to 100]]
<p>

Five fresh readings were taken at each gain setting.

<p align="center">[[/images/350-chart-exposure=15.png|Chart - Exposure=15]]
<br><i><b>Five readings at each gain level</b></i><p>

Higher gain does improve recognition, then performance declines.  Then at higher levels, this TFOD model begins to "see" a Cube, not a Duck.  The gain effect was similar to the exposure effect.

These two charts suggest that TFOD results are affected by, and can perhaps be optimized by, setting specific values for exposure and gain.  A team should compare this with the default or automatic performance of their robot and webcam, in the full range of expected match conditions.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Example 3: An odd preview

<p align="center">[[/images/400-Duck-in-Dark.png|Duck in Dark]]
<br><i><b>Did TFOD make this recognition?</b></i><p>

How can this be?  Answer: this image was not an 'instant' result.  Exposure was reduced very low, **after** TFOD had recognized the Duck.  TensorFlow (and Vuforia) are very good at **tracking** a currently-identified object (or image) through motion, rotation, partial blockage, and even extreme changes in exposure.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Focus Control

Continuing with other interfaces, the FTC SDK provides methods for webcam focus control.  At a distance called "focus length", a subject's image (light rays) converge from the lens to form a clear image on the webcam sensor.
- setFocusLength(double focusLength) 
-  getFocusLength()

Distance units are not specified here.  They may be millimeters, or they may be undimensioned values within an allowed range.
The webcam may support minimum and maximum allowed values of focus length.  These can be retrieved with:
- getMinFocusLength()
- getMaxFocusLength()

There are no `set()` methods for min and max focus length; these are hard-coded in the webcam's firmware.  Note that firmware settings may vary among different versions of the same webcam model.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Focus Control Mode

A webcam may operate in one of various focus modes.  To directly control the focus length, set the webcam to Fixed mode.

The SDK supports these values of FocusControl.Mode:
- Auto
- ContinuousAuto 
- Fixed 
- Infinity 
- Macro 
- Unknown 

Mode is managed with these FocusControl methods:
- setMode(ExposureControl.Mode._mode_)
- getMode()

Full details are described in the [FocusControl Javadoc](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/7.0.0/org/firstinspires/ftc/robotcore/external/hardware/camera/controls/FocusControl.html).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## PtzControl (Virtual Pan, Tilt, Zoom)

The FTC SDK provides methods for virtual pan (horizontal motion), tilt (vertical motion), and  zoom (enlargement and reduction of image size).  This is **virtual** PTZ since the actions are digitally simulated, within the full original image captured by the webcam.  Pan and tilt are possible only to the extent that zoom has provided extra image space (pixels) in that direction.

### Pan and Tilt

These values are expressed in pixels, the smallest unit of image capture by the webcam sensor.

The webcam accepts pan and tilt as a pair of (x, y) values.  Thus the FTC SDK pan and tilt methods handle these values **only as a pair**, in a special class named PanTiltHolder.  This class has two fields, named pan and tilt, of type integer.

Here's an example to illustrate using the basic methods:
```
PtzControl.PanTiltHolder myHolder;             // declare input holder object
myHolder = new PtzControl.PanTiltHolder();   	
myHolder.pan = 5;			       // assign the pan field
myHolder.tilt = 10;			       // assign the tilt field
setPanTilt(myHolder);			       // command the webcam with (x, y) pair
```

To retrieve values from the webcam:
```
PtzControl.PanTiltHolder newHolder;		// declare output holder object
newHolder = getPanTilt();			// retrieve (x, y) pair from webcam
int currentPanValue = newHolder.pan;		// access the pan value
int currentTiltValue = newHolder.tilt;		// access the tilt value
```

The webcam may support minimum and maximum allowed pan/tilt paired values.  These can be retrieved as follows:
- `minPanTiltHolder = getMinPanTilt();`
- `maxPanTiltHolder = getMaxPanTilt();`

There are no `set()` methods for min and max pan/tilt values; these are hard-coded in the webcam's firmware.  Note that firmware settings may vary among different versions of the same webcam model.

Full details are described in the [PtzControl Javadoc](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/7.0.0/org/firstinspires/ftc/robotcore/external/hardware/camera/controls/PtzControl.html).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

### Zoom

Virtual zoom is described with a single dimensionless value of type integer.  Similar to the interfaces described above, virtual zoom can be managed with these methods:
- setZoom(int zoom)
- getZoom()
- getMinZoom()
- getMaxZoom()

Full details are described in the [PtzControl Javadoc](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/7.0.0/org/firstinspires/ftc/robotcore/external/hardware/camera/controls/PtzControl.html).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## AE Priority

Auto-Exposure Priority is a setting within the ExposureControl interface.  It's listed here at the end, not likely to be needed in FTC since it it operates in very low lighting.

What does it do?  Imagine that the webcam is operating at its default frame rate, for example 30 frames per second (fps).  _Note that frame rate is not covered in this basic tutorial._

If the webcam's built-in auto-exposure detects that the image is very dark, AE Priority **allows the frame rate to decrease**.  This slowdown, or 'undershoot', allows more light per frame, which can 'brighten' the image.

Its methods are:
 - setAePriority(boolean priority) 
-  getAePriority() 

<p align="center">[[/images/500-AE-Priority.png|AE Priority]]
<br><i><b>Two examples of AE Priority</b></i><p>

Here are two pairs of previews, each with AE Priority off and on.  In both pairs, the ambient light level is very low.

The Exposure=0 recognition here was made before reducing exposure and gain.  When testing 'instant' results, AE Priority could improve the chance of recognition.

Again, this effect is triggered only in very low lighting, not expected in FTC.  If the building loses all power, Duck recognition becomes... less essential.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Evaluating Your Webcam

The firmware of a specific webcam may or may not support certain features described here.  The FTC SDK provides some methods to query the webcam and/or return values that indicate whether a valid response was available.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

### Exposure

Here are two methods to query exposure and a specific exposure mode:

- isExposureSupported() 
- isModeSupported(ExposureControl.Mode._mode_)
	- for _mode_, enter the specific mode name you are testing

For the following methods, a field called `unknownExposure` of type long is returned if exposure unavailable:
- getExposure(TimeUnit.MILLISECONDS)
- getMinExposure(TimeUnit.MILLISECONDS)
- getMaxExposure(TimeUnit.MILLISECONDS)

The methods that set the exposure and mode can also return a Boolean, presumably indicating whether the operation was successful or not.  As optional examples: 
- `wasExposureSet =  setExposure(25);`
- `wasExposureModeSet = setMode(ExposureControl.Mode.Manual)`

Likewise the AE Priority feature can return a Boolean.  For example:
- `wasAEPrioritySet =  setAePriority(true);`

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

### Gain

The method that sets the gain can also return a Boolean indicating whether the operation was successful or not.  As an optional example: 
- `wasGainSet =  setGain(25);`

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

### Focus

Here are two methods to query focus and and a specific focus mode:
- isFocusLengthSupported() 
- isModeSupported(FocusControl.Mode._mode_) 

The following methods return a **negative value** if the requested focus value is unavailable.  For example, the Logitech C270 returns -1.  The Javadoc also mentions a field `unknownFocusLength` of type double.
- getFocusLength()
- getMinFocusLength()
- getMaxFocusLength()

The methods that set the focus length and mode can also return a Boolean, presumably indicating whether the operation was successful or not.  As optional examples: 
- `wasFocusSet =  setFocusLength(25);`
- `wasFocusModeSet = setMode(FocusControl.Mode.Fixed)`

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

### Virtual Pan, Tilt, Zoom (PTZ)

The methods that set the pan/tilt pair and zoom value can also return a Boolean, presumably indicating whether the operation was successful or not.  As optional examples: 
- `wasPanTiltSet =  setPanTilt(myHolder);`
- `wasZoomSet = setZoom(3)`

For PTZ get() methods, some webcams simply **return zero** for unsupported values.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Some Caveats

- the FTC SDK supports webcams conforming to the [UVC standard](https://en.wikipedia.org/wiki/USB_video_device_class)
     - many non-UVC webcams work well in FTC, despite lacking UVC certification
     - some non-UVC webcams can be listed in Configure Robot, but crash the RC app at runtime
- webcams may retain an assigned Exposure Mode or Focus Mode, even if unplugged
     - always verify the current mode
- for a given exposure value, one mode's preview may look very different than another mode's preview
- some webcams accept (`set()`) and confirm (`get()`) a non-supported mode
- Logitech C270 preview becomes lighter up to exposure 655, then rolls over to dark at 656
     - this webcam's Min is 0, Max is 1000.
- Logitech V-UAX16 preview looks normal at exposure = 0, becomes **darker** up to 30-40
- restarting the RC app is sometimes needed after a webcam OpMode crashes
- firmware versions may vary among webcams of the same model number

Lastly, some features here may be implemented or enhanced with the help of an external library such as [OpenCV](https://opencv.org/) or [EasyOpenCV](https://github.com/OpenFTC/EasyOpenCV).  That potential is not covered in this basic tutorial.  A separate tutorial covers the general use of [External Libraries](https://github.com/WestsideRobotics/FTC-Libraries/wiki) in FTC Blocks and OnBot Java.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Sample OpModes

The intent of this tutorial is to describe the available FTC webcam controls, allowing programmers to **develop their own solutions** guided by the FTC API (Javadoc).

The following sample OpModes are linked here for reference only.  These rudimentary OpModes may not apply to your webcam and may not meet your needs in general.

- Adjust exposure, gain and AE Priority: [W_WebcamControls_Exp_Gain_v06.java](https://github.com/WestsideRobotics/FTC-Webcam/blob/main/Examples/W_WebcamControls_Exp_Gain_v06.java)

- Adjust exposure and gain with TFOD (test OpMode for Examples 1, 2, 3): [W_TFOD_WebcamExpGain_v04.java](https://github.com/WestsideRobotics/FTC-Webcam/blob/main/Examples/W_TFOD_WebcamExpGain_v04.java)

- Adjust focus, if supported: [W_WebcamControls_Focus_v03.java](https://github.com/WestsideRobotics/FTC-Webcam/blob/main/Examples/W_WebcamControls_Focus_v03.java)

- Adjust virtual pan, tilt and zoom, if supported: [W_WebcamControls_PTZ_v02.java](https://github.com/WestsideRobotics/FTC-Webcam/blob/main/Examples/W_WebcamControls_PTZ_v02.java)

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Summary

Some webcam controls in the FTC SDK could potentially improve TFOD recognitions.  Exposure and gain values could be pre-programmed in team autonomous OpModes.  It's also possible to manually enter such values before a match begins, based on anticipated lighting, starting position and other game-time factors.

You are encouraged to submit other webcam reports and examples that worked for you.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

=============

<i>Questions, comments and corrections to westsiderobotics@verizon.net</i>

Hats off to [rgatkinson](https://github.com/rgatkinson) and [Windwoes](https://github.com/Windwoes) who developed these FTC webcam controls.

## Software Overview

The FTC SDK contains a superinterface called CameraControl, which contains 4 interfaces:
- ExposureControl
- GainControl
- FocusControl
- PtzControl

Similar to Java classes, Java interfaces provide methods and variables.  A webcam can be controlled using methods of these 4 interfaces.

PtzControl allows control of 3 related features: virtual pan, tilt and zoom.  ExposureControl also contains a feature called auto-exposure priority, or AE Priority.  Together there are **7 webcam controls** discussed in this tutorial.

The official documentation is found in the [FTC Javadocs](https://javadoc.io/doc/org.firstinspires.ftc).  Click the link for **RobotCore**, then click the **CameraControl** link in the left column.

<p align="center">[[/images/020-RobotCore.png|RobotCore]]
<br><i><b>FTC RobotCore Javadoc API</b></i><p>

That page provides links to the 4 interfaces listed above.

The methods described here can be used in Android Studio or OnBot Java.  They can also be provided to FTC Blocks programmers by creating myBlocks, covered in a separate [myBlocks tutorial](https://github.com/WestsideRobotics/FTCmyBlocks/wiki).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Exposure Control

Exposure is the amount of light that reaches the webcam sensor.  It is an important part of how bright or dark your image appears.

The FTC interface ExposureControl uses a single value to control exposure.  It's called duration, in units of time that you specify, typically `TimeUnit.MILLISECONDS`.
- setExposure() has two parameters: duration and time unit
- getExposure() has one parameter: time unit

The webcam may support minimum and maximum allowed values of exposure.  These can be retrieved with:
- getMinExposure(TimeUnit.MILLISECONDS)
- getMaxExposure(TimeUnit.MILLISECONDS)

There are no `set()` methods for min and max exposure; these are hard-coded in the webcam's firmware.  Note that firmware settings may vary among different versions of the same webcam model.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Exposure Control Mode

A webcam may operate in one of various exposure modes.  

Many common FTC webcams offer only some of these modes.  To directly control the exposure, set the webcam to Manual mode.

The SDK supports these values of ExposureControl.Mode:
- AperturePriority 
- Auto 
- ContinuousAuto 
- Manual 
- ShutterPriority 
- Unknown 

Mode is managed with these ExposureControl methods:
- setMode(ExposureControl.Mode._mode_)
- getMode()

Full details, and a few other methods, are described in the [ExposureControl Javadoc](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/7.0.0/org/firstinspires/ftc/robotcore/external/hardware/camera/controls/ExposureControl.html).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Gain Control

Gain is a digital camera setting that controls the amplification of the signal from the webcam sensor.  This amplifies the whole signal, including any associated background noise.

In general, gain should be used only after optimizing the exposure setting, and then only after exposure duration is set to its maximum for a given frame rate.  This basic tutorial does not address frame rate.

The FTC interface GainControl uses a single value to control gain.  It's used for amplification, and thus has no units -- it's just a number of type integer.  Its methods are:
- setGain(int gain)
- getGain()

As with exposure, the webcam may support minimum and maximum allowed values of gain.  These can be retrieved with:
- getMinGain()
- getMaxGain()

There are no `set()` methods for min and max gain; these are hard-coded in the webcam's firmware.  Note that firmware settings may vary among different versions of the same webcam model.

Full details are described in the [GainControl Javadoc](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/7.0.0/org/firstinspires/ftc/robotcore/external/hardware/camera/controls/GainControl.html).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Example 1: Exposure's effect on TFOD recognition

We interrupt this tutorial to demonstrate the two webcam interfaces described so far: ExposureControl and GainControl.

These 2 examples assume you are already using TensorFlow Object Detection (TFOD) in the Freight Frenzy game.  Namely you have a TFOD model and OpMode that are working reasonably well.  The model may have been supplied with the FTC SDK, or created with the FTC Machine Learning toolchain.
https://ftc-ml.firstinspires.org/

Here we will discuss only the Duck game element.  **Can the exposure and/or gain controls improve the chance of a fast, accurate TFOD detection?**

We first try exposure alone.  Setting gain to zero, we apply TFOD to webcam images at various exposure values.

<p align="center">[[/images/200-Gain0Exp00-to-20.png|Gain 0 Exp 00 to 20]]

<p align="center">[[/images/210-Gain0Exp23-to-40.png|Gain 0 Exp 23 to 40]]

<p align="center">[[/images/220-Gain0Exp45-to-55.png|Gain 0 Exp 45 to 55]]
<p>

**Five fresh readings** were taken at each exposure setting.  Namely the test OpMode was opened (INIT) each time for a new TFOD initialization and webcam image processing.

This chart shows TFOD confidence levels; 'instant' is defined here as recognition within 1 second.

<p align="center">[[/images/250-chart-gain=0.png|Chart - Gain 0]]
<br><i><b>Five readings at each exposure level</b></i><p>

Higher exposure does improve recognition, then performance suddenly drops.  Then at higher levels, this TFOD model begins to "see" a Cube, not a Duck.  Not good!

So, there does seem to be a range of exposure values that gives better results. Note the sharp drop-off at both ends of the range: below 25 and above 40.  In engineering, a **robust** solution can withstand variation.  Using a value in the middle of the improved range, should reduce the effects of unforeseen variation during the FTC match.

This data is the result of a very particular combination of: webcam model (Logitech C270), distance (12 inches), lookdown angle (30 degrees), TFOD model (FTC SDK 7.0 default), ambient lighting, background, etc.  **Your results will vary, perhaps significantly.**

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Example 2: Gain's effect on TFOD recognition

Now we adjust only gain.  We set Exposure to a fixed value of 15, selected because it was a poor performer in Example 1.  **Can gain help?**

<p align="center">[[/images/300-Exp15Gain000-to-035.png|Exp 15 Gain 000 to 035]]

<p align="center">[[/images/310-Exp15Gain040-to-060.png|Exp 15 Gain 040 to 060]]

<p align="center">[[/images/330-Exp15Gain070-to-100.png|Exp 15 Gain 070 to 100]]
<p>

Five fresh readings were taken at each gain setting.

<p align="center">[[/images/350-chart-exposure=15.png|Chart - Exposure=15]]
<br><i><b>Five readings at each gain level</b></i><p>

Higher gain does improve recognition, then performance declines.  Then at higher levels, this TFOD model begins to "see" a Cube, not a Duck.  The gain effect was similar to the exposure effect.

These two charts suggest that TFOD results are affected by, and can perhaps be optimized by, setting specific values for exposure and gain.  A team should compare this with the default or automatic performance of their robot and webcam, in the full range of expected match conditions.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Example 3: An odd preview

<p align="center">[[/images/400-Duck-in-Dark.png|Duck in Dark]]
<br><i><b>Did TFOD make this recognition?</b></i><p>

How can this be?  Answer: this image was not an 'instant' result.  Exposure was reduced very low, **after** TFOD had recognized the Duck.  TensorFlow (and Vuforia) are very good at **tracking** a currently-identified object (or image) through motion, rotation, partial blockage, and even extreme changes in exposure.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Focus Control

Continuing with other interfaces, the FTC SDK provides methods for webcam focus control.  At a distance called "focus length", a subject's image (light rays) converge from the lens to form a clear image on the webcam sensor.
- setFocusLength(double focusLength) 
-  getFocusLength()

Distance units are not specified here.  They may be millimeters, or they may be undimensioned values within an allowed range.
The webcam may support minimum and maximum allowed values of focus length.  These can be retrieved with:
- getMinFocusLength()
- getMaxFocusLength()

There are no `set()` methods for min and max focus length; these are hard-coded in the webcam's firmware.  Note that firmware settings may vary among different versions of the same webcam model.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Focus Control Mode

A webcam may operate in one of various focus modes.  To directly control the focus length, set the webcam to Fixed mode.

The SDK supports these values of FocusControl.Mode:
- Auto
- ContinuousAuto 
- Fixed 
- Infinity 
- Macro 
- Unknown 

Mode is managed with these FocusControl methods:
- setMode(ExposureControl.Mode._mode_)
- getMode()

Full details are described in the [FocusControl Javadoc](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/7.0.0/org/firstinspires/ftc/robotcore/external/hardware/camera/controls/FocusControl.html).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## PtzControl (Virtual Pan, Tilt, Zoom)

The FTC SDK provides methods for virtual pan (horizontal motion), tilt (vertical motion), and  zoom (enlargement and reduction of image size).  This is **virtual** PTZ since the actions are digitally simulated, within the full original image captured by the webcam.  Pan and tilt are possible only to the extent that zoom has provided extra image space (pixels) in that direction.

### Pan and Tilt

These values are expressed in pixels, the smallest unit of image capture by the webcam sensor.

The webcam accepts pan and tilt as a pair of (x, y) values.  Thus the FTC SDK pan and tilt methods handle these values **only as a pair**, in a special class named PanTiltHolder.  This class has two fields, named pan and tilt, of type integer.

Here's an example to illustrate using the basic methods:
```
PtzControl.PanTiltHolder myHolder;   	// declare input holder object
myHolder.pan = 5;			// assign the pan field
myHolder.tilt = 10;			// assign the tilt field
setPanTilt(myHolder);			// command the webcam with (x, y) pair
```

To retrieve values from the webcam:
```
PtzControl.PanTiltHolder newHolder;		// declare output holder object
newHolder = getPanTilt(myHolder);		// retrieve (x, y) pair from webcam
int currentPanValue = newHolder.pan;		// access the pan value
int currentTiltValue = newHolder.tilt;		// access the tilt value
```

The webcam may support minimum and maximum allowed pan/tilt paired values.  These can be retrieved as follows:
- `minPanTiltHolder = getMinPanTilt();`
- `maxPanTiltHolder = getMaxPanTilt();`

There are no `set()` methods for min and max pan/tilt values; these are hard-coded in the webcam's firmware.  Note that firmware settings may vary among different versions of the same webcam model.

Full details are described in the [PtzControl Javadoc](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/7.0.0/org/firstinspires/ftc/robotcore/external/hardware/camera/controls/PtzControl.html).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

### Zoom

Virtual zoom is described with a single dimensionless value of type integer.  Similar to the interfaces described above, virtual zoom can be managed with these methods:
- setZoom(int zoom)
- getZoom()
- getMinZoom()
- getMaxZoom()

Full details are described in the [PtzControl Javadoc](https://javadoc.io/static/org.firstinspires.ftc/RobotCore/7.0.0/org/firstinspires/ftc/robotcore/external/hardware/camera/controls/PtzControl.html).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## AE Priority

Auto-Exposure Priority is a setting within the ExposureControl interface.  It's listed here at the end, not likely to be needed in FTC since it it operates in very low lighting.

What does it do?  Imagine that the webcam is operating at its default frame rate, for example 30 frames per second (fps).  _Note that frame rate is not covered in this basic tutorial._

If the webcam's built-in auto-exposure detects that the image is very dark, AE Priority **allows the frame rate to decrease**.  This slowdown, or 'undershoot', allows more light per frame, which can 'brighten' the image.

Its methods are:
 - setAePriority(boolean priority) 
-  getAePriority() 

<p align="center">[[/images/500-AE-Priority.png|AE Priority]]
<br><i><b>Two examples of AE Priority</b></i><p>

Here are two pairs of previews, each with AE Priority off and on.  In both pairs, the ambient light level is very low.

The Exposure=0 recognition here was made before reducing exposure and gain.  When testing 'instant' results, AE Priority could improve the chance of recognition.

Again, this effect is triggered only in very low lighting, not expected in FTC.  If the building loses all power, Duck recognition becomes... less essential.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Evaluating Your Webcam

The firmware of a specific webcam may or may not support certain features described here.  The FTC SDK provides some methods to query the webcam and/or return values that indicate whether a valid response was available.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

### Exposure

Here are two methods to query exposure and a specific exposure mode:

- isExposureSupported() 
- isModeSupported(ExposureControl.Mode._mode_)
	- for _mode_, enter the specific mode name you are testing

For the following methods, a field called `unknownExposure` of type long is returned if exposure unavailable:
- getExposure(TimeUnit.MILLISECONDS)
- getMinExposure(TimeUnit.MILLISECONDS)
- getMaxExposure(TimeUnit.MILLISECONDS)

The methods that set the exposure and mode can also return a Boolean, presumably indicating whether the operation was successful or not.  As optional examples: 
- `wasExposureSet =  setExposure(25);`
- `wasExposureModeSet = setMode(ExposureControl.Mode.Manual)`

Likewise the AE Priority feature can return a Boolean.  For example:
- `wasAEPrioritySet =  setAePriority(true);`

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

### Gain

The method that sets the gain can also return a Boolean indicating whether the operation was successful or not.  As an optional example: 
- `wasGainSet =  setGain(25);`

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

### Focus

Here are two methods to query focus and and a specific focus mode:
- isFocusLengthSupported() 
- isModeSupported(FocusControl.Mode._mode_) 

The following methods return a **negative value** if the requested focus value is unavailable.  For example, the Logitech C270 returns -1.  The Javadoc also mentions a field `unknownFocusLength` of type double.
- getFocusLength()
- getMinFocusLength()
- getMaxFocusLength()

The methods that set the focus length and mode can also return a Boolean, presumably indicating whether the operation was successful or not.  As optional examples: 
- `wasFocusSet =  setFocusLength(25);`
- `wasFocusModeSet = setMode(FocusControl.Mode.Fixed)`

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

### Virtual Pan, Tilt, Zoom (PTZ)

The methods that set the pan/tilt pair and zoom value can also return a Boolean, presumably indicating whether the operation was successful or not.  As optional examples: 
- `wasPanTiltSet =  setPanTilt(myHolder);`
- `wasZoomSet = setZoom(3)`

For PTZ get() methods, some webcams simply **return zero** for unsupported values.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Some Caveats

- the FTC SDK supports webcams conforming to the [UVC standard](https://en.wikipedia.org/wiki/USB_video_device_class)
     - many non-UVC webcams work well in FTC, despite lacking UVC certification
     - some non-UVC webcams can be listed in Configure Robot, but crash the RC app at runtime
- webcams may retain an assigned Exposure Mode or Focus Mode, even if unplugged
     - always verify the current mode
- for a given exposure value, one mode's preview may look very different than another mode's preview
- some webcams accept (`set()`) and confirm (`get()`) a non-supported mode
- Logitech C270 preview becomes lighter up to exposure 655, then rolls over to dark at 656
     - this webcam's Min is 0, Max is 1000.
- Logitech V-UAX16 preview looks normal at exposure = 0, becomes **darker** up to 30-40
- restarting the RC app is sometimes needed after a webcam OpMode crashes
- firmware versions may vary among webcams of the same model number

Lastly, some features here may be implemented or enhanced with the help of an external library such as [OpenCV](https://opencv.org/) or [EasyOpenCV](https://github.com/OpenFTC/EasyOpenCV).  That potential is not covered in this basic tutorial.  A separate tutorial covers the general use of [External Libraries](https://github.com/WestsideRobotics/FTC-Libraries/wiki) in FTC Blocks and OnBot Java.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Sample OpModes

The intent of this tutorial is to describe the available FTC webcam controls, allowing programmers to **develop their own solutions** guided by the FTC API (Javadoc).

The following sample OpModes are linked here for reference only.  These rudimentary OpModes may not apply to your webcam and may not meet your needs in general.

- Adjust exposure, gain and AE Priority: [W_WebcamControls_Exp_Gain_v06.java](https://github.com/WestsideRobotics/FTC-Webcam/blob/main/Examples/W_WebcamControls_Exp_Gain_v06.java)

- Adjust exposure and gain with TFOD (test OpMode for Examples 1, 2, 3): [W_TFOD_WebcamExpGain_v04.java](https://github.com/WestsideRobotics/FTC-Webcam/blob/main/Examples/W_TFOD_WebcamExpGain_v04.java)

- Adjust focus, if supported: [W_WebcamControls_Focus_v03.java](https://github.com/WestsideRobotics/FTC-Webcam/blob/main/Examples/W_WebcamControls_Focus_v03.java)

- Adjust virtual pan, tilt and zoom, if supported: [W_WebcamControls_PTZ_v02.java](https://github.com/WestsideRobotics/FTC-Webcam/blob/main/Examples/W_WebcamControls_PTZ_v02.java)

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

## Summary

Some webcam controls in the FTC SDK could potentially improve TFOD recognitions.  Exposure and gain values could be pre-programmed in team autonomous OpModes.  It's also possible to manually enter such values before a match begins, based on anticipated lighting, starting position and other game-time factors.

You are encouraged to submit other webcam reports and examples that worked for you.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Webcam/wiki#FTC-webcam-controls]]</i><p>

=============

<i>Questions, comments and corrections to westsiderobotics@verizon.net</i>


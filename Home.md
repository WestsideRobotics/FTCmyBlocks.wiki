
# Introduction to myBlocks

This tutorial shows how to make **custom FTC Blocks**, to be used in regular Blocks programs.  These **"myBlocks"** are programmed in Java, with OnBotJava or Android Studio.

<p align="center">[[/images/a0100-introSample.png|sample myBlock, return void]]
<br><i><b>sample myBlock: operate a servo, no value returned</b></i><p>

A myBlock can add advanced capability previously available only to teams using all-Java code.  Or, a single myBlock can serve as a 'super-Function', containing robot instructions that previously needed many regular Blocks.  Now your team's Blocks code can be more powerful, and simpler!

<p align="center">[[/images/a0110-sampleInchesToDrive-circle.png|sample myBlock, return encoder counts]]
<br><i><b>sample myBlock: return encoder target value based on inputs</b></i><p>

Also, myBlocks programming allows some team members to begin learning and using Java, contributing valuable new features.  The other team members can continue learning and working in Blocks, producing the team's official code.  Nobody is held back, or left behind.

Hats off to Google engineer [Liz Looney](https://github.com/lizlooney) for this major development!

### Notes on Java
- This tutorial builds myBlocks with [OnBotJava](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/OnBot-Java-Tutorial), a programming tool running on the RC phone or Control Hub.  Any student already using [Android Studio](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Android-Studio-Tutorial) can easily follow the same programming.
- This tutorial does <u>not</u> teach [Java](https://en.wikipedia.org/wiki/Java_(programming_language)) or OnBotJava (OBJ), beyond the bare minimum needed for basic myBlocks.

# Simple Example: create myGreeting

Start with a simple myBlock that creates a greeting "Hello World" (of course!).

Open a Chrome browser connected via Wi-Fi to a Robot Controller (RC) phone or Control Hub.  Go to the address **http://192.168.49.1:8080** (RC) or **http://192.168.43.1:8080** (CH), and click the **OnBotJava** tab.

> Note: a computer can usually connect to only <u>one</u> Wi-Fi network at a time.  To follow this tutorial while programming, first allow this single web page to load completely, then connect to the RC phone or Control Hub.  If you need internet <u>and</u> FTC programming together, connect an Ethernet cable to an internet router.

Click the large **plus-sign icon** to open a new file; call it **SampleMyBlocks.java**.  Use the default 'teamcode' folder location.  Don't choose a Sample OpMode, and use the default setting 'Not an OpMode'.  Click OK.

<p align="center">[[/images/a0120-Hello-OBJ-circle.png|new myBlocks class]]<p>

<br>In the work area you see a simple/empty Java program.

<p align="center">[[/images/a0130-Hello-OBJ-empty.png|empty myBlocks class]]<p>

Line 1 shows the default storage folder 'teamcode', and Line 4 shows the **class name**, same as the filename.  It's ```public``` so other classes can access it.  Notice the **left curly brace** at Line 4 and **right curly brace** at Line 7.  Place all your code between these curly braces.

The two forward-slash marks **//** indicate a **comment line**, all ignored by the Java software.  Good programmers use lots of comments, to communicate with your FTC teammates and with **your future self**!  You will not remember every little detail of your programs... and will thank yourself later for commenting heavily!

> <i>Programming note: A **class** describes **methods** (actions) and **variables** (properties) that can be used by **objects** (examples or **instances** of the class).  A class called 'dogs' might contain methods 'run' and 'sleep', and variables 'friendliness' and 'appetite'.  Your pets Spot and Rover would be objects or instances of the 'dogs' class.</i>

After the class name, type ```extends BlocksOpModeCompanion```.  This declares your new class as a **subclass** or **child** of a higher **superclass** or **parent**, allowing it to build custom Blocks.  The parent class BlocksOpModeCompanion contains useful tools to be **inherited** by your new subclass.

<p align="center">[[/images/a0140-Hello-OBJ-extends-circle.png|extend class]]<p>

When you enter that line, the OBJ software **automatically** creates an ```import``` statement, making the parent class available.  Convenient!

> <i>Programming note: classes inherited from BlocksOpModeCompanion include OpMode, LinearOpMode, Telemetry, HardwareMap, Gamepad1 and Gamepad2.  All very useful!  Your myBlock method can directly use **objects** or **instances** of these classes without declaring them. Examples follow below.</i>

Inside the curly braces, type new lines as follows:

```java
@ExportToBlocks (
       comment = "Here is a greeting for you.",
       tooltip = "Greet a person or group.",
       parameterLabels = {"Recipient"}
)
```

These are optional labels to appear on your new myBlock; you'll see below.  Even if you don't want to use any of these features, you still need the **annotation** line ```@ExportToBlocks```.

When you typed that annotation, OBJ automatically added the ```import``` statement.

Now you're ready to create the method, namely your first myBlock.  Type the following lines:

```java
public static String myGreeting (String greetingRecipient)  {
       return ("Hello " + Recipient + "!");
}
```

The method's name is ```myGreeting```.  It is a ```public``` method, so it can be used or **called** from other classes.  And it's a ```static``` method, required for all myBlock methods.

The first usage of the word ```String``` indicates the method gives or **returns** one **output** of type String or text.  The second usage is inside the parentheses, indicating the method takes one **input** named ```greetingRecipient```, also of type String.

> <i>Programming note: the method's name and list of parameters (inside the parentheses) is together called the **method signature**.</i>

The method contains only one line of instruction: **three text items are joined to form a single text string**.  The middle text item is the input parameter greetingRecipient, to be entered by the Blocks user.  The longer combined string is returned to the program that called this method.  Namely, the combined string is provided to the Block that uses your new myBlock.

<p align="center">[[/images/a0150-Hello-OBJ-full-arrows.png|complete myBlock class]]<p>

That's it for the Java!  Click the wrench icon to **_Build Everything_** including your new class.  If there are error messages, read carefully and fix any mistakes.  When you see "Build Successful!", your new myBlock is ready to use.

# Simple Example: run myGreeting

In the browser still connected to the RC phone or Control Hub,
- click the **Blocks** tab
- click **Create New OpMode**, name it **Test_myBlocks_v01**
- use the default Sample, called **BasicOpMode**
- click **OK**

<p align="center">[[/images/a0160-Hello-run-create-arrow.png|Create New OpMode]]<p>

You will now see a new menu choice at the bottom, called **Java Classes**.  Open that, to see the class you created, called SampleMyBlocks.  Click that, and drag your new myBlock out to the work area.

<p align="center">[[/images/a0170-Hello-run-menu-arrows.png|myBlock menu]]<p>

<br>This myBlock has one grey input field or **socket**, containing the letter A to indicate a String or text input.  Type the greeting recipient, **World**.

To display the myBlock's String or text output, look under **Utilities** for the **Telemetry** menu.  Drag out the **Telemetry.addData** Block that **displays text** (not numbers). 

In the **```key```** socket, type **A greeting for you**.  At the **```text```** socket, drag and connect your new myBlock.  The myBlock's **text output** will be read and displayed by the **text** version of the Telemetry.addData Block.

<p align="center">[[/images/a0180-Hello-run-telemetry-circle.png|myBlock telemetry]]<p>

<br>Place these Blocks in the **repeat while** (loop) section of your OpMode, before **Telemetry.update**.  Click **Save OpMode**.

<p align="center">[[/images/a0190-Hello-run-OpMode-circle.png|complete myBlock OpMode]]<p>

<br>On the Driver Station or DS phone, select this OpMode called Test_myBlocks_v01, touch **INIT** and the **Start Arrow**.  Look at the Driver Station (DS) screen to see the traditional greeting for new programmers.

<p align="center">[[/images/a0200-Hello-run-screenshot-circle.png|DS screenshot]]<p>

<br>**<i>Congratulations!</i>**  You are now an OnBotJava programmer and myBlocks creator.

> <i>For extra fun: try the **Telemetry.speak** Block, followed by a 1500 millisecond **```.sleep```** Block.  You can learn more about DS spoken telemetry at [this separate tutorial](https://github.com/WestsideRobotics/FTC-DS-Speech/wiki).</i>

<br>

# Annotation Details

The required **annotation** ```@ExportToBlocks``` has optional fields, which may be listed in any order.  These fields allow a myBlock to have a custom comment, tooltip, and parameter labels.

<p align="center">[[/images/0012-BlockWithBenefits_v01.png|myBlock with new features]]<p>

Note: the two tooltips don't both appear at the same time; each appears with a **mouseover** (hovering the mouse cursor over an image or icon). The myBlock tooltip (at left) is custom, the socket tooltip (at right) is auto-generated based on parameter type.

### Comment
- The **comment** text appears in a balloon when the Blocks user clicks the blue question-mark icon.  Tell the user how to use your myBlock.
- Must be entered on a **single line**, with no line breaks.
- The blue icon will appear only if a custom comment is specified.  The Blocks user can add and remove the blue icon, and can edit its text in the (re-sizeable) balloon.

### Tooltip
- The **tooltip** text appears when the Blocks user hovers the mouse cursor over the myBlock.  Every Block has a short tooltip to suggest its purpose.
- Must be entered on a **single line**, with no line breaks.
- If a custom tooltip is not specified, the default tooltip will name the method, its enclosing class, and return type.

### Parameter Labels
- The **parameterLabels** text appears on the myBlock, each next to its grey input **socket**.
- Multiple labels are separated by a comma.  Line breaks may be used between labels.
- For a single parameter, this also works: ```parameterLabels = "sampleParameter"```.

In the Hello World example, you may have noticed that the parameter label **Recipient** was not the same as the Java input parameter name **greetingRecipient**.  They don't need to be the same.  One is for the Blocks user, the other is for the Java programmer.  Just list them in the correct/same order, so their meanings correspond.

In fact you don't need to label every input; a default label will instead show the declared type (e.g. String, boolean, int, double, etc.).  In any case each grey socket will contain a sample of the required type (e.g. A, false, 0), with an appropriate tooltip.

If the number of parameter labels does not match the actual number of Java parameters, **all** custom label will be ignored.  Instead the default labels will be displayed.

A myBlock may have up to 21 parameters... not recommended!  Keep things simple.

Again, the annotation ```@ExportToBlocks``` **must** appear immediately before each myBlock method, even if not using the optional fields.

# Editing a myBlock

If you edit and re-build a myBlock's Java code, you might need to replace that myBlock in the Blocks OpMode.  It depends on whether you change the myBlock's visible or external features: annotation fields, input parameters or returned outputs.

If your Java change <u>does</u> affect external features, its updated myBlock is available only from the Java Classes menu in Blocks.  Any such myBlock **already placed in an OpMode** is obsolete and will generate a Blocks warning; replace it with the new myBlock.  In some cases you may need to re-open the OpMode from the top-level Blocks listing.

If your edit affects only the myBlock's internal processing, it **will update** automatically after "Build Everything".  In that case, it doesn't need to be replaced with a fresh version from the Java Classes menu.  In fact, you don't even need to click Save OpMode in the Blocks screen.  You can simply re-run the OpMode on the Driver Station, without re-selecting it from the list of OpModes.  Just click INIT and Start; the edited myBlock will run.  Really!  This allows very fast testing of minor/internal changes to the myBlock.

In any case, consider adding **versions** to your myBlock names, such as myGreeting_v01.    Copy and paste before editing, to keep all related myBlock methods in the **same Java class**.  In Blocks, all uniquely named versions will be available in the Java Classes menu, under that single class name.

Keep the class name short and generic, such as MyBlocks, SampleMyBlocks, Team8604MyBlocks, DrivingMyBlocks, etc.  It will contain all or many related myBlocks, not just one myBlock per the simple examples above.

In that single class, each myBlock method must appear <u>after</u> its own annotation ```@ExportToBlocks```.  That class may contain other methods that are not myBlocks; omit the annotation before any non-myBlock methods.  Such methods might be used to initialize variables, or might be (shared) submethods called by one or more myBlocks.

This tutorial has covered these basic requirements so far:
- create/store in **org.firstinspires.ftc.teamcode** folder/package
- class **extends BlocksOpModeCompanion**
- each myBlock method needs annotation **@ExportToBlocks**
- method must be **public** and **static** (must not be <i>abstract</i>)
- replace myBlocks after external edits

# Annotation Example: parameter types

This sample myBlock shows more examples of **parameter types**.  Note: these are just 'dummy' parameters, and anyway this myBlock now has a regular Blocks replacement.

<p align="center">[[/images/0160-batteryVoltage_v4.png|battery voltage v4-circle-small]]<p>

Notice that the Java **parameters** ```uno```, ```parola``` and ```verita``` have **myBlock labels** ```One```, ```Word``` and ```Truth```.  They are allowed to be different.

The **comment** field explains this myBlock to the user, who can edit or delete the comment.  Its Java text appears 'rolled over' only for display here; it must be entered as a single line of text.

A myBlock **tooltip** should be brief.

Each socket shows a default value of its parameter type, with a corresponding tooltip.  As shown in the method signature, parameter ```uno``` is Java type ```double``` (a number), ```parola``` is type ```String``` (text), and ```verita``` is type ```boolean``` (true or false).

Again, the four tooltips don't all appear at the same time; each appears with a mouseover.

> Programming tip: In this example, the variable ```batteryVoltage``` is declared and initialized **outside** the method, and thus could be used by other methods in this class.

Here are more notes about **parameter types**:
- If your myBlock method uses a parameter declared as type ```boolean``` or ```java.lang.Boolean```, the myBlock's input socket will accept any Block that returns (supplies) a Boolean value.
- For method parameters declared as ```float```, ```java.lang.Float```, ```double```, or ```java.lang.Double```, the myBlock will accept any input Block that returns a number.
- For method parameters declared as ```byte```, ```java.lang.Byte```, ```short```, ```java.lang.Short```, ```int```, ```java.lang.Integer```, ```long```, or ```java.lang.Long```, the myBlock will accept any input Block that returns a number and will round that value to the nearest whole number.
- If your myBlock method uses a parameter with only **one text character**, you may use (instead of type ```String```) type ```char``` or ```java.lang.Character```.  In that case, the myBlock's input socket will accept any Block that returns text and will use **only the first character** in the text string.

# Hardware Example: control a servo

Here's a very simple example to illustrate how a myBlock can access the robot hardware.  The Blocks user can enter the servo's name as a **parameter** of the myBlock.

<p align="center">[[/images/a0300-wiggle-OBJ-short.png|wiggle servo - Java code]]<p>

> Note: You may copy or download this Java code [here](https://github.com/WestsideRobotics/FTCmyBlocks/blob/main/Examples/SampleMyBlocks_v01.java).

Lines 10-11 must be entered in OBJ as a **single line**, split here for display only.

Line 16 shows this method has 3 inputs and no outputs (keyword **void**).

Line 18 shows how to access **hardwareMap**, the configured devices list provided from BlocksOpModeCompanion.  That single line of Java does this:
- declare (or **instantiate**) a new **object** called myServo, of type (class) Servo
- **get** the properties (methods and variables) of the named servo from hardwareMap
- assign those properties to the new object myServo

Line 20 is a **for loop**, which you can learn about [here](https://www.w3schools.com/java/java_for_loop.asp) or [here](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/for.html).  It runs the specified servo back and forth, using the specified duration and number of cycles.

Lines 21 and 23 show the object myServo using a method ```setPosition()``` from the Servo class.

Lines 22 and 24 show the object linearOpMode using a method ```sleep()``` from the class inherited from BlocksOpModeCompanion.

The Blocks user must enter the exact device name from the **active configuration**.  Hardware device names (motors, servos, sensors) are found in the Configure Robot menu on the RC phone, DS phone or Driver Station.  Or, it might be easier to retype the name from any Blocks drop-down list containing those device types.  For example, a green Servo ```set .Position``` Block will display all configured servo names -- make sure the correct configuration was made active **before** entering the Blocks session.

<p align="center">[[/images/a0310-wiggle-myBlock.png|wiggle servo - myBlock]]<p>

As an alternate, you could 'hard-code' the servo's name directly into the Java method, instead of the Blocks user entering the servo name as a parameter.

PROs of hard-coding:
- myBlock is simpler
- Blocks user doesn't need to know or enter the servo name

CONs of hard-coding:
- you need to know the exact servo name in advance
- if the name ever changes, your myBlock cannot find the servo

> Note: As a programmer, you will constantly face choices like this, with pros and cons.  This is part of **User Interface** (UI) design, a key professional skill and career path.

A longer, fully commented version of this Java program is provided [here](https://github.com/WestsideRobotics/FTCmyBlocks/blob/main/Examples/SampleMyBlocks_v02.java).   It illustrates using 5 of the 6 classes provided by BlocksOpModeCompanion, including telemetry and the gamepads.  This longer example, or the short version above, could be used in an OpMode like this:

<p align="center">[[/images/a0320-wiggle-OpMode.png|wiggle servo - OpMode]]<p>

# Simple Examples

<p align="center">[[/images/0010-Hello-World.png|Hello World]]<p>

***

<p align="center">[[/images/0020-inchesToCounts.png|Inches to Counts]]<p>

<p align="center">[[/images/0022-inchesToCounts-setPosition.png|Inches to Counts - setPosition]]<p>

***

<p align="center">[[/images/0030-sayLocation.png|say Location]]<p>

***

<p align="center">[[/images/0040-wiggleServo-loop.png|wiggle Servo - loop]]<p>

***

<p align="center">[[/images/0045-displayRuntime-loop.png|display Runtime - loop]]<p>

***

<p align="center">[[/images/0050-gamepadTest-loop.png|Gamepad test - loop]]<p>

***

<p align="center">[[/images/0060-largeBlock.png|large Block]]<p>

***

<p align="center">[[/images/0070-smallBlock.png|small Block]]<p>

***

<p align="center">[[/images/0080-stopwatchB-loop.png|stopwatch B - loop]]<p>

***

# Example #3: saySomething

In this (silly) example, the DS phone gives an **audio response** when the robot operator presses the gamepad's A or B button.
<p align="center">[[/images/0200-saySomething_v07.png|saySomething v07]]<p>

Its Java code is [posted here](https://github.com/WestsideRobotics/FTC-myBlocks/blob/master/MyBlocks_v07_testing.java).

> <i>Programming tip: unlike primitive types, Strings must be compared with ```Object.equals()``` rather than ```==```.  That's because a **text** parameter is actually an object or instance of the String class, which has its own methods equivalent to basic Java operators like ```==```, ```>```, ```<```, etc.</i>

Using ```sleep()``` is generally discouraged but popular with new programmers coming to Java from Blocks.  The posted code reflects a poor effort to call ```sleep()``` in a myBlock; the mistake was using the class name ```LinearOpMode``` instead of the automatically passed object name ```linearOpMode```.  Got it working but not simply.  Anyway it's usually better to use [timers](https://github.com/WestsideRobotics/FTC-Timers/wiki).  In this example myBlock, ```sleep()``` was used to make the audio prompt uninterruptible (for 1 of the 4 options).  A later test version v09 gets it right, with simple calls to ```linearOpMode.sleep()```.

Reminder, one or more standalone (void) myBlocks can **call a non-myBlock method** in the same class.  Consider this if you have multiple myBlocks that perform a shared internal process.  This is a good programming practice in general, not specifically related to myBlocks.

Here's an [example](https://github.com/WestsideRobotics/FTC-myBlocks/blob/master/MyBlocks_v08_testing_standalone.java).

ALSO TRUE FOR A MYBLOCK THAT RETURNS A VALUE?

***

# Example #4a: wiggleServo

This myBlock tests ```linearOpMode``` and ```hardwareMap```, namely how to access configured motors, servos, sensors, etc.  Previous example myBlocks had tested <i>telemetry</i> and <i>gamepads</i>.  

<p align="center">[[/images/0210-wiggleServo_v09.png|wiggleServo v09]]<p>

In this simple example ([v09 code is here](https://github.com/WestsideRobotics/FTC-myBlocks/blob/master/MyBlocks_v09_hardwareMap_OBJ.java)), using ```hardwareMap``` requires the Java student developer to already know the **name** of the device in the configuration file.

This v09 example also correctly uses ```linearOpMode.sleep()```.

***

# Example #4b: Wiggle a **specified** Servo

For this myBlock, the Blocks end-user **specifies which Servo** to operate. Unlike the previous Example #4a, this myBlock Java method does **not** have the device name hard-coded.

<p align="center">[[/images/0220-wiggleServo_v10.png|wiggleServo v10]]<p>

# Example: Read/Write File Access

The current version of regular Blocks does not provide **read/write access to an external file**, other than writing entries to the Log file.  File access has been a useful capability available only to Java programmers.  Now it can be done with myBlocks.

This myBlock **writes** a numeric value to a specified filename.
<p align="center">[[/images/0300-writeToFile_v02.png|writeToFile v02]]<p>

This companion myBlock can later **read** that value from the same file.
<p align="center">[[/images/0310-readFromFile_v02.png|readFromFile v02]]<p>

These simple examples ([Java code here](https://github.com/WestsideRobotics/FTC-myBlocks/blob/master/MyBlocks_fileAccess_v02_OBJ.java)) support only a single value per filename.  Better versions would allow multiple values and data types.

The file and its data exist apart from the FTC apps and OpModes.  Write and read actions can happen in **different OpModes**, allowing various scenarios:

- Autonomous passes information to TeleOp.

- A special **set-up OpMode** allows gamepad input to choose an autonomous strategy and adjust key parameters.  The robot could then be idle for a long time, even turned off.  When the match begins, the Autonomous OpMode would read those settings and implement the chosen/adjusted actions.

 - A **dedicated log file** reports key sensor data in a custom format, with optional time-stamps.  For program development and debugging, this could be more efficient than working with the large standard logs or Match Logs.

# Summary

In general, myBlocks now provide access to the full range of Java commands in the FTC **Software Development Kit (SDK)**.  The FTC **Javadoc** reference documentation is available [here](https://first-tech-challenge.github.io/FtcRobotController/).

# Program-wide Benefits

1. The myBlocks shown here were created with OnBotJava, which runs on the RC phone or Control Hub.  Many FTC teams do not have easy access to Android Studio, for reasons including school computers that prevent software installation.

2. By developing and sharing myBlocks, experienced FTC teams could help new teams in a more direct way, beyond simply posting a link to their Java library.  The FTC community might ultimately benefit from a curated repository for tested, well documented myBlocks.  Perhaps the "Blocks Store"?

.

<i>Questions, comments and corrections to westsiderobotics@verizon.net</i>

===================

# Ideas for other useful myBlocks

1. Set one or more program variables from the gamepad.  This can be done with regular Blocks, but a good user interface would require multiple long and complex Functions.

2. Driving actions with multiple sensor controls.  For example, gyro-based steering towards a distance goal (ultrasonic or vision target).  Or Run_To_Position while following a line.  A myBlock can provide Blocks users with controls previously considered too complex.

3. Providing access to third-party libraries such as FTCLib, Road Runner, EasyOpenCV, OpenFTC and many others.

4. Control the LED flashlight on the RC phone.

5. Could telemetry.speak have a myBlock equivalent of ```AndroidTextToSpeech.isSpeaking()```?

6. One of the above examples controls a servo specified by the user.  This could lead to a family of separate myBlocks to interact with 1 device, 2 devices, etc.  Or a generic single myBlock could interact with, say, up to 4 DC motors.  The Java method would process only those DC motors with a filled-in parameter name.

Suggestion: start by programming myBlocks that do what an existing Block can do.  Later, add functions that were not available with regular Blocks.

# Advanced: tips for efficiency

1. Limit the number of method calls. Calling a single myBlock that does 5 tasks uses less overhead than calling 5 myBlocks that each do one task.

2. Limit the number of parameters. If your myBlock needs certain information that won't change during the OpMode, use an **initialize method** that's called once at the start of the OpMode. The initialize method stores that information, to avoid repeatedly passing the same parameter each time the myBlock is called.

# Advanced: classes the hard way

As shown above, the myBlocks Java class can extend the class ```BlocksOpModeCompanion```.  This is very convenient if the Java methods will use any of these objects: ```opMode```, ```linearOpMode```, ```hardwareMap```, ```telemetry```, ```gamepad1``` or ```gamepad2```.  (They probably will!)

If you have a reason to **not use** BlocksOpModeCompanion, any of its 6 included classes can be manually declared, as described here.

There are at least <u>3 ways</u> to access these special types.

1. State each parameter **in the method signature**.  In the worst case, this makes 4 sockets on the myBlock, or 6 sockets if ```gamepad1``` and ```gamepad2``` are added.  That's a physically large block, with pre-filled sockets that seem (to the user) to have no purpose.  See largeBlock example below.

2. Declare the parameters (not ```OpMode``` and ```LinearOpMode```) **outside** the method, assign them inside the method.  This reduces the myBlock to 1 socket.
<p align="center">[[/images/0003-smallerBlock-header.png|smaller Block]]

3. Bring everything **inside** the method.  Still just 1 socket.  See smallBlock example below.
<p align="center">[[/images/0004-smallBlock-header.png|small Block]]<p>

================

# Advanced Example: Skystone Field Navigation with Vuforia

Besides the popular task of locating the Skystone, a broader use of Vuforia is to navigate all over the game field using the 8 perimeter images and 4 Skybridge images.  The FTC sample Op Modes for webcam contain a small bug: **headings originate along the -Y axis instead of +X**.  This deviates from the standard [FTC axis system](https://github.com/FIRST-Tech-Challenge/SkyStone/wiki/Vuforia-for-Blocks#testing-the-op-mode) and the regular (RC camera) Vuforia sample Op Modes. The difference exists for the Java <u>and</u> Blocks versions of the sample Op Modes.

In November 2019 this was reported in an [FTC Forum post](https://ftcforum.firstinspires.org/forum/first-tech-challenge-community-forum-this-is-an-open-forum/teams-helping-teams-programming/76847-question-on-vuforia-navigation), and submitted as an [FTC SDK issue](https://github.com/FIRST-Tech-Challenge/ftc_sdk/issues/1836).

Part of a Java-only solution was later [posted to that Forum thread](https://ftcforum.firstinspires.org/forum/first-tech-challenge-community-forum-this-is-an-open-forum/teams-helping-teams-programming/76847-question-on-vuforia-navigation#post77229).  The posted section of code uses a significantly different transformation method that avoids using a certain (suspected faulty) matrix. That Java code **could not be converted into Blocks**; several key Vuforia-related elements simply didn't exist in Blocks.  I chose this as a "real" exercise to implement the new myBlocks.  Namely, to create a myBlock of the FTC sample Op Mode for webcam, edited with the posted solution to correct the heading error.

I got it running first in Android Studio.  The combined Java code is [posted here](https://github.com/WestsideRobotics/FTC-myBlocks/blob/master/myVuforiaNavWebcamAS_v02.java); simply add that file to the TeamCode folder, insert a Vuforia key, and build the APK.  The myBlock itself doesn't look very exciting:

<p align="center">[[/images/0100-webcamNav-v02.png|webcam navigation]]<p>

When placed in the INIT section of a blank Op Mode, this myBlock initializes Vuforia, enables the Camera Stream, and provides telemetry of the robot's location on the FTC game field (when a target image is visible).  The Z-angle headings correctly originate along the +X axis.

Note: teams wouldn't bother to develop this particular Block, since there's an [easy workaround](https://ftcforum.firstinspires.org/forum/first-tech-challenge-community-forum-this-is-an-open-forum/teams-helping-teams-programming/76847-question-on-vuforia-navigation?p=81343#post81343).  But this exercise demonstrated the potential of FTC myBlocks, to do tasks previously not available with standard Blocks.

1-26-2020 update: Simply copying the Android Studio code into OnBot Java, the Op Mode built cleanly and ran correctly.  No edits needed, except of course the class name to match the Op Mode.  So, providing any team with that Java code as a text file, along with the RC APK, would allow them to enter their Vuforia key, 'Build Everything', and immediately have a working myBlock with correct webcam navigation.

.

<i>Questions, comments and corrections to westsiderobotics@verizon.net</i>

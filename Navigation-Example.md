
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
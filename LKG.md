### Table of contents:
1. [What is The Looking Glass?](#what-is-the-looking-glass?)
1. [Record and publish holograms to Vimeo](#record-and-publish-holograms-to-vimeo)
    1. [Setting everything up](#setting-everything-up)
    1. [Creating a simple scene in Unity](#creating-a-simple-scene-in-unity)
    1. [Capturing and publishing](#capturing-and-publishing)
1. [Submitting the holograms to our curated channel](#submitting-the-holograms-to-our-curated-channel)

## What is The Looking Glass?

![Moose in the Looking Glass](https://i.imgur.com/ZIpy4Dp.gif)

It’s a universal holographic display for 3D creators that allows you to interact with truly 3D worlds, without the need for VR/AR headgear. They have raised $800K+ on Kickstarter.

The Looking Glass is a patent-pending combination of lightfield and volumetric display technologies within a single three-dimensional display system. 45 unique simultaneous views of a virtual scene are captured on a computer at 60 frames per second.

These dozens of views are encoded into a video signal that is sent via HDMI to the Looking Glass®. The Looking Glass optics decode the video signal into a full-color, superstereoscopic three-dimensional scene.

You can [learn more about the Looking Glass on their website](https://lookingglassfactory.com/)

## Record and publish holograms to Vimeo

### Setting everything up

To get started, make sure you have a recent version of Unity installed (we recommend `2018.2.13f1`). You will also need the [latest release of the Vimeo Unity SDK](https://github.com/vimeo/vimeo-unity-sdk/releases/latest) and the [Looking Glass HoloPlay SDK](http://static-files.lookingglassfactory.com.s3.amazonaws.com/HoloPlaySDK/HoloPlay-SDK-0.1.4.unitypackage). To install them simply create an empty Unity project and double-click the two files which would prompt an import panel - import everything from both packages.

If you have a Looking Glass display you are welcome to take a moment and run through this [extra step to set it up](https://blog.lookingglassfactory.com/the-looking-glass-a-setup-guide-1a25d1c7bbd9), if not, don't worry we are still going to create and publish the hologram.

### Creating a simple scene in Unity

For the purposes of this jam, we are going to create a simple scene that records a simple shape from the 3D world into the special quilt video which is published to Vimeo, and everything happens from inside Unity... cool.

Start by adding a `HoloPlay Capture` prefab into your scene. Right-click the hierarchy view and select HoloPlay Capture. 

![Creating HoloPlay Capture from the right-click menu](https://i.imgur.com/eUOJxzh.png)

This prefab is what captures a portion of the 3D world and slices it up to different views. Did we say portion? upon adding it you should see a green box outlined in the unity scene view, everything that happens in the green box will show in the holographic video.

![Looking Glass bounding box in Unity](https://i.imgur.com/SQhxUXQ.png)

Add a simple shape from the `GameObject/3D Object/Cube` menu. Translate and scale it so it fits into the green box. You are now ready to capture and publish your first holographic video.

![Looking Glass bounding box with a cube inside of it](https://i.imgur.com/qiRCHAU.png)

### Capturing and publishing

To start capturing holographic video [you need the latest Vimeo Unity SDK imported into the project](#setting-everything-up). Right-click your hierarchy view and select `Video/Vimeo Recorder`, this will create a new `GameObject` called the `[VimeoRecorder]`.

![How to create a Vimeo Recorder](https://i.imgur.com/OkE5sGH.png)

Once it's created you are going to need an upload token that is tied to your Vimeo account. If you don't have one, don't worry, we made [this app that will generate one quickly](https://authy.vimeo.com/auth/vimeo).

Insert the token you just generated for your account into the Vimeo Recorder interface

[Image of the vimeo recorder interface]

Once you hit the login button, you are good to go. There are currently 2 options for recording holographic video:
1. Using Unity's built-in Media Encoder.
1. Using [AVPro's Movie Capture](http://renderheads.com/product/av-pro-movie-capture/) (we recommend this, but note there are costs included in getting AVPro Movie Capture)

If you are using AVPro Movie Capture, set the encoder to be AVPro in the dropdown menu.

Next, select `Render Texture` from the input drop-down. Upon selecting, you should see a checkbox titled *Capture Looking Glass* for capturing the holographic video output directly from the `HoloPlay Capture` GameObject you created previously. Check this box, and you should be able to record holograms of your 3D scene by simply hitting the Start Recording button on the `Vimeo Recorder` interface. Upon recording the video will automatically be uploaded to Vimeo, you can control the settings directly from the `Vimeo Recorder` interface in Unity.

[Image of the entire interface setup in the right way]

## Submitting the holograms to our curated channel

You created a hologram, recorded it and published it to Vimeo, neat!

**Want your hologram featured on thousands of Looking Glass displays?**

![Looking Glass Picks Vimeo Channel](https://i.imgur.com/GnUOsCw.png)

Easy, all you need to do is head over to our hologram submission form and fill out the Vimeo video link and your email adress. We will review the hologram to make sure it meets our content guidelines and if so, publish it to the [Looking Glass Picks channel](https://vimeo.com/channels/thelookingglass) which will be installed on every Looking Glass that ships.


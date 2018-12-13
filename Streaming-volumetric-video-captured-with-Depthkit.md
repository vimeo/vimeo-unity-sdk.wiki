
### Table of contents:
1. [What is Depthkit?](#depthkit--vimeo)
1. [Installation](#installation)
1. [Capture and upload to Vimeo](#capture-and-upload-to-vimeo)
1. [Stream volumetric video from Vimeo into Unity](#stream-volumetric-video-from-vimeo-into-unity)
    1. [Setting up Unity](#setting-up-your-unity-scene)
    1. [Streaming volumetric video](#streaming-volumetric-video)
1. [Advanced settings](#advanced-settings)
    1. [AVPro Video]()
    1. [Adaptive streaming]()

## Depthkit & Vimeo

![Moose in Unity](https://i.imgur.com/78LKmYw.png)

[Depthkit](https://depthkit.tv) is a next-generation creative toolset for [volumetric filmmaking](https://medium.com/volumetric-filmmaking/the-brief-history-of-volumetric-filmmaking-32b3569c6831). 

This document describes the process of how you can upload your volumetric video, shot with Depthkit to Vimeo and stream it directly into a Unity app.

With Depthkit, you can create vivid experiences for VR, AR, and any immersive media using familiar film and video production workflows. By combining depth with full motion video, Depthkit unlocks the power to bring the real-world into interactive 3D environments.

### Installation

In order to stream volumetric video from Vimeo 🕺  you will need the following:
- [Unity](https://unity3d.com/) (2017 or later. Unity 2018 is strongly recommended)
- [Vimeo Unity SDK](https://github.com/vimeo/vimeo-unity-sdk/releases/latest) (version `0.9.4` or higher)
- [Depthkit Unity SDK](https://docs.depthkit.tv/docs/importing-the-package) (version `0.2.5`)
- [A registered Vimeo Pro or Business account](https://vimeo.com/upgrade)
- (**Optional**) [AVPro Video](http://renderheads.com/product/avpro-video/) (version `1.9.5`)

## Capture and upload to Vimeo
To get started you would need a Depthkit volumetric video and metadata file. Head over to [Depthkit](https://depthkit.tv) to learn more about how to capture or use our sample asset. Once you have that, head over to [Vimeo](https://vimeo.com/upload) and upload your volumetric video.

Open the additional metadata text file produced by Depthkit in any text editor (e.g TextEdit or Notepad) and copy-paste it's content into the Vimeo video description, you can do that while the video is still uploading. Don't forget to hit save.

![Metadata inside the video description](https://i.imgur.com/WODPW1l.png)

## Stream volumetric video from Vimeo into Unity

### Setting up your Unity scene

Start by importing the [Vimeo SDK and the Depthkit Unity Plugin](#installation). Our plugin supports both AVPro and the native Unity video player, so if you want to use AVPro Video (which we recommend) import the AVPro Video package as well. For the purposes of this jam, we are going to create a bare-bones scene that streams a single Depthkit capture from Vimeo into your Unity experience, cool

Create a new Vimeo Player by right-clicking your project and selecting video

![Creating HoloPlay Capture from the right-click menu](https://i.imgur.com/jvOQVqB.png)

In the new `[VimeoPlayer]` GameObject you should see a *Get Token* button which will open up the browser and help you generate a secure Vimeo API token

![Generate an access token](https://i.imgur.com/Qv9o3rG.png)

Insert your new token and sign in to your account. Next up, click the Video Player drop-down menu and select `Depthkit` as the player

![Select Depthkit video player](https://i.imgur.com/2mRSpiY.png)

Right-click your project hierarchy and select `Depthkit/Depthkit Clip`

![Create a new Depthkit Clip GameObject](https://i.imgur.com/55EAZaN.png)

Now attach your new `Depthkit Clip` GameObject to the `[VimeoPlayer]` by dragging it over the Depthkit Clip empty slot or using the file browser

![Attaching your Depthkit Clip to the Vimeo Player](https://i.imgur.com/YE0FY2F.png)

### Streaming volumetric video

We are done setting up! all you need to do now is select the volumetric video you want to stream from the Vimeo Video drop-down and hit play. If everything went according to plan, it should like this

![Moose in Unity](https://i.imgur.com/J3bNZ0E.gif)

## Advanced settings

### Using AVPro Video
If you are interested in using AVPro Video to playback the volumetric video, simply head over to the `Depthkit Clip` GameObject and select `AV Pro Video` as the Video Player. The Vimeo Player will adapt to that selection and playback through AVPro.

![Using AVPro Video](https://i.imgur.com/sYvuyzk.png)

### Adaptive streaming
Adaptive streaming currently works on AVPro for macOS / iOS and Android. To enable adaptive streaming simply head over to the `[VimeoPlayer]` GameObject and in the *Resolution* drop-down menu select `Adaptive`.

![Using adpative streaming](https://i.imgur.com/N8hd73N.png)
---
layout: default
title: Create your first experience
toc: true
permalink: /create-your-first-experience/
order: 4
---

# Create your first experience {#create-your-first-experience}

Let's build a small experience together: a little fox sitting in a forest of sound. Along the way you will learn the basics of bringing models and audio into Unity, which is all you need to start making your own work.

![The fox in the Unity scene](../images/fox-in-scene.webp "The fox in the scene")

<br>

## Find your model

Unity is _not_ a modelling tool, so models are made elsewhere and imported. You don't need to make everything yourself though. There are lots of good places to find 3D models, both free and paid:

- **[Unity Asset Store](https://assetstore.unity.com/)** — models, animations and sounds that import straight into Unity. This is what we use below.
- **[Sketchfab](https://sketchfab.com/)** — a huge library, with many free models under Creative Commons licenses.
- **[CGTrader](https://www.cgtrader.com/)** and **[TurboSquid](https://www.turbosquid.com/)** — large marketplaces with both free and paid models.

For this example we use the free **[Toon Fox](https://assetstore.unity.com/packages/3d/characters/animals/toon-fox-183005)** by Pxltiger. It comes with a set of animations, which we will use later on the [Animations](/animations/) page.

> Always check the license of a model before you use it in a published experience. Assets from the Unity Asset Store come with the [Standard Unity Asset Store EULA](https://unity.com/legal/as-terms), which allows you to use them in your own projects.

<br>

## Import the model into Unity

1. Open the [Toon Fox page](https://assetstore.unity.com/packages/3d/characters/animals/toon-fox-183005) on the Asset Store, log in with your Unity account and press **Add to My Assets**.
2. In Unity, open **Window > Package Management > Package Manager**, select **My Assets** and search for _Toon Fox_. Press **Download**.
![Download the Toon Fox in the Package Manager](../images/fox-package-manager-download.webp "Download in the Package Manager")
3. When the download is done, press **Import**.
![Import the Toon Fox](../images/fox-package-manager-import.webp "Import")
4. A window shows everything in the package. Leave everything ticked and press **Import**.
![The Import Unity Package window](../images/fox-import-dialog.webp "Import Unity Package")
5. The fox now appears in your Project window, in the folder `Fox`. Open `Fox > Prefabs` and drag the **Fox** into the Hierarchy.
![Drag the Fox prefab into the Hierarchy](../images/fox-add-to-hierarchy.webp "Add the fox to the scene")

<br>

### Fix pink materials

If your fox looks bright pink, its material was made for an older type of Unity project. Meadow uses the Universal Render Pipeline (URP), so the material needs to be converted.

![A pink fox](../images/fox-pink.webp "A pink fox")

1. In the Project window, open `Fox > Materials` and select **M_Fox**.
2. In the top menu, choose **Edit > Rendering > Materials > Convert Selected Built-In Materials to Current SRP**, and press **Proceed** in the dialog that follows.
![Convert the material to URP](../images/fox-convert-materials.webp "Convert Selected Built-In Materials")

The fox gets its colours back. You can use the same trick on any older model you import.

<br>

### Remove the demo animation

The fox comes with a demo **Animator Controller** that plays all of its animations one after the other, and makes it run off across the scene. We'll make our own on the [Animations](/animations/) page, so remove it for now:

1. Select the **Fox** in the Hierarchy.
2. In the **Animator** component in the Inspector, click the **Controller** field and press backspace, so it says **None**.

![Remove the controller](../images/fox-remove-controller.webp "Controller set to None")

<br>

## Check the size

Models often arrive in very different sizes. Unity's unit is meters, so a model made in centimeters can turn up a hundred times too big. In AR this matters a lot, as your work will appear at real scale in the world.

1. An easy way to check the size is to compare it with a default cube, which is always 1 × 1 × 1 meter. Right click in the Hierarchy and choose **3D Object > Cube**.
![Create a cube](../images/create-cube.webp "3D Object > Cube")
2. Move the cube next to the fox. Our fox is almost two meters tall, a giant!
![The fox next to a one meter cube](../images/fox-measurement-cube.webp "Measurement cube")
3. Select the **Fox** and find the **Transform** component in the Inspector. Set **Scale** to `0.4` on all three axes. Tip: press the little chain icon to the left of Scale to keep the proportions.
![Set the scale](../images/fox-scale.webp "Scale 0.4")
4. Delete the cube, we don't need it anymore. Select it and press **Cmd + Delete** (**Ctrl + Delete** on Windows).

<br>

## Make a folder for your experience

Keep everything that belongs to your experience in one folder. Later on, this folder is what gets uploaded to Meadow.

1. Right click in an empty area of the Project window and choose **Create > Folder**.
![Create a folder](../images/create-folder.webp "Create > Folder")
2. Give it the name of your experience, for example `MyFirstExperience`.
![Name the folder](../images/name-folder.webp "Name the folder")
3. Double click the folder to open it.

<br>

## Add a sound

Sound is one of the strongest tools you have in AR. A sound placed in space makes a virtual object feel present, even when you look away from it.

Unity works with most common audio formats, like WAV, MP3 and OGG. Unity compresses all audio when the experience is built, so when audio is important, use a lossless format like WAV to avoid compressing it twice.

1. Find a sound you would like to use, and drag it from Finder (or Explorer) into your experience folder.
![Drag a sound into the folder](../images/add-audio-clip.webp "Add an audio clip")
2. Now create an **Audio Source**, a virtual speaker in space. Right click in the Hierarchy and choose **Create Empty**. This creates an empty GameObject: an object with nothing but a position, rotation and scale.
![Create Empty](../images/create-empty.webp "Create Empty")
3. Name it `Forest Sound`, so you can keep track of it.
4. With **Forest Sound** selected, press **Add Component** in the Inspector, search for **Audio Source** and select it.
![Add an Audio Source](../images/add-component.webp "Add Component > Audio Source")
5. In the Audio Source, press the small circle next to **Audio Generator** (this field is called **AudioClip** in older Unity versions).
![The Audio Generator field](../images/assign-audio-clip.webp "Audio Generator")
6. Double click your sound to assign it.
![Select the sound](../images/select-audio-clip.webp "Select the sound")
7. Tick **Loop**, so the sound keeps playing.
8. Drag **Spatial Blend** all the way to **3D**. The sound now comes from a point in space, and gets quieter the further away you are.
9. Under **3D Sound Settings**, set **Max Distance** to `3`. This makes the difference easy to hear when you walk around.

Your Audio Source should now look like this:

![Audio Source settings](../images/audiosource-settings.webp "Audio Source settings")

<br>

## Save your scene

Most things you do in Unity are saved automatically, but **the scene is not**. Save it with **Cmd + S** (**Ctrl + S** on Windows) or **File > Save**. The first time, give it a name and save it in your experience folder.

<br>

---

*Next: [Test your experience](/test-your-experience/) in the Unity editor.*

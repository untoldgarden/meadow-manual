---
layout: default
title: Upload to Meadow
toc: true
permalink: /upload-to-meadow/
order: 6
---

<div style="padding:56.25% 0 0 0;position:relative;margin-bottom:2em;">
    <iframe 
        src="https://player.vimeo.com/video/1027857430?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" 
        style="position:absolute;top:0;left:0;width:100%;height:100%;" 
        frameborder="0" 
        allow="autoplay; fullscreen; picture-in-picture; clipboard-write"
        title="Upload to Meadow"
        allowfullscreen>
    </iframe>
</div>
<script src="https://player.vimeo.com/api/player.js"></script>

<p style="margin-top:-1.5em"><em>This video uses Unity 2023 and Meadow Studio 0.3. Most steps are still the same, but the written guide on this page is the source of truth.</em></p>

# Upload to Meadow {#upload-to-meadow}

To upload your experience to Meadow you will use the Meadow plugin for Unity. If you haven't already, [install Meadow Studio](/install-meadow-studio/) first.

Before you get started with Meadow Studio you need to create an account on Meadow and create an experience.

## Create an account on Meadow 

Meadow is still in a closed beta, so your email need to be whitelisted by us before you can create an account. Contact support to get your email whitelisted.

1. Go to: [https://app.meadow.space/](https://app.meadow.space/).
2. Press **Login** at the top right corner.
![The Meadow homepage](../images/webapp-homepage.webp "Login")
3. Click **Create an account**, and sign up with an email you have access to.
![Sign in](../images/webapp-login.webp "Create an account")

>**<font color="red">Important:</font>** The verification email sometimes ends up in the trash. Certain non-standard email providers and government accounts blocks our verification email, use a standard gmail or outlook address instead. 

>**<font color="red">Important:</font>** Currently it's not possible to use spaces in your name. We are working on fixing this bug, until that's done, use a name without spaces.


## Create your experience on Meadow

1. Press your profile image, and then **Dashboard**.
![The profile menu](../images/dashboard-avatar-menu.webp "Dashboard")
2. Go to **Experiences**, and click **+ New Experience**.
![Experiences](../images/webapp-experiences.webp "New Experience")
3. Give your experience a title, and press **Create**.
![Create Experience](../images/webapp-new-experience.webp "Create Experience")

That's it, your experience now exists. It is private until you publish it, and you can add an image, a description and a location whenever you like. To place it on the map, see [Geospatial](/geospatial/).

<br>

## Upload your experience using Meadow Studio

Now it's time to upload your experience to Meadow. 

<br>

### Log in to Meadow Studio

1. In Unity's top menu bar, choose **Meadow > Meadow Studio**.
![Meadow > Meadow Studio](../images/meadow-menu-studio.webp "Meadow menu")
2. Log in with the email and password you used when you made your Meadow account.
3. You now see all your experiences listed. Press the refresh button if something is not up to date.
![Your experiences in Meadow Studio](../images/studio-experiences.webp "Meadow Studio experiences")

<br>

### Publish to Meadow

1. Click the experience you would like to publish to.
2. In **Experience bundle**, choose the asset bundle you made for your experience folder. [See how to make one here.](/prepare-your-experience/#add-your-files-to-an-asset-bundle)
![Choose the experience bundle](../images/studio-experience-bundle.webp "Experience bundle")
3. (Optional) In **Map marker bundle**, choose the bundle with your map marker. It is published together with the experience. [See Map Marker for how to make one.](/map-marker/)
4. (Optional) Open **Inspect contents** to see which files are in the bundle, and how large it is.
![Inspect contents](../images/studio-inspect-contents.webp "Inspect contents")
5. Under **Platforms**, tick the platforms you want to publish to. Keeping both **iOS** and **Android** ticked has no downside, and lets everyone open your experience.
6. Click <b style="color: #559859;">Publish to Meadow</b>.
![Publish to Meadow](../images/studio-publish.webp "Publish to Meadow")
7. Building takes a while the first time, as Unity has some caching to do. Subsequent uploads usually take around 30 seconds.
8. When it's done, a window shows a QR code and a link to your experience. Scan it with your phone to open the experience straight away.

> This QR code is made for testing, and assumes the Meadow app is already installed. When you share your experience with your audience, use the QR code from the [web dashboard](/qr-code/) instead: it also takes visitors without the app through the app store.

To publish an update later, simply repeat these steps.

> **Important:** Make sure you choose the right bundles. The experience bundle must contain exactly one Meadow Experience, and the map marker bundle must contain no Meadow Experience and no camera. Meadow Studio checks this before it builds, and tells you if something is wrong.

<br>

## Open your experience in the Meadow app

You can also find your experience in the Meadow app, without the QR code: 

1. Open the app on your device. 
2. Press the profile icon in the bottom right corner. 
3. Log into your Meadow account.
4. You will now see the experience listed on your profile. 
5. Press the experience to open it.
6. Press "Enter Experience" to open it in AR.

<br>

## Add cocreators to your experience

You can add collaborators to your experience to work on it together. This is great to be able to share it with team members or clients.

1. When editing an experience in the web app, go to the tab "Permissions."
2. Add the email address of the people you would like to invite to be able to edit the experience. There are two roles for collaborators:
- **Viewer:** Viewers can see the experience but not edit or upload. They need to log in to their Meadow account in the app.
- **Editor:** Editors can upload asset bundles, change texts, images, and place the experience. 
- **Owner:** Owners have full control of the experience, like the person who created it.

![The Permissions tab](../images/webapp-permissions.webp "Permissions")

<br>

## Publish

So, you have tested your experience and it works great! Now it's time to publish it to the world. 

1. Go to the experience in the web app.
2. On the top right, click **Make Public**.
![Make Public](../images/webapp-make-public.webp "Make Public")
3. For an experience to be published it needs to have an image, a description, a short description and a category.

> **Note:** You can make a published experience private again with **Make Private**, unless it is monetised.
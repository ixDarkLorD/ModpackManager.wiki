<h1 align="center"> Welcome to Modpack Manager Wiki Page!
<p align="center"> <img src="https://i.imgur.com/ivZmgtA.png">
<hr>
<p align="center">Modpack Manager has compatibility with the FancyMenu mod! You can use all features with a more customized and styled menu. For more information</p>
<h2 align="center"><a href="https://github.com/ixDarkLorD/ModpackManager/wiki/FancyMenu-Compatibility">FancyMenu Compatibility </a></h2>
<hr>

<h1>Getting Started</h1>

To make the modpack check for updates, you need to make some adjustments in the config file. There are two ways to check for the new updates in your modpack! If the modpack is on Curseforge, It will detect the recent updates automatically. If it is on other websites like Technic or ATLauncher, For now, Unfortunately, there is no way to detect the recent updates automatically on these websites. You have to make some changes to the manifest JSON file every time you upload an update.
<p><em>It's easier than you think. Just by doing these three steps! You will have it all working.</em><p>

<h1>Curseforge</h1>

<p><b> 1. If you haven't already created a project on the Curseforge website, you need to create one and copy the slug from the creating page or the modpack URL. Also, visit your modpack modpack home page, And copy the project id.</b></p>

<p><b>| Project Slug and ID</b></p>
<img align="left" src="https://i.imgur.com/dpHWjhH.png">
<br><br>
<img align="left" src="https://i.imgur.com/50Cy3IK.png">

<br><br><br><br><br><br><br><br>

<p><b>2. Type down all the information you copied in the config file in this directory: ("config/packmger/client-config.toml")</b></p>

<p><b>| Config file</b></p>
<img align="left" src="https://i.imgur.com/EWNGo0Q.png">

<br><br><br><br><br><br><br><br><br>

<p><b>3. Make sure when you upload a new update on Curseforge that the file name contains the upcoming version of the modpack!</b></p>
<p><b>| File name on Curseforge</b></p>
<img align="left" src="https://i.imgur.com/n9VAigg.png">

<br><br><br><br><br><hr><hr>

<h1>Others</h1>

<p><b> 1. You need to assign a unique identifier in the config file in this directory: ("config/packmger/client-config.toml")</b></p>
<p><b>| Identifier</b></p>
<img align="left" src="https://i.imgur.com/JmB2FwE.png">

<br><br>

<p><b> 2. And then copy the JSON content and change the JSON identifier to be equal to the same one in the config file, And then upload it to a text-storage-based site like <a href="https://pastebin.com">Pastebin!</a> Insert the copied content in the New Paste box. You can name it or keep it blank. Press "Create New Paste" to upload it.</b></p>
<p><b>| Modpack Manifest JSON</b></p>

```JSON
{
  "modpack": {
    "identifier": "Example Modpack",
    "version": "v0.0.1"
  }
}
```

<p><b>| Pastebin</b></p>
<img align="left" src="https://i.imgur.com/nOOhfnM.png">
<br><br><br><br><br><br><br><br><br>
<img align="left" src="https://i.imgur.com/BbYkTEc.png">
<br><br><br><br><br><br>

<p><b> 3. Click on the raw box and copy the URL and put it in the config files</b></p>
<p><b>| Website raw button and Config file</b></p>
<img align="left" src="https://i.imgur.com/ekFVHNh.png">
<br><br><br><br><br><br><br>
<img align="left" src="https://i.imgur.com/X9FA2bX.png">
<br><be>
<hr>
<p><b><em>Congrats on completing the instructions!</em></b></p>
<hr>
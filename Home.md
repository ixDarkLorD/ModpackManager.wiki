<h1 align="center"> Welcome to Modpack Manager Wiki Page!
<p align="center"> <img src="https://i.imgur.com/ivZmgtA.png">
<hr>

<h1 align="center">Getting Started</h1>
<p align="center">Modpack Manager has compatibility with the FancyMenu mod! You can use all features with a more customized and styled menu. For more information</p>
<h2 align="center"><a href="https://github.com/ixDarkLorD/ModpackManager/wiki/FancyMenu-Compatibility">FancyMenu Compatibility </a></h2>
<hr>

<h1>Config File</h1>
You can find the config file in this directory: ("config/packmger/client-config.toml")

<h3>| Title</h3>
<p>There are multiple syntaxes you can use to appear in the title:</p>
<ul>
<li><a href="https://github.com/ixDarkLorD/ModpackManager/wiki#-title">${version}</a> = The version of the Modpack that you assigned.</li>
<li><a href="https://github.com/ixDarkLorD/ModpackManager/wiki#-title">${mcversion}</a> = The current version of Minecraft.</li>
<li><a href="https://github.com/ixDarkLorD/ModpackManager/wiki#-title">${gamestate}</a> = For showing the game state: In Loading Screen, Main Menu, Singleplayer, Multiplayer, Realm</li>
</ul>

<h3>| Version</h3>
<p>Here, you can assign the Modpack version! Assign it to any tracking numbers. But I prefer these two schemes:</p>
<ul>
<li><a href="https://github.com/ixDarkLorD/ModpackManager/wiki#-version">v0.0.1</a> = 3 Input tracking number, With the 'V' in the beginning.</li>
<li><a href="https://github.com/ixDarkLorD/ModpackManager/wiki#-version">0.0.1</a> = 3 Input tracking number, Without the 'V' in the beginning.</li>
</ul>

<h3>| Identifier and Project ID or URL</h3>
There are two ways to check for the new updates in your modpack!
<br>
for more information
<br><br><ul>
<li><a href="https://github.com/ixDarkLorD/ModpackManager/wiki#checking-function">Checking Function Section!</a></li>
</ul>

<h3>| Startup Title</h3>
<p>There is a unique title! That will pop up when the game is about to startup. It can be helpful for many things, For welcoming the player or telling them to wait. If it's disabled, It won't appear! The modpack title instead.</p>

<h3>| Gamestate Visibility</h3>
<p>This section is for choosing a specific gamestate to appear. for example:</p>
<ul>
<li><a href="https://github.com/ixDarkLorD/ModpackManager/wiki#-gamestate-visibility">ALL</a> = It will change the gamestate to every screen you visit.</li>
<li><a href="https://github.com/ixDarkLorD/ModpackManager/wiki#-gamestate-visibility">PLAYING_MODE_AND_EXTRA</a> = This option is so that when you enter any mode in the game, It will appear in the title according to it! And It will show you more information when you access such things as Crafting Table.</li>
<li><a href="https://github.com/ixDarkLorD/ModpackManager/wiki#-gamestate-visibility">PLAYING_MODE_AND_PAUSE_SCREEN</a> = What it does is When you start to join the world or pause the game! It will make the gamestate change.</li>
<li><a href="https://github.com/ixDarkLorD/ModpackManager/wiki#-gamestate-visibility">ONLY_PLAYING_MODE</a> = It will only be changed when you start to join the world in Singleplayer, Multiplayer, or Realm.</li>
</ul>

<h3>| Startup Loading Text</h3>
<p>You can change the text for the loading screen gamestate. Whenever you are at the loading screen, it will appear in the title if it's enabled</p>

<h3>| CFU Button(Checking for Updates) Behavior</h3>
<p>When you are on the title screen for the first time after launching the game, it will make the update check button behave according to this value. So If it sets to true, you have to press it once to check for a new update! And vice versa.</p>

<hr><hr><hr>

<h1>Checking Function</h1>
To make the modpack check for updates, you need to make some adjustments in the config file. There are two ways to check for the new updates in your modpack! If the modpack is on Curseforge, It will detect the recent updates automatically. If it is on other websites like Technic or ATLauncher, For now, Unfortunately, there is no way to check the recent updates automatically on these websites. You have to make some changes to the manifest JSON file every time you upload an update.
<br><br>
<li><em>It's easier than you think. Just by doing these three steps! You will have it all working.</em></li>
<hr>

<h3>| Modpack in Curseforge</h3>

<p><b> 1. If you haven't already created a project on the Curseforge website, you need to create one and copy the slug from the creating page or the modpack URL. Also, visit your modpack modpack home page, And copy the project id.</b></p>

<p><b>| Project Slug and ID</b></p>
<img align="left" src="https://i.imgur.com/dpHWjhH.png">
<br><br>
<img align="left" src="https://i.imgur.com/50Cy3IK.png">

<br><br><br><br><br><br><br><br>

<p><b>2. Type down all the information you copied in the config file</b></p>

<p><b>| Config file</b></p>
<img align="left" src="https://i.imgur.com/EWNGo0Q.png">

<br><br><br><br><br><br><br><br><br>

<p><b>3. Make sure when you upload a new update on Curseforge that the file name contains the upcoming version of the modpack!</b></p>
<p><b>| File name on Curseforge</b></p>
<img align="left" src="https://i.imgur.com/n9VAigg.png">

<br><br><br><br><br><hr>

<h3>| Modpack in other Websites</h3>

<p><b> 1. You need to assign a unique identifier in the config file</b></p>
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

<p><b> 3. Click on the raw box and copy the URL, And put it in the config files</b></p>
<p><b>| Website raw button and Config file</b></p>
<img align="left" src="https://i.imgur.com/ekFVHNh.png">
<br><br><br><br><br><br><br>
<img align="left" src="https://i.imgur.com/X9FA2bX.png">
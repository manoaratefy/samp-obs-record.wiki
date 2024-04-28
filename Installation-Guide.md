Here's how to install this mod on a SA-MP installation.

# Requirements
This guide will suppose you already having a SA-MP installation with a working moonloader.

# Mod Installation
Get [latest release](https://github.com/manoaratefy/samp-obs-record/releases) .zip and unpack it inside you moonloader folder.

# OBS configuration
Open your OBS and go to WebSoket settings:

![](https://i.imgur.com/ND3xup0.png)

Enable websocket and authentication, then generate a password:

![](https://i.imgur.com/vkWVhGB.png)

IMPORTANT!!! If you have websocket integration with another app (like with a streamdeck), you'll need to reconfigure them too to put the new password.

Click on *Show Connect Info* to see the new password and copy it into `config\obsrecord.ini` in the mod files. If you have custom port, edit it too.

If you are in a dual PC setup and your OBS and your game is not in the same PC, change the `hostname` on `config\obsrecord.ini` with your streaming PC's IP address (as `127.0.0.1` means "the PC itself").
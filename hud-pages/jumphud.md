# Check [GitHub](github.com/itsmmarc/jumphud) for the latest releases

A Team Fortress 2 HUD packed with features designed for use on Tempus jump servers.

## Installation

1. Download the [latest release](https://github.com/itsmmarc/jumphud/releases/latest)

2. Navigate to your Team Fortress 2 installation. The easiest way is to right click on the game in your Steam library and select `Manage > Browse local files`

3. Unzip the download into `tf/custom`

4. Rename the folder to exactly `jumphud`

5. In the end, the folder structure should look like `Steam/steamapps/common/Team Fortress 2/tf/custom/jumphud/resource/`

6. To use input display, pipe timer, or mirror world, you must rebind your keys with the binds found at the top of TF2's keyboard settings. Check out the [config guide](https://github.com/itsmmarc/jumphud/wiki/config_guide) to see how to update your config to use these.

7. _**\[linux\]** install the fonts located in `resource/scheme/fonts/`_

8. If you experience issues after updating the HUD from a previous version, reset your HUD config by deleting the `jumphud` folder from `tf/cfg/`

## Tempus Map Loading Screen Images Add-On

For loading screen images for every map on Tempus, download [this addon](https://github.com/itsmmarc/jumphud-tempus-map-images)

## Troubleshooting

#### When I click the _X_ button nothing happens.

Add `exec jh_setup` to `tf/cfg/autoexec.cfg` and restart the game. This is usually caused by clashes with another mod using the `valve.rc` file to run commands on startup.

#### _X_ is broken after updating the HUD.

Try deleting the `tf/cfg/jumphud/` folder. This stores your selected customizations and can sometimes break between updates.

_If you run into any other problems, please leave a message in the [Discord](https://discord.gg/s6yJMGecMZ)._

## Features

![Speedos Preview](https://raw.githubusercontent.com/wiki/itsmmarc/jumphud/screenshots/jump/speedospreview.webp)

- Modular design allowing you to declutter or enable elements as you wish

- Fully customizable speedos with dynamic color ranges

- Bar speedos designed to assist in demoman airpogo

- In-game HUD Settings menu with a live preview of your changes

- Spraypaint binds with various colours and sizes, and custom textures for Tempus weapon sprays

- Custom textures for triggers and other tool textures

- Color customization options for rockets, stickybombs, damage indicator, & many other hud elements

- Many useful binds added to TF2's keyboard settings such as ctap, toggle thirdperson, and hold to restart run

- A hotbar on the pause menu for toggling speedos, showing map triggers, managing save locations, and more

## Customization

Swap the HUD into Casual Mode by clicking the logo on the main menu

Click **HUD Settings** in the menu for options for speedos, fonts, crosshairs, shaders, sprays, and more.

Modify the Tempus speedo colour & position in `cfg/#tempus_speedo_config.cfg`

Adjust the highlight ranges of HUD speedo's dynamic colors in `jumphud/materials/speedo/colors/ranges/`

Check out the [config guide](https://github.com/itsmmarc/jumphud/wiki/config_guide) to see what else you can modify to take full advantage of JumpHUD

## Known Issues/Limitations:

Custom tool textures (triggers, toolsblack, & toolswhite) do not work on maps that have packed textures. You can check if the current map packs these textures using `mat_texture_list 1`, finding the texture, and checking its path.  
After leaving a map using packed textures you must click the `Apply Changes` button in HUD Settings to reapply custom tool textures.

Custom tool textures cause errors when packing textures for map in Hammer. You can fix this by temporarily removing jumphud from your custom folder.

Mirror world does not flip the game's audio, damage indicators, or damage numbers.

HUD speedos start to flicker more the longer a map has been running. This is due to limitations with VMT material proxy scripting.

Tempus HUD elements are stubborn and sometimes reset to their natural colour. Turning the Tempus HUD on and off usually fixes this.

_If you run into any other problems, please leave a message in the [Discord](https://discord.gg/s6yJMGecMZ)._

## FAQ

#### How do I queue for casual/MVM?

Click on the JumpHUD logo icon to switch the hud into casual mode, you can switch back by clicking on the TF2 logo.

#### Why isn't the HUD's input display / pipe timer / mirror world working?

For input display, pipe timer, and mirror world, you must rebind your keys with the binds found at the top of the settings menu. Check out the [config guide](https://github.com/itsmmarc/jumphud/wiki/config_guide) to see how to update your config to use these.

---

## Credits

[m0rehud](https://github.com/Hypnootize/m0rehud)

[SUthrey & Pear's heighto and horizontal/vertical HUD speedos](https://github.com/bakapear/hudmods)

[Elandi's custom Tempus sprays](https://github.com/Elandi-rj/sprays)

[cuekie's HUD screenspace shaders](https://github.com/cueki/hud-screenspace-shaders)

[200's Seamless Hexagon Force Field textures](https://tf2maps.net/downloads/seamless-hexagon-force-field-textures.2947/)

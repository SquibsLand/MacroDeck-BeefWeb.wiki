Instructions on how to set up the Integration.

These instructions are confirmed to work with release [v0.0.1](https://github.com/SquibsLand/MacroDeck-BeefWeb/releases/tag/v0.0.1).

## Table of Contents


## Requirements 
- Foobar2000 or DeaDBeef
- BeefWeb fb2k-component by hyperblast
- MacroDeck v3.0.0-beta.6 or higher

## Guide

This guide assumes that you already have a Foobar2000 or DeaDBeeF instillation. 

### Beefweb Setup

1. Download the latest version of the Beefweb fb2k-component by hyperblast 
2. Follow the instructions on Beefweb regarding installing for your player: https://github.com/hyperblast/beefweb#how-to-install
3. Restart the application after instilation
4. Go to Preferences, then Beefweb Remote Control (Position may vary depending on player & version. Check under tools as well). Use the following settings:
    - Port: `8880` (You can change this to another port if needed)
    - Allow remote connections: ✓
    - Music Directories: Add all needed directories
    - Require Authentication: X (Authentication is not supported as of v0.0.1. Do not enable or it will break)
5. Navigate to the sub menu within Beefweb Remote Control for Permissions and use the following settings:
    - Changing Playlists: ✓
    - Changing Output Device: - (Not supported in v0.0.1, but enabling will cause no issues)
    - Changing Default Web Interface: - (Only use if you have a need for it)

> [!NOTE]
> If your music player is on a different device than you MacroDeck Host, you may need to enable Access-Control-Allow-Origin, please read the [advanced config](https://github.com/hyperblast/beefweb/blob/master/docs/advanced-config.md) for more info

### Integration Setup

1. Navigate to the Macro Deck Store and download the latest version for `com.squibsland.beefweb`. Or download the latest release from https://github.com/SquibsLand/MacroDeck-BeefWeb/releases, then install manually
2. Follow the setup instructions within the Integration/Plugin menu in MacroDeck


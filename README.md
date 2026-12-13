# MW2 & MW3 Crossplay

Play MW2 or MW3 together on PlayStation 3 and RPCS3. Use **57.129.203.32** as the DNS address for either game.

[PlayStation 3 setup](#playstation-3) · [RPCS3 setup](#rpcs3) · [Troubleshooting](#troubleshooting)

## Before you start

Use the latest title update for your copy of the game.

| Game                                  | Title update |
| ------------------------------------- | ------------ |
| Call of Duty: Modern Warfare 2 (2009)  | 1.14         |
| Call of Duty: Modern Warfare 3 (2011)  | 1.24         |

## PlayStation 3

1. Close the game and open **Settings → Network Settings → Internet Connection Settings**. Select **Custom** and choose your wired network or Wi-Fi.
2. Set the following options.

   | Setting            | Value             |
   | ------------------ | ----------------- |
   | IP Address Setting | Automatic         |
   | DHCP Host Name     | Do Not Set        |
   | DNS Setting        | Manual            |
   | Primary DNS        | **57.129.203.32**  |
   | Secondary DNS      | **Any**         |
   | MTU                | Automatic         |
   | Proxy Server       | Do Not Use        |

   ![PS3 Internet Connection Settings showing the Primary and Secondary DNS fields](https://github.com/user-attachments/assets/f863faaf-2b9b-4c74-85b1-295473741d3d)

3. Save the settings and run **Test Connection**. Sign in to PlayStation Network using your normal account and a [PS3 Device Setup Password](https://www.playstation.com/en-gb/support/account/ps3-ps-vita-device-setup-password/) if prompted.
4. Start MW2 or MW3 and choose **Multiplayer → Play Online**. Pick a playlist or join a friend.

For the complete network menu, see [Sony's PS3 network settings guide](https://manuals.playstation.net/document/en/ps3/current/settings/connectadvance.html).

## RPCS3

1. Close the running game. If you are new to RPCS3, set up the emulator and install your game and its title update first. [RPCS3 Quickstart](https://rpcs3.net/quickstart)
2. In the RPCS3 menu bar, open **Configuration → RPCN → Account**. Use the **Official RPCN Server** and sign in to your RPCN account. If you need an account, choose **Create Account** and follow the verification prompts. Use **Test Account** to verify it.
3. Right-click **MW2 or MW3** in the game list and choose **Create Custom Configuration** or **Change Custom Configuration**. Open the **Network** tab and enter these values.

   | Setting           | Value                      |
   | ----------------- | -------------------------- |
   | Network Status    | Connected                  |
   | PSN Status        | RPCN                       |
   | DNS               | **57.129.203.32**          |
   | IP/Hosts switches | Leave blank for this setup |

   ![RPCS3 Network tab for MW3 showing RPCN, the DNS address, and UPnP enabled](https://github.com/user-attachments/assets/23e2efaa-d83a-429b-bf4b-4fb573906a2e)

4. Save the custom configuration.
5. Launch the game and choose **Multiplayer → Play Online**. 

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| PS3 cannot sign in to PlayStation Network | Run the PS3 connection test. If sign-in fails, temporarily test with **DNS Setting → Automatic** on the same connection and check your [Device Setup Password](https://www.playstation.com/en-gb/support/account/ps3-ps-vita-device-setup-password/). |
| RPCS3 cannot sign in | Run **Test Account** under **Configuration → RPCN → Account**, then check the Network tab in that game's custom configuration. |
| The game cannot reach online multiplayer | Check the title update and DNS address, then fully close and relaunch the game. In RPCS3, clear old IP/Hosts switches for the affected title. |
| You can sign in but find no match | Check that the other player is in the same game and playlist. Try joining a friend or creating a lobby together. Make sure your NAT Type isn't Strict. |
| Your NAT Type is Strict | Make sure that you have UPNP enabled both on RPCS3 and PS3 Network Settings. If the problem still persists restart your router to flush UPNP mappings or consider forwarding port 3074. |

## Restore your previous settings

- **PS3**. Open **Internet Connection Settings** again and set **DNS Setting** to **Automatic**, or re-enter the DNS addresses you used before.
- **RPCS3**. Open the affected game's custom configuration and restore your previous DNS and IP/Hosts settings.

When reporting a problem, include the game, title ID, update version, platform, and exact error code.

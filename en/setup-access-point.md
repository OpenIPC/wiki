# OpenIPC Wiki
[Table of Content](../README.md)

Setup access point (Wi-Fi onboarding)
=====================================

Firmware built with the `openipc-wifi-ap` package (the `S41wlanap` script)
gives a camera with no network yet its own temporary Wi-Fi access point.
On a brand-new, unclaimed camera (no root password, no saved Wi-Fi
credentials) it raises an open access point named `OpenIPC_XXXX`, where
`XXXX` are the last four hex digits of the camera's Wi-Fi MAC address, and
serves the setup page at `http://192.168.42.1`.

The access point is open by default (`wlanappass` can preselect a WPA2
password). It stays up while a client is connected; after 900 seconds
with no client attached it closes for that power-up. Once the camera is
claimed (its root password is set), the open access point gets a short
grace period — about three minutes — and then retires, so finish the
Wi-Fi setup while it is up. If it closes before the camera has joined
your Wi-Fi, power-cycle the camera (without holding reset) to bring it
back for another try. On the next boot after the camera has joined a
Wi-Fi network, the setup access point is not started.

Not every image includes it: an image built without the `openipc-wifi-ap`
package, or a camera that is already claimed and configured, has no setup
access point. Do not hold the reset button while doing this: reset selects
the vendor recovery/upgrade path instead of a normal boot.

## 1. Join the setup access point

Power the camera up normally and wait for `OpenIPC_XXXX` to appear in the
Wi-Fi list of a phone or a laptop. Join it — the default setup access
point has no password.

![Phone asking whether to stay connected to a network without Internet access](../images/setup-ap-stay-connected.png)

Before joining, it is best to switch off mobile data (cellular Internet)
and any VPN on the phone or laptop. The camera's setup access point has
no route to the outside Internet, and some phones refuse to keep or use a
Wi-Fi network without Internet access, or send the browser through mobile
data instead.

The phone will usually warn that the network has **no Internet access**
and may offer to switch back to mobile data. Choose **Stay connected**.
There is no Internet on this network yet — that is normal; the camera is
the only device on it.

The camera runs a DHCP server on this network and hands out addresses
`192.168.42.10`–`192.168.42.50`. If the client does not get an address,
disconnect and reconnect; if you must set one by hand, use any other
address in `192.168.42.0/24`, for example `192.168.42.2/24`.

## 2. Claim the camera

Open `http://192.168.42.1/` in the browser (type `http://` explicitly —
a browser that tries `https://` will just hang) or go straight to
`http://192.168.42.1/setup.html`.

The first screen is the Majestic end-user licence agreement. Read it to
the end and accept it if you agree — acceptance must be given by the
camera's owner in person.

![Setup page: the Majestic EULA](../images/setup-ap-eula.png)

Then choose the camera's root password and submit **Set password and
claim**. The password is used for the WebUI, SSH, RTSP and ONVIF; it must
be at least 8 characters long. A password manager can generate it; keep it.

![Setup page: choosing the root password](../images/setup-ap-claim.png)

The camera is now claimed and the live view opens. Do not be alarmed by
the two banners: **Temporary access point active** and **No default
gateway** are expected here — the camera is still on its own access
point, without a router. The access point will stay for the claim grace
period, so go on to the network settings without a long pause.

## 3. Configure your Wi-Fi

Open **Network settings** (the button in the banner, or from the WebUI
menu). Under **Wi-Fi network (`wlan0`)** enter your home network name and
password — or press **Scan** and pick your network from the list. Leave
**IP address** on **Automatic** unless you have a reason to use a static
address.

![Network settings: the Wi-Fi network fields](../images/setup-ap-network.png)

Save the settings. The page says that the settings are waiting for a
restart; restart the camera as prompted. The camera leaves the setup
access point, joins your Wi-Fi and gets an address from your router's
DHCP server. Find that address in the router's lease table, or use
`openipc.local` / `<hostname>.local` over mDNS, and sign in with the root
password you chose.

If the setup access point disappears before you have saved your Wi-Fi
settings, power-cycle the camera (no reset button) and repeat from step 1
— it comes back until the camera has joined a Wi-Fi network once. A wrong
Wi-Fi password behaves the same way.

## Other ways to set Wi-Fi credentials

- **QR code.** Firmware that includes the QR scanner (`quirc-openipc`)
  package looks for a Wi-Fi QR code after boot: show it an OpenIPC
  generator code or a phone's Wi-Fi share code; see [Wireless
  settings](wireless-settings.md#or-show-the-camera-a-qr-code). Not every
  image carries that package.
- **Shell / U-Boot environment.** On a camera you already have a shell on,
  `fw_setenv wlanssid ...` and `fw_setenv wlanpass ...` set the same
  credentials; see [Wireless settings](wireless-settings.md).

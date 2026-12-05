<h1 align="center">Peeper Beeper</h1>

<p align="center"><i>We like watching stuff that watches stuff.</i></p>

<p align="center"><b>Turn a Hak5 <a href="https://shop.hak5.org/products/pager">WiFi Pineapple Pager</a> into a pocket detector for camera glasses, Bluetooth trackers and surveillance gear.</b><br>
Its Windows app, <b>Peeper Keeper</b>, installs it, updates it and lets you manage it from your PC.</p>

<p align="center"><img src="images/pager-sonar.gif" width="480" alt="The Pager pinging with Sonar and finding glasses and a tracker"></p>

<p align="center"><a href="https://github.com/fmdone23/pager-releases/releases/latest"><b>⬇ Download PeeperKeeper.exe</b></a> · Windows 10 / 11 · no install needed</p>

---

## What it does

- 🕶️ **Spots camera glasses** such as Meta Ray-Ban and Oakley, and other smart glasses, by their Bluetooth signals.
- 📍 **Spots trackers** following you: AirTags and other Find My tags, Tile, Samsung SmartTag and Google Find My tags.
- 📷 **Watches for surveillance gear** such as Flock license-plate cameras, by the Bluetooth names and maker IDs other projects have reported. These haven't been confirmed against a real unit yet.
- 🎯 **Profiles you build:** watch for any mix of glasses, trackers, surveillance gear, drones, watches, vehicles and more, then switch single kinds on or off. Keep several and swap between them on the Pager.
- 🔔 **Tells you plainly:** buzz, beep and lights, what it found and how close it is. One button to dismiss, snooze or go quiet.
- 📡 **Sonar mode** saves battery. The radio sleeps until you ping, then it sweeps and shows what's around.
- 👀 **Watch** shows everything the Pager hears as a radar or a list that never jumps around, and you can teach it new devices.
- 🎵 **Ringtones:** simple beeps, classic tunes and Christmas songs, chosen per kind of alert.
- 🔒 **Stays on your side:** it never connects to the devices it hears, and nothing about them leaves the Pager or your PC.

Bluetooth only, so it can't see devices that don't use Bluetooth, and a device that's switched off is invisible to it.

## Why this exists

The WiFi Pineapple Pager is a great piece of hardware: a pocket-sized Linux computer with a bright screen, buttons, a buzzer, a vibration motor, a battery and good radios. But out of the box it's a **penetration-testing toolkit** for security professionals. Its menus are full of Wi-Fi attack and recon tools, and it runs a whole network stack to support them.

I wanted the opposite: something I could hand to a family member that does **one job, quietly, all day**. Tell me if someone near me is wearing camera glasses or if a tracker is following me. No menus to get lost in, no attack tools one wrong button away, and as much battery as the hardware can give.

So Peeper Beeper turns the Pager into a **single-purpose detector**. It still runs on Hak5's own system underneath, but at power-on it starts the detector instead of Hak5's interface, and it switches off everything a detector doesn't need.

### What gets switched off

**At power-on, these Hak5 and Linux services aren't started:**

| Service | What it does on a stock Pager | Why the detector doesn't need it |
|---|---|---|
| `pineapplepager` | Hak5's Pager interface and the WiFi Pineapple engine behind it | The detector has its own screens |
| `bluetoothd` | Linux's general Bluetooth service, for pairing and connecting | The detector only listens, through Hak5's own Bluetooth scanner |
| `gpsd`, `gpsd-speed` | Reads a plugged-in GPS for wardriving and location logs | No location is recorded |
| `atd`, `cron` | Runs scheduled jobs in the background | Nothing to schedule |
| `autossh` | Keeps outgoing remote-access tunnels open | Nothing should reach out from the Pager |
| `openvpn` | VPN connections | Not needed |
| `sysntpd` | Sets the clock from internet time servers | The Pager isn't online |
| `dnsoverride` | Hak5's DNS redirection | Not needed |

**While the detector runs:**

- **Wi-Fi is off.** The detector unplugs the Wi-Fi drivers from the radios, so no Wi-Fi interface exists at all and the chips can idle. The Pager doesn't broadcast, join or monitor any Wi-Fi network. It's Bluetooth only.
- **No recon logging.** Hak5's Bluetooth scanner normally records everything it hears to a database on the Pager. The detector turns that off: less wear on the storage, less work for the processor, and no long-term log of the people around you.
- **Sonar can put the Bluetooth radio to sleep** between pings, for the longest battery life.
- **SSH (remote login) is the one way in that stays.** It's how Peeper Keeper talks to the Pager over the USB cable. You can switch it off on the Pager under Menu → Advanced → SSH if you'll never plug it into a PC.

**Measured on a Pager** (firmware 2.1.0), the same Pager in each mode:

| | Detector | Hak5's interface |
|---|---|---|
| **Wi-Fi** | None. No Wi-Fi interfaces exist | A Wi-Fi client and two monitoring radios |
| **SSH, port 22** | Open, only reachable over the USB cable | Open |
| **DNS and DHCP, ports 53 and 67** | Over the USB cable only, to give your PC its address | The same |
| **Hak5 web interface, port 1471** | Closed | Open |
| **Internet time (NTP)** | Off | Contacts internet time servers |
| **Background programs** | The detector, Hak5's Bluetooth scanner and Linux basics | Those, plus Hak5's interface, the WiFi Pineapple engine (`pineapd`), the time client and the job scheduler (`atd`) |
| **Recording what's nearby** | Nothing kept | Hak5's recon databases in `/root/recon` keep growing |

The result: about **5 hours** of always-on listening, and longer in Sonar, and a Pager that goes straight from power-on to "All clear".

### Nothing is deleted

Everything above is switched off, not removed. Hak5's system is still there, untouched:

- **Hold the green button while switching on** to start Hak5's interface just this once, or set **Menu → Advanced → Boot into** to Hak5 UI to make it stick.
- **Menu → Advanced → Exit to Hak5 UI** switches over any time. A **Peeper Beeper** entry in Hak5's payloads brings you back.
- If the detector ever crashes three times in a minute, the Pager falls back to Hak5's interface by itself, so it's never stuck.
- **Peeper Keeper's Restore** puts Hak5's official firmware back completely, and uninstalling turns back on exactly the services that were on before.

### "Why not just install a Hak5 payload?"

Good question: there are payloads for the Pager that look for glasses and trackers, from Hak5's payload library and the community (for example [BluePine](https://forums.hak5.org/topic/63473-payloads-bluetooth-device-hunter-detection-scanning-tools-bluepine-suite/) and [Counter-Surveillance-Pager](https://github.com/daTechGuy/Counter-Surveillance-Pager)). They're excellent tools for people who already use a Pager. This project is built for someone who doesn't:

| | A payload in Hak5's interface | This detector |
|---|---|---|
| **Starting it** | Open Hak5's menus and launch it each time | Switch the Pager on. That's it. |
| **Everything else running** | Hak5's interface, Wi-Fi and its services stay on underneath | Switched off, for battery and quiet |
| **Who it's for** | People comfortable with a pentest toolkit | Anyone. Plain words, big alerts, one-button answers |
| **Alerts** | Whatever the payload shows | Buzz, beep and lights, then Dismiss, Snooze or Quiet, with repeats until answered |
| **Afterwards** | Usually a log file | A History of every alert, on the Pager and in the app |
| **Choosing what alerts** | Edit the payload | A switch per kind, and teach it your own devices |
| **Managing it** | SSH and files | A Windows app: settings, live view, ringtones, updates |
| **Updates** | Copy new files by hand | The app checks, downloads a signed update and flashes it for you |

If you want the full Pager toolkit, keep Hak5's interface and use those payloads. If you want a Pager that's only a glasses and tracker detector, that's what this is.

## On the Pager

<table>
<tr>
<td align="center"><img src="images/pager-watch.gif" width="400" alt="The Pager's Watch screen: a half-circle radar with dots for nearby devices, glasses in red and a tracker in orange"><br><b>Watch</b>: a radar of everything it hears</td>
<td align="center"><img src="images/pager-watch-list.png" width="400" alt="The Pager's Watch list: nearby devices by name, each with how close it is"><br>…or a list that keeps its order</td>
</tr>
<tr>
<td align="center"><img src="images/pager-home.png" width="400" alt="The Pager's home screen saying all clear, with a near-to-far line from very close to farther away"><br><b>Home</b>: all clear, from very close to farther away</td>
<td align="center"><img src="images/pager-sonar.png" width="400" alt="The Pager after a Sonar ping: glasses nearby, very close, and a tracker farther away"><br><b>Sonar</b>: what one ping found</td>
</tr>
<tr>
<td align="center" colspan="2"><img src="images/pager-history.png" width="400" alt="The Pager's History screen: a list of glasses alerts by day, with times and how long each was near"><br><b>History</b>: every alert, when, and what you did about it</td>
</tr>
</table>

## Peeper Keeper on your PC

Plug the Pager in and the app shows everything it knows. Changes reach the Pager in a second.

<table>
<tr>
<td><img src="images/app-overview.png" alt="Peeper Keeper's Overview page: a copy of the Pager's screen, mode, alert counts, battery and updates"><br><b>Overview</b>: mode, battery, alerts this week and updates, with a live copy of the Pager's screen</td>
<td><img src="images/app-live.png" alt="Peeper Keeper's Nearby now page: a radar and a list of every Bluetooth device the Pager hears"><br><b>Nearby now</b>: every Bluetooth device the Pager hears, live</td>
</tr>
<tr>
<td><img src="images/app-library.png" alt="Peeper Keeper's What it alerts on page: each kind of device with an on/off switch"><br><b>What it alerts on</b>: every kind it knows, with a switch each. Add your own.</td>
<td><img src="images/app-history.png" alt="Peeper Keeper's History page: alerts by day and time of day, the most seen, and a list of alerts"><br><b>History</b>: calendar, time of day, most seen. Export to a spreadsheet.</td>
</tr>
<tr>
<td><img src="images/app-tones.png" alt="Peeper Keeper's Ringtones page: the tune for glasses and for trackers, and tunes to choose from"><br><b>Ringtones</b>: hear them on your PC, or play them on the Pager</td>
<td><img src="images/app-settings.png" alt="Peeper Keeper's Settings page: how it alerts, repeat, snooze, screen, range and time zone"><br><b>Settings</b>: alert style, repeat, snooze, screen, range, time zone</td>
</tr>
<tr>
<td colspan="2"><img src="images/app-profile.png" alt="Peeper Keeper's New profile panel: a name, and groups to watch for (Glasses, Trackers and Surveillance ticked; watches, audio, phones, vehicles, medical, smart home, drones and computers available), with the kinds it alerts on listed below"><br><b>Profiles</b>: tick any mix of groups, then switch single kinds on or off. A group with nothing in it yet fills up as you teach it devices, by maker, by name or straight from Nearby now.</td>
</tr>
<tr>
<td colspan="2"><img src="images/app-flash.png" alt="Peeper Keeper's Flash &amp; restore page: install or update Peeper Beeper, or restore Hak5's firmware"><br><b>Flash &amp; restore</b>: install or update Peeper Beeper in under a minute, or put Hak5's own firmware back</td>
</tr>
</table>

## Watch from your PC

Leave the Pager plugged in and Peeper Keeper's **Nearby now** page becomes a live radar on your screen. Every Bluetooth device it hears is a dot that drifts nearer and farther as it moves. Glasses are red, trackers orange, everything else grey. Point at a dot to see what it is.

<p align="center"><img src="images/app-radar.gif" width="560" alt="Peeper Keeper's live radar: a sweep turns while dots for nearby Bluetooth devices drift nearer and farther, glasses in red and a tracker in orange"><br>
<sub>Use the Pager as a sensor and your PC as its sonar screen to discover, in real time, what's nearby.</sub></p>

The radar needs the Pager in Listening mode. In Sonar the radio sleeps between pings, so the page offers a **Ping now** button instead.

## Getting started with a new Pager

**You need:** a Hak5 [WiFi Pineapple Pager](https://shop.hak5.org/products/pager), a USB-C cable that carries data (some only charge), and a Windows 10 or 11 PC.

1. **Set up the Pager once with Hak5's setup.** Charge it and switch it on with the power button on top. Follow the steps on its screen. When it asks for a **password**, pick one and write it down. Leave **SSH** switched on (it is by default).
2. **Download [PeeperKeeper.exe](https://github.com/fmdone23/pager-releases/releases/latest)** and run it. Nothing to install. Windows may warn about a new app the first time; choose **More info → Run anyway**.
3. **Plug the Pager into your PC.** Wait for the green dot at the top left of the app. The first time, type the Pager's password. It's only used once, so your Pager trusts your PC from then on, and it isn't saved.
4. **Open Flash & restore and click Flash.** It takes under a minute.
5. **Unplug.** From now on the Pager starts in Peeper Beeper every time it's switched on.

The app's **Guide** page explains every button on the Pager, and the **Tour** shows its screens.

**Changed your mind?** Flash & restore → **Restore** downloads Hak5's official firmware straight from Hak5 and puts the Pager back the way it came.

## Updates

Peeper Keeper checks this page for new versions by itself and shows a green **Update** button when there is one. It replaces itself in a few seconds, then offers to update the Pager too. Updating the Pager keeps its settings, switches and history.

Every update is **signed**. The app only installs one whose signature matches the key built into it, and whose file matches its checksum, so nobody else can push an update to it.

## Privacy

- The Pager only **watches** Bluetooth. It never connects to, pairs with or changes the devices it hears.
- What it hears stays on the Pager, and on your PC while you're using the app. There's no account and nothing is sent anywhere.
- The app goes online only to check this page for updates, to download Hak5's firmware if you ask for a restore, and to download the official Bluetooth maker list if you ask it to.

## Good to know

- Tested on Hak5 Pager firmware **2.1.0**.
- Peeper Beeper only exists because Hak5 made the [WiFi Pineapple Pager](https://shop.hak5.org/products/pager) such an open, hackable little device. Thank you, Hak5.
- Not made by or connected with Hak5. "Hak5" and "WiFi Pineapple" are Hak5's trademarks.
- Detection is a best guess from Bluetooth signals. It can miss devices and can be wrong, so use it as a helpful heads-up, not a guarantee.

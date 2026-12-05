<h1 align="center">BlipScout</h1>

<p align="center"><i>We like watching stuff that watches stuff.</i></p>

<p align="center"><b>Turn a Hak5 <a href="https://shop.hak5.org/products/pager">WiFi Pineapple Pager</a> into a pocket detector for camera glasses, Bluetooth trackers and surveillance gear.</b><br>
Its Windows app installs it, updates it and lets you manage it from your PC.</p>

<p align="center"><img src="images/pager-sonar.gif" width="520" alt="The Pager pinging with Sonar and finding glasses and a tracker"></p>

<p align="center"><a href="https://github.com/fmdone23/pager-releases/releases/latest/download/BlipScout.exe"><b>⬇ Download BlipScout.exe</b></a> · Windows 10 / 11 · no install needed</p>

---

## Quick start

You need a Hak5 [WiFi Pineapple Pager](https://shop.hak5.org/products/pager) and a PC running Windows 10, Windows 11 or Linux.

There are two ways to install it. Steps for both are below.
- **The app** (Windows): installs and updates BlipScout and keeps the Pager's list of Bluetooth makers current, plus a live radar, history, alert switches, profiles and ringtones from your PC. [See what the app does ↓](#blipscout-on-your-pc)
- **The script** (Windows or Linux): installs, updates and removes BlipScout, and shows the Pager's stats. Nothing else. [See what the script does ↓](#without-the-app)

First, set up the Pager with [Hak5's setup guide](https://docs.hak5.org/wifi-pineapple-pager/setup/unboxing-setup). Leave SSH on.

**With the app**

1. Download [BlipScout.exe](https://github.com/fmdone23/pager-releases/releases/latest/download/BlipScout.exe) and run it. If Windows warns, choose **More info → Run anyway**.
2. Plug the Pager into the PC. Enter the Pager's password when the app asks.
3. In **Flash & restore**, click **Flash**.

To go back to stock Hak5: **Flash & restore → Restore**.

**With the script**

1. Plug the Pager into the PC.
2. Start the script:
   - **Windows:** download [blipscout-pager-windows.zip](https://github.com/fmdone23/pager-releases/releases/latest/download/blipscout-pager-windows.zip), extract it and double-click `blipscout.cmd`.
   - **Linux:** download [blipscout-pager-linux.tar.gz](https://github.com/fmdone23/pager-releases/releases/latest/download/blipscout-pager-linux.tar.gz), then run:
     ```sh
     tar xzf blipscout-pager-linux.tar.gz
     ./blipscout-pager/blipscout.sh
     ```
3. Enter the Pager's password the first time.
4. Press **U** to install.

To go back to stock Hak5: press **R**.

## What it does

- 🕶️ **Spots camera glasses** such as Meta Ray-Ban and Oakley, and other smart glasses, by their Bluetooth signals.
- 📍 **Spots trackers** following you: AirTags and other Find My tags, Tile, Samsung SmartTag and Google Find My tags.
- 📷 **Watches for surveillance gear** such as Flock license-plate cameras, by the Bluetooth names and maker IDs other projects have reported. These haven't been confirmed against a real unit yet.
- 🎯 **Profiles you build:** watch for any mix of glasses, trackers, surveillance gear, drones, watches, vehicles and more, then switch single fingerprints on or off. Keep several and swap between them on the Pager.
- 🔔 **Tells you plainly:** buzz, beep and lights, what it found and how close it is. One button to dismiss, snooze or go quiet.
- 📡 **Sonar mode** saves battery. The radio sleeps until you ping, then it sweeps and shows what's around.
- 👀 **Watch** shows everything the Pager hears as a radar or a list that never jumps around, and you can teach it new devices.
- 🎵 **Ringtones:** simple beeps, classic tunes and Christmas songs, chosen per kind of alert.
- 🔒 **Stays on your side:** it never connects to the devices it hears, and nothing about them leaves the Pager or your PC.

Bluetooth only, so it can't see devices that don't use Bluetooth, and a device that's switched off is invisible to it.

## Why BlipScout

- ⚡ **Just switch it on.** It starts at power-on. No menus, nothing to launch.
- 🔋 **Lasts the longest.** Nearly 6 hours in Sonar and about 5 in Listening: up to twice as long as the payloads we tested, with the battery 15 to 18 °C (27 to 32 °F) cooler. [See the runs ↓](#measured-side-by-side-battery-life)
- 📡 **Sends less.** No Wi-Fi at all, and in Sonar the radio has no power between pings. [See what it sends ↓](#on-the-air-what-it-gives-away)
- 🆕 **Keeps up with new makers.** New companies join the official Bluetooth list all the time. The app brings the newest names to the Pager, so it shows a new maker's name instead of a number. [See how ↓](#maker-names)
- ↩️ **Easy to undo.** Hak5's system stays on the Pager, untouched. Going back is one menu option. [See how ↓](#nothing-is-deleted)

More detail, measurements and the other tools side by side: [How it compares ↓](#how-it-compares)

## On the Pager

<table>
<tr>
<td width="58%"><img src="images/pager-home.png" width="440" alt="The Pager's home screen saying all clear, with a near-to-far line from very close to farther away"></td>
<td><b>Home</b><br><br>All clear, or what's near and how close: very close, in the room, or farther away.</td>
</tr>
<tr>
<td width="58%"><img src="images/pager-sonar.png" width="440" alt="The Pager after a Sonar ping: glasses nearby, very close, and a tracker farther away"></td>
<td><b>Sonar</b><br><br>The radio sleeps until you ping. This is what one ping found.</td>
</tr>
<tr>
<td width="58%"><img src="images/pager-watch.gif" width="440" alt="The Pager's Watch screen: a half-circle radar with dots for nearby devices, glasses in red and a tracker in orange"></td>
<td><b>Watch</b><br><br>A radar of every Bluetooth device it hears. Glasses are red, trackers orange.</td>
</tr>
<tr>
<td width="58%"><img src="images/pager-watch-list.png" width="440" alt="The Pager's Watch list: nearby devices by name, each with how close it is"></td>
<td><b>Watch, as a list</b><br><br>Press ◄ ► for a list that keeps its order.</td>
</tr>
<tr>
<td width="58%"><img src="images/pager-history.png" width="440" alt="The Pager's History screen: a list of glasses alerts by day, with times and how long each was near"></td>
<td><b>History</b><br><br>Every alert, when it was, how long it stayed, and what you did about it.</td>
</tr>
</table>

## BlipScout on your PC

Plug the Pager in and the app shows everything it knows.

### Overview

Mode, battery, alerts this week and updates, with a live copy of the Pager's screen. After an update, it lists the new things the Pager can spot.

<p align="center"><img src="images/app-overview.png" width="800" alt="The app's Overview page: a copy of the Pager's screen, mode, alert counts, battery, updates, the last 7 days and the new things it can spot"></p>

### Nearby now

Every Bluetooth device the Pager hears, live. Glasses are red, trackers orange.

<p align="center"><img src="images/app-live.png" width="800" alt="The app's Nearby now page: a radar and a list of every Bluetooth device the Pager hears"></p>

### What it alerts on

Every fingerprint it knows (what it recognises a device by), with a switch each. Add your own by maker or by name, or teach it a device from Nearby now.

<p align="center"><img src="images/app-library.png" width="800" alt="The app's What it alerts on page: each fingerprint with an on/off switch"></p>

### Profiles

Tick any mix of groups, then switch single fingerprints on or off.

<p align="center"><img src="images/app-profile.png" width="380" alt="The app's New profile panel: a name, and groups to watch for, with the fingerprints it alerts on listed below"></p>

### History

Alerts by day and time of day, the most seen, and every alert. Export to a spreadsheet.

<p align="center"><img src="images/app-history.png" width="800" alt="The app's History page: alerts by day and time of day, the most seen, and a list of alerts"></p>

### Ringtones

A tune for glasses and one for trackers. Hear them on your PC, or play them on the Pager.

<p align="center"><img src="images/app-tones.png" width="800" alt="The app's Ringtones page: the tune for glasses and for trackers, and tunes to choose from"></p>

### Settings

How it alerts, repeat, snooze, screen, range and time zone. Changes reach the Pager in a second.

<p align="center"><img src="images/app-settings.png" width="800" alt="The app's Settings page: how it alerts, repeat, snooze, screen, range and time zone"></p>

### Flash & restore

Install or update BlipScout in under a minute, or put Hak5's own firmware back.

<p align="center"><img src="images/app-flash.png" width="800" alt="The app's Flash & restore page: install or update BlipScout, or restore Hak5's firmware"></p>

## Watch from your PC

Leave the Pager plugged in and the app's **Nearby now** page becomes a live radar on your screen. Every Bluetooth device it hears is a dot that drifts nearer and farther as it moves. Glasses are red, trackers orange, everything else grey. Point at a dot to see what it is.

<p align="center"><img src="images/app-radar.gif" width="560" alt="The app's live radar: a sweep turns while dots for nearby Bluetooth devices drift nearer and farther, glasses in red and a tracker in orange"><br>
<sub>Use the Pager as a sensor and your PC as its sonar screen to discover, in real time, what's nearby.</sub></p>

The radar needs the Pager in Listening mode. In Sonar the radio sleeps between pings, so the page offers a **Ping now** button instead.

## Without the app

The script installs, updates and removes BlipScout from Windows or Linux, with no app. Run it with no switch for its menu: versions, the Pager's stats, and a key for each job.

<p align="center"><img src="images/script-menu.png" width="560" alt="The script's menu: versions, the Pager's stats, and keys to update, check, refresh or remove"></p>

Or skip the menu with a switch:

| Switch | Does |
|---|---|
| `--check` | Checks for a newer release |
| `--stats` | Shows the Pager's details |
| `--update` | Installs the newest BlipScout on the Pager |
| `--uninstall` | Switches the Pager back to the Hak5 UI |

Settings, alerts and profiles stay as they are on the Pager. Change them on the Pager, or with the app.

## Updates

The app checks this page for new versions by itself and shows a green **Update** button when there is one. It replaces itself in a few seconds, then offers to update the Pager too. Updating the Pager keeps its settings, switches and history.

Every update is **signed**. The app only installs one whose signature matches the key built into it, and whose file matches its checksum, so nobody else can push an update to it.

### Maker names

The Pager names devices by their maker, from the list of Bluetooth companies in Hak5's firmware. New makers join the official list all the time, so the app can bring the Pager up to date:

1. On the app's **Overview**, under **Updates**, click **Check now**. The app downloads the official list from bluetooth.com and shows how many makers the Pager can't name yet.
2. Click **Copy to Pager**.

The names go on the Pager's SD card. Hak5's own list stays as it is.

## Privacy

- The Pager only **watches** Bluetooth. It never connects to, pairs with or changes the devices it hears.
- What it hears stays on the Pager, and in the copy the app keeps on your PC so it works with the Pager unplugged. There's no account and nothing is sent anywhere.
- The app goes online only to check this page for updates, to download Hak5's firmware if you ask for a restore, and to download the official Bluetooth maker list if you ask it to.

## Why this exists

The WiFi Pineapple Pager is a great piece of hardware: a pocket-sized Linux computer with a bright screen, buttons, a buzzer, a vibration motor, a battery and good radios. But out of the box it's a **penetration-testing toolkit** for security professionals. Its menus are full of Wi-Fi attack and recon tools, and it runs a whole network stack to support them.

I wanted the opposite: something I could hand to a family member that does **one job, quietly, all day**. Tell me if someone near me is wearing camera glasses or if a tracker is following me. No menus to get lost in, no attack tools one wrong button away, and as much battery as the hardware can give.

So BlipScout turns the Pager into a **single-purpose detector**. It still runs on Hak5's own system underneath, but at power-on it starts BlipScout instead of Hak5's interface, and it switches off everything a detector doesn't need.

### What gets switched off

**At power-on, these Hak5 and Linux services aren't started:**

| Service | What it does on a stock Pager | Why BlipScout doesn't need it |
|---|---|---|
| `pineapplepager` | Hak5's Pager interface and the WiFi Pineapple engine behind it | BlipScout has its own screens |
| `bluetoothd` | Linux's general Bluetooth service, for pairing and connecting | BlipScout only listens, through Hak5's own Bluetooth scanner |
| `gpsd`, `gpsd-speed` | Reads a plugged-in GPS for wardriving and location logs | No location is recorded |
| `atd`, `cron` | Runs scheduled jobs in the background | Nothing to schedule |
| `autossh` | Keeps outgoing remote-access tunnels open | Nothing should reach out from the Pager |
| `openvpn` | VPN connections | Not needed |
| `sysntpd` | Sets the clock from internet time servers | The Pager isn't online |
| `dnsoverride` | Hak5's DNS redirection | Not needed |

**While BlipScout runs:**

- **Wi-Fi is off.** BlipScout unplugs the Wi-Fi drivers from the radios, so no Wi-Fi interface exists at all and the chips can idle. The Pager doesn't broadcast, join or monitor any Wi-Fi network. It's Bluetooth only.
- **Sonar can put the Bluetooth radio to sleep** between pings, for the longest battery life.
- **SSH (remote login) is the one way in that stays.** It's how the BlipScout app talks to the Pager over the USB cable. You can switch it off on the Pager under Menu → Advanced → SSH if you'll never plug it into a PC.

**Measured on a Pager** (firmware 2.1.0), the same Pager in each mode:

| | BlipScout | Hak5's interface |
|---|---|---|
| **Wi-Fi** | None. No Wi-Fi interfaces exist | A Wi-Fi client and two monitoring radios |
| **SSH, port 22** | Open, only reachable over the USB cable | Open |
| **DNS and DHCP, ports 53 and 67** | Over the USB cable only, to give your PC its address | The same |
| **Hak5 web interface, port 1471** | Closed | Open |
| **Internet time (NTP)** | Off | Contacts internet time servers |
| **Background programs** | BlipScout, Hak5's Bluetooth scanner and Linux basics | Those, plus Hak5's interface, the WiFi Pineapple engine (`pineapd`), the time client and the job scheduler (`atd`) |

The result: about **5 hours** of always-on listening, and nearly **6** in Sonar ([measured side by side](#measured-side-by-side-battery-life)), and a Pager that goes straight from power-on to "All clear".

### Nothing is deleted

Everything above is switched off, not removed. Hak5's system is still there, untouched:

- **Hold the green button while switching on** to start Hak5's interface just this once, or set **Menu → Advanced → Boot into** to Hak5 UI to make it stick.
- **Menu → Advanced → Exit to Hak5 UI** switches over any time. A **BlipScout** entry in Hak5's payloads brings you back.
- If BlipScout ever crashes three times in a minute, the Pager falls back to Hak5's interface by itself, so it's never stuck.
- **The app's Restore** puts Hak5's official firmware back completely, and uninstalling turns back on exactly the services that were on before.

## How it compares

### "Why not just install a Hak5 payload?"

> [!NOTE]
> Every comparison on this page (the table below, the battery runs and what the other tools do differently) was made as fairly as we could, on the same Pager, with the versions listed. The battery runs are one run each, in the same room. Your results may differ with another Pager, battery, room, firmware or version, or with different devices nearby. The other tools may also have changed since.

Good question: there are payloads for the Pager that look for glasses and trackers, from Hak5's payload library and the community (for example [BluePine](https://forums.hak5.org/topic/63473-payloads-bluetooth-device-hunter-detection-scanning-tools-bluepine-suite/) and [Counter-Surveillance-Pager](https://github.com/daTechGuy/Counter-Surveillance-Pager)). They're excellent tools for people who already use a Pager. This project is built for someone who doesn't:

| | A payload in Hak5's interface | BlipScout |
|---|---|---|
| **Starting it** | Open Hak5's menus and launch it each time | Switch the Pager on. That's it. |
| **Everything else running** | Hak5's interface, Wi-Fi and its services stay on underneath | Switched off, Wi-Fi included ([what it sends](#on-the-air-what-it-gives-away)) |
| **Who it's for** | People comfortable with a pentest toolkit | Anyone. Plain words, big alerts, one-button answers |
| **Alerts** | Whatever the payload shows | Buzz, beep and lights, then Dismiss, Snooze or Quiet, with repeats until answered |
| **Afterwards** | Usually a log file | A History of every alert, on the Pager and in the app |
| **Choosing what alerts** | Edit the payload | A switch per fingerprint, and teach it your own devices |
| **Managing it** | SSH and files | A Windows app: settings, live view, ringtones, updates |
| **Updates** | Copy new files by hand | The app checks, downloads a signed update and flashes it for you |

If you want the full Pager toolkit, keep Hak5's interface and use those payloads. If you want a Pager that's only a glasses and tracker detector, that's what this is.

### Measured side by side: battery life

The same Pager, charged full each time and left on a desk in a 24 °C (75 °F) room until it switched itself off. Each run was set up to watch for glasses and trackers, and a logger read the battery's fuel gauge every minute.

<p align="center"><img src="images/battery-runs.svg" width="760" alt="Battery left over time and average power: BlipScout Sonar 5 h 48 min at 1.31 W, Listening 4 h 50 min at 1.56 W, Counter-Surveillance-Pager 2 h 53 min at 2.55 W, BluePine Scan mode 2 h 34 min at 2.78 W"></p>

| | BlipScout, Sonar | BlipScout, Listening | Counter-Surveillance-Pager | BluePine, Scan mode |
|---|---|---|---|---|
| **Run time** | **5 h 48 min** | **4 h 50 min** | 2 h 53 min | 2 h 34 min |
| **Average power** | **1.31 W** | **1.56 W** | 2.55 W | 2.78 W |
| **Battery temperature after 2 h** | 44.2 °C (111.6 °F) | 44.8 °C (112.6 °F) | 59.6 °C (139.3 °F) | 62.4 °C (144.3 °F) |
| **Listening for glasses and trackers** | When you ping | All the time | About 12 s in every 22 s | Doesn't look for them: it lists every device |
| **Wi-Fi interfaces up** | None | None | 3 | 3 |
| **Screen** | Dark until something needs you | Dark until something needs you | Asleep (its Screen Sleep option on) | On all run |
| **Button and d-pad lights** | Dark, apart from a 1-second teal blink every 10 s | Dark | 10 lit all run | Mostly 6 lit |
| **Processor load (average)** | 0.05 | 0.24 | 1.65 | 1.60 |

Listening on BlipScout ran **1.7 times as long** as Counter-Surveillance-Pager on about **40 % less power**, and its battery ran 15 to 18 °C (27 to 32 °F) cooler. Sonar added about another hour.

<p align="center"><img src="images/battery-temps.svg" width="760" alt="Battery temperature over each run: BlipScout settles at about 44 °C (112 °F) in both modes, while the two payloads run at 56 to 63 °C (133 to 145 °F)"></p>

The temperature is the battery's own sensor, read through its fuel gauge every minute: the battery inside the Pager, not the outside of the case. Every run starts warm from charging. With BlipScout the battery then cools and settles at about 44 °C (112 °F) in either mode. With the two payloads it climbs instead, peaking at 61 to 63 °C (142 to 145 °F), with Wi-Fi radios, Hak5's interface and their scanning all running.

How each was set up:

- **BlipScout:** default settings. Listening was version 1.2.1, Sonar 1.3.0, with no pings made during the Sonar run.
- **[Counter-Surveillance-Pager](https://github.com/daTechGuy/Counter-Surveillance-Pager)** v2026.10.04, started from Hak5's payload menu, with only "Rogue BLE trackers" and "Smart glasses" ticked and its Screen Sleep option on: its best case for battery. Its default has every category on, including Wi-Fi monitoring, which would use more.
- **[BluePine](https://github.com/hak5/wifipineapplepager-payloads/tree/HEAD/library/user/reconnaissance/bt-bluepine)** v1.6 from Hak5's payload library, in Scan mode with its defaults. Its Detection mode can't be left running on its own (see below), so Scan mode shows what its scanning costs.

### On the air: what it gives away

A detector that sends signals can be picked up too. This is what each one sends while it runs.

| | BlipScout, Sonar | BlipScout, Listening | Counter-Surveillance-Pager | BluePine, Scan mode |
|---|---|---|---|---|
| **Wi-Fi** | Off | Off | On: Hak5's three Wi-Fi interfaces, a client and two monitoring radios | On: the same three |
| **Bluetooth** | Only when you ping: a 20-second LE scan. Between pings the radio has no power | An LE scan, all the time | Every 22 seconds: a 7-second Classic search, then a 12-second LE scan | About every minute: a 7-second Classic search, then a 7-second LE scan |
| **Screen and lights** | Dark until something needs you | Dark until something needs you | Button and d-pad lights lit all run | Screen on all run |

A Classic search is a call any nearby Bluetooth device can answer. An LE scan asks only the devices already advertising.

**About BlipScout:**

- **Not invisible.** While it scans, it asks nearby devices for their names, as a phone does. Someone nearby with a Bluetooth sniffer could see that. For the least on the air, use Sonar.
- **Silent alerts.** Set alerts to vibrate only: in the app under Settings, or on the Pager under Menu → Alerts → Alert style.

### What the other tools do differently

Measured on the Pager and read from their code. Both do far more than glasses and trackers, and they're built for people who already use the Pager's toolkit, so none of this is a knock on them. It's why the numbers above differ, and the trade-offs you take on by using them as an all-day detector.

**Counter-Surveillance-Pager**

- Runs on top of Hak5's interface, with Wi-Fi up (a client and two monitoring radios) and the WiFi Pineapple engine running underneath.
- Listens in rounds: a 7-second Bluetooth Classic search, the radio reset, a 12-second LE scan, then a short pause. Glasses and trackers use LE, so it's listening for them about 12 seconds in every 22.
- In our run, 162 of its LE scans failed to start ("Set scan parameters failed"), so some rounds didn't listen at all.
- It treats its glasses matches as unverified: it logs them and shows them on its screen, with no sound, buzz or light, and logs each device once. A Flipper Zero playing a Meta glasses signal nearby was logged once, silently.
- With its screen asleep, the button and d-pad lights stayed lit.

**BluePine**

- Its Detection mode runs one round (2 min 43 s on our Pager), then waits for the green button and asks "End scan(s)?" before scanning again. It can't be left to listen on its own.
- Its AirTag check is switched off unless it's paired with extra ESP32 "nodes". AirTags are ordinary Bluetooth LE, and BlipScout and Counter-Surveillance-Pager both see them with the Pager alone.
- Each round resets the Bluetooth adapter and scans Classic and LE for 7 seconds each, with the screen on to show results.
- Scan mode lists every device rather than looking for glasses or trackers. In 54 of its 138 rounds it listed only 2 to 4 devices, against 19 to 26 in the rest, so some scans seem to have come up empty.
- It installs `grep` and `evtest` from the internet on first run.

**BlipScout's own limits**

- Bluetooth only: a device that doesn't use Bluetooth, or is switched off, is invisible to it.
- In Sonar it only knows what's around when you ping. Listening is the mode that watches all the time.
- Its surveillance-gear signatures come from other projects' reports and haven't been confirmed against a real unit yet.
- It gives up Hak5's toolkit while it runs. Switching back is one menu option away (see [Nothing is deleted](#nothing-is-deleted)).

## Good to know

- Tested on Hak5 Pager firmware **2.1.0**.
- BlipScout only exists because Hak5 made the [WiFi Pineapple Pager](https://shop.hak5.org/products/pager) such an open, hackable little device. Thank you, Hak5.
- Not made by or connected with Hak5. "Hak5" and "WiFi Pineapple" are Hak5's trademarks.
- Detection is a best guess from Bluetooth signals. It can miss devices and can be wrong, so use it as a helpful heads-up, not a guarantee.

# RuView on a Heltec Node - Complete Beginner's Guide

A step-by-step guide for someone with **no coding experience** to back up their Heltec
board, install RuView (WiFi "see through walls" sensing) on it, and run the dashboard
on a Windows PC with Docker.

You will type commands into **PowerShell**. Don't worry if you've never done that - every
command is copy-paste. To open PowerShell: press the **Windows key**, type `PowerShell`,
press **Enter**.

> Tip: To paste into PowerShell, right-click in the window (or press Ctrl+V). Press
> **Enter** to run a command.

---

## What you need

- A **Heltec WiFi LoRa 32** board (V3 or V4 - both have the ESP32-S3 chip RuView needs)
- A **USB-C data cable** (important: some cheap cables are "charge only" and won't work)
- A **Windows PC**
- Your **2.4 GHz WiFi** name and password (ESP32 boards cannot use 5 GHz WiFi)
- About an hour

## Honest expectations (read this first)

RuView turns WiFi signals into motion/presence sensing. With **one or two** Heltec boards
you will reliably get: someone is present, someone is moving, roughly where, and motion
**through walls**. You will **not** get a clean camera-like skeleton of a person - that
needs 3 to 6 boards. The "person count" can also be wrong (it sometimes invents phantom
people from signal reflections). So: cool motion-through-walls demo, yes. Precise body
tracking, no - not with this little hardware.

---

# Part 1 - Install the tools (one time)

## 1a. Install Python
1. Go to **https://www.python.org/downloads/** and download the latest Windows version.
2. Run the installer. **IMPORTANT:** on the first screen, tick the box
   **"Add python.exe to PATH"** before clicking Install.
3. Open a **new** PowerShell window and check it worked:
   ```
   python --version
   ```
   You should see a version number (e.g. `Python 3.14.x`). If it says "not recognized,"
   the PATH box wasn't ticked - reinstall and tick it.

## 1b. Install the two helper tools
Type these one at a time:
```
pip install esptool
```
```
pip install meshtastic
```
```
pip install esp-idf-nvs-partition-gen
```
- **esptool** = talks to the board over USB (backup and flashing).
- **meshtastic** = saves your current Meshtastic settings (if your board runs Meshtastic).
- **esp-idf-nvs-partition-gen** = needed by the WiFi setup step later.

---

# Part 2 - Find your board's COM port

Every command needs to know which "COM port" your board is on. This changes per PC.

1. Plug the board into your PC with the **data** USB cable.
2. Run:
   ```
   Get-PnpDevice -Class Ports -PresentOnly | Select-Object Name, DeviceID | Format-Table -AutoSize
   ```
3. Look at the list. Your board is one of these:
   - **Heltec V4:** shows as **`USB Serial Device (COMxx)`** with `VID_303A`
   - **Heltec V3:** shows as **`Silicon Labs CP210x ... (COMxx)`**
   - Ignore anything that says "Bluetooth," "Printer," or "Communications Port."

Write down the **COM number** (for example `COM18` or `COM26`). Everywhere below that says
**`COMxx`**, type your real number.

> If nothing new appears: try a different USB cable (charge-only cable problem), and for a
> V3 install the free "CP210x VCP driver" from Silicon Labs' website.

> Good to know: the **V4 may change its COM number** when you put it in "download mode"
> (Part 5). The **V3 keeps the same number**. Just re-run the command above any time you're
> unsure which port it's on.

---

# Part 3 - Back up your node (do NOT skip this)

This lets you put your board back exactly how it was. Two backups: your settings, and a
full copy of the chip.

## 3a. Save your Meshtastic settings (skip if it doesn't run Meshtastic)
Close the Meshtastic phone/desktop app first, then:
```
python -m meshtastic --port COMxx --export-config | Out-File -Encoding utf8 $HOME\meshtastic-profile.yaml
```
Check it saved real settings:
```
Get-Content $HOME\meshtastic-profile.yaml | Select-Object -First 20
```
You should see readable text (region, channels, etc.). This file is saved in your user
folder: `C:\Users\<you>\meshtastic-profile.yaml`.

> Keep this file private - it contains your channel encryption key.

## 3b. Save a full copy of the chip
1. Put the board in **download mode**: hold the **PRG** button, tap the **RST** button,
   then let go of **PRG**. (The little screen may go blank - that's normal.)
2. Re-check the port number (Part 2) - the V4 may have changed.
3. Run the backup. **Pick the line for your board's flash size:**

   For a **V4 (16 MB)**:
   ```
   python -m esptool --chip esp32s3 --port COMxx --baud 460800 read-flash 0x0 0x1000000 $HOME\heltec-full-backup.bin
   ```
   For a **V3 (8 MB)**:
   ```
   python -m esptool --chip esp32s3 --port COMxx --baud 460800 read-flash 0x0 0x800000 $HOME\heltec-full-backup.bin
   ```
   (Not sure which? When esptool connects it prints the flash size. V4 = 16 MB, V3 = 8 MB.)

> This takes a few minutes. If it stops partway with an error, change `--baud 460800` to
> `--baud 115200` and add the word `--no-stub` right after the baud number, then run it
> again. Slower, but reliable.

**Copy both backup files (`meshtastic-profile.yaml` and `heltec-full-backup.bin`) to a USB
stick or cloud folder.** Now you're safe.

---

# Part 4 - Download the RuView firmware

1. Make a folder and go into it:
   ```
   mkdir $HOME\ruview-fw; cd $HOME\ruview-fw
   ```
2. Download the firmware files (this gets the "8 MB" set, which works on both V3 and V4):
   ```
   $base = "https://github.com/ruvnet/RuView/releases/download/v0.8.1-esp32"
   foreach ($f in "bootloader.bin","partition-table.bin","ota_data_initial.bin","esp32-csi-node-s3-8mb.bin") { Invoke-WebRequest "$base/$f" -OutFile $f }
   Get-ChildItem
   ```
3. You should see 4 files. The big one (`esp32-csi-node-s3-8mb.bin`) should be around 1 MB.
   If any file is tiny (a few hundred bytes), the download failed - open
   **https://github.com/ruvnet/RuView/releases** in a browser, find the newest release
   ending in `-esp32`, and download those 4 files into the `ruview-fw` folder by hand.

---

# Part 5 - Put RuView on the board

> This **erases Meshtastic.** That's fine - you backed it up in Part 3.

1. Make sure you're in the firmware folder: `cd $HOME\ruview-fw`
2. Put the board in **download mode**: hold **PRG**, tap **RST**, release **PRG**.
3. Check the port number (Part 2) and use it below.
4. Erase the board:
   ```
   python -m esptool --chip esp32s3 --port COMxx erase-flash
   ```
5. Flash RuView:
   ```
   python -m esptool --chip esp32s3 --port COMxx --baud 460800 write-flash --flash-mode dio --flash-size 8MB 0x0 bootloader.bin 0x8000 partition-table.bin 0xf000 ota_data_initial.bin 0x20000 esp32-csi-node-s3-8mb.bin
   ```
   Wait for it to say **"Hash of data verified"** for each file.
6. Tap **RST** to start RuView.

---

# Part 6 - Tell the board your WiFi (provisioning)

The board needs your WiFi and the address of the PC that will receive its data.

## 6a. Find your PC's address
```
ipconfig
```
Look for **IPv4 Address** under your WiFi connection - something like `192.168.0.57`.
Write it down.

## 6b. Get the setup script
```
cd $HOME
git clone https://github.com/ruvnet/RuView.git
```
> If `git` isn't installed, download the repo as a ZIP from the RuView GitHub page (green
> "Code" button) and unzip it into your user folder so the path
> `C:\Users\<you>\RuView\firmware\esp32-csi-node\provision.py` exists.

## 6c. Run the setup
Check the port number again, then run this (put YOUR WiFi name, password, and PC address
in the single quotes; **single quotes matter** so special characters in your password
aren't mangled):
```
python $HOME\RuView\firmware\esp32-csi-node\provision.py --port COMxx --ssid 'YOUR_2.4GHZ_WIFI' --password 'YOUR_WIFI_PASSWORD' --target-ip 192.168.0.57 --node-id 1 --edge-tier 2
```
You want to see **"NVS provisioning complete!"**

## 6d. Confirm it joined WiFi
```
python -m serial.tools.miniterm COMxx 115200
```
Watch the text. Good signs: `wifi:connected`, a line with `sta ip:`, and `CSI streaming
active`. Press **Ctrl+]** (Ctrl and the `]` key) to stop watching.

> If it keeps saying **"Haven't to connect to a suitable AP"**: your WiFi name or password
> is wrong, OR you used the 5 GHz network. ESP32 only works on **2.4 GHz**. Fix the
> details and run Part 6c again.

---

# Part 7 - Install Docker (the dashboard runs inside it)

1. Open PowerShell **as Administrator** (Windows key, type PowerShell, right-click,
   "Run as administrator").
2. Install Docker:
   ```
   winget install -e --id Docker.DockerDesktop
   ```
3. **Restart your PC** when it finishes.
4. After restart, open **Docker Desktop** from the Start menu. Accept the agreement and
   wait until the little whale icon (bottom-right) says **"Engine running"** (1-3 minutes
   the first time).
5. Open a **new** PowerShell window and check it works:
   ```
   docker run --rm hello-world
   ```
   If you see "Hello from Docker!", you're ready.

> If it says "Docker Desktop is unable to start," open Docker Desktop, run `wsl --update`
> in PowerShell, restart Docker Desktop, and try again.

---

# Part 8 - Start the dashboard

Run this (one long line):
```
docker run -d --name ruview -p 3000:3000 -p 3001:3001 -p 5005:5005/udp -e CSI_SOURCE=esp32 -e RUVIEW_ALLOW_UNAUTHENTICATED=1 ruvnet/wifi-densepose:latest
```
It downloads the dashboard the first time (a few minutes), then runs it in the background.

> The `RUVIEW_ALLOW_UNAUTHENTICATED=1` part tells it "I'm OK running this on my home network
> without a password." That's fine at home. It refuses to start without this choice because
> the live data could otherwise be read by anyone on your network.

Check it's running:
```
docker ps
```
You should see `ruview` listed as "Up."

If Windows pops up a **firewall** warning, click **Allow** (Private networks).

---

# Part 9 - Open the dashboard

In your web browser, go to:

**http://localhost:3000/ui/index.html**

(Note the `/ui/` in the middle.) Click the tabs - **Sensing** and **Live Demo** show live
motion. Walk near the board and watch it react.

To check your board is connected, you can also visit:

**http://localhost:3000/api/v1/nodes**

It should list your node with `"status":"active"`.

---

# Part 10 (optional) - Add more boards for better results

Each extra board makes it work much better (3-6 is the sweet spot for through-wall). For
each new board, repeat Parts 3-6, but give it a **different node number**: `--node-id 2`,
then `--node-id 3`, and so on.

If you have 2+ boards, they sense better when "time-synced." Add these to the setup command
in Part 6c, giving each board its own slot:
- Board 1: `--tdm-slot 0 --tdm-total 2`
- Board 2: `--tdm-slot 1 --tdm-total 2`

Then restart the dashboard with sync turned on:
```
docker rm -f ruview
docker run -d --name ruview -p 3000:3000 -p 3001:3001 -p 5005:5005/udp -e CSI_SOURCE=esp32 -e RUVIEW_ALLOW_UNAUTHENTICATED=1 -e WDP_TDM_SLOTS=2 -e WDP_TDM_SLOT_US=25000 ruvnet/wifi-densepose:latest
```
(For 3 boards use `--tdm-total 3`, slots 0/1/2, and `WDP_TDM_SLOTS=3`.)

To check sync is working, visit **http://localhost:3000/api/v1/status** twice. You want
`"raw_outputs_suppressed":false` and the `engine_error_count` number to stop going up.

---

# Everyday Docker commands

- Stop the dashboard: `docker stop ruview`
- Start it again: `docker start ruview`
- Restart fresh (after changing settings): `docker rm -f ruview` then the `docker run...`
  line again
- See what it's doing: `docker logs ruview`

The board itself keeps its settings forever (even unplugged). Put it on a USB battery in any
room; it reconnects to WiFi and starts sensing on its own. You only need the PC for the
dashboard.

---

# Putting Meshtastic back (if you ever want to)

1. Put the board in download mode (hold PRG, tap RST, release PRG).
2. Restore your full backup:
   ```
   python -m esptool --chip esp32s3 --port COMxx --baud 460800 write-flash 0x0 $HOME\heltec-full-backup.bin
   ```
   (Or just re-flash Meshtastic from **https://flasher.meshtastic.org** and re-enter your
   settings from `meshtastic-profile.yaml`.)

---

# Quick troubleshooting

| Problem | Fix |
|---|---|
| "python not recognized" | Reinstall Python, tick "Add to PATH," open a new window |
| "meshtastic not recognized" | Use `python -m meshtastic ...` instead |
| Board not in port list | Try another USB cable; for V3 install the CP210x driver |
| esptool "No serial data received" | Put board in download mode (hold PRG, tap RST, release PRG) |
| Backup/flash stops partway | Use `--baud 115200` and add `--no-stub` |
| Board won't join WiFi | Use the **2.4 GHz** network; check name/password; use single quotes |
| Dashboard page 404 | Use the full address `http://localhost:3000/ui/index.html` |
| Dashboard shows no data | Allow UDP 5005 in Windows Firewall; make sure the board joined WiFi |
| "docker not recognized" | Open a NEW PowerShell window after installing Docker |
| Docker "cannot connect to daemon" | Wait for Docker Desktop to say "Engine running" |

---

*Software credits: the firmware, dashboard, and sensing all come from the open-source
RuView / WiFi-DensePose project at https://github.com/ruvnet/RuView. This guide just walks
through installing it.*

# RuView Cheat Sheet (commands only)

For someone who's done it before. Replace `COMxx` with your board's port,
and the WiFi / IP details with your own. Full explanations: see
`RuView-Beginner-Setup-Guide.md`.

Open PowerShell: Windows key -> type `PowerShell` -> Enter.
Download mode = hold **PRG**, tap **RST**, release **PRG**.
Stop a serial monitor = **Ctrl+]**.

---

## One-time tool install
```
pip install esptool meshtastic esp-idf-nvs-partition-gen
```

## Find the COM port
```
Get-PnpDevice -Class Ports -PresentOnly | Select-Object Name, DeviceID | Format-Table -AutoSize
```
V4 = `USB Serial Device` (VID_303A) - port may change in download mode.
V3 = `Silicon Labs CP210x` - port stays the same.

---

## Back up (do this first)
Meshtastic settings (skip if not running Meshtastic):
```
python -m meshtastic --port COMxx --export-config | Out-File -Encoding utf8 $HOME\meshtastic-profile.yaml
```
Full chip backup (download mode first). V4 = 16 MB, V3 = 8 MB:
```
python -m esptool --chip esp32s3 --port COMxx --baud 460800 read-flash 0x0 0x1000000 $HOME\heltec-full-backup.bin   # V4
python -m esptool --chip esp32s3 --port COMxx --baud 460800 read-flash 0x0 0x800000  $HOME\heltec-full-backup.bin   # V3
```
(If it stalls: change to `--baud 115200` and add `--no-stub`.)

---

## Download RuView firmware
```
mkdir $HOME\ruview-fw; cd $HOME\ruview-fw
$base = "https://github.com/ruvnet/RuView/releases/download/v0.8.1-esp32"
foreach ($f in "bootloader.bin","partition-table.bin","ota_data_initial.bin","esp32-csi-node-s3-8mb.bin") { Invoke-WebRequest "$base/$f" -OutFile $f }
Get-ChildItem
```

## Flash RuView (download mode first)
```
python -m esptool --chip esp32s3 --port COMxx erase-flash
python -m esptool --chip esp32s3 --port COMxx --baud 460800 write-flash --flash-mode dio --flash-size 8MB 0x0 bootloader.bin 0x8000 partition-table.bin 0xf000 ota_data_initial.bin 0x20000 esp32-csi-node-s3-8mb.bin
```
Tap **RST** to boot.

---

## Get the setup script + your PC IP
```
cd $HOME
git clone https://github.com/ruvnet/RuView.git
ipconfig    # note your IPv4 Address, e.g. 192.168.0.57
```

## Provision WiFi (use single quotes; 2.4 GHz only)
```
python $HOME\RuView\firmware\esp32-csi-node\provision.py --port COMxx --ssid 'YOUR_2.4G_WIFI' --password 'YOUR_PASSWORD' --target-ip 192.168.0.57 --node-id 1 --edge-tier 2
```
Multiple boards: add `--node-id 2`, `--tdm-slot 1 --tdm-total 2` (board 1 gets slot 0).

## Check it joined WiFi
```
python -m serial.tools.miniterm COMxx 115200       # want: wifi:connected / sta ip / CSI streaming. Ctrl+] to exit
```

---

## Install Docker (one time)
```
winget install -e --id Docker.DockerDesktop
```
Restart PC -> open Docker Desktop -> wait for "Engine running" -> new PowerShell:
```
docker run --rm hello-world
```

## Start the dashboard
```
docker run -d --name ruview -p 3000:3000 -p 3001:3001 -p 5005:5005/udp -e CSI_SOURCE=esp32 -e RUVIEW_ALLOW_UNAUTHENTICATED=1 ruvnet/wifi-densepose:latest
```
Multi-node synced version:
```
docker run -d --name ruview -p 3000:3000 -p 3001:3001 -p 5005:5005/udp -e CSI_SOURCE=esp32 -e RUVIEW_ALLOW_UNAUTHENTICATED=1 -e WDP_TDM_SLOTS=2 -e WDP_TDM_SLOT_US=25000 ruvnet/wifi-densepose:latest
```

## Open it
Dashboard: **http://localhost:3000/ui/index.html**
Nodes list: **http://localhost:3000/api/v1/nodes**
Sync status: **http://localhost:3000/api/v1/status**

---

## Everyday Docker
```
docker ps                 # is it running?
docker stop ruview        # stop
docker start ruview       # start
docker rm -f ruview       # remove (then re-run docker run to change settings)
docker logs ruview        # see output
```

## Restore Meshtastic (download mode first)
```
python -m esptool --chip esp32s3 --port COMxx --baud 460800 write-flash 0x0 $HOME\heltec-full-backup.bin
```

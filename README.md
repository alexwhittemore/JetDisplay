 # JetDisplay

Status display for a Jetson Orin Nano running [Jetlink](https://github.com/zoompilot/jetlink), shown on the 0.96" 128×64 OLED of the [ROBOCO Panini case](https://roboco.tw/paniniwh).

![The OLED showing Wi-Fi, Jetlink status and model](docs/display.png)

The display has three rows:

1. **Wi‑Fi.** The connected network name (SSID), or `disconnected` with a crossed-out icon. Every drop is shown, even a brief one.
2. **Jetlink status**, one of:
   - `USB: DRIVING`, with a blinking dot while the comma is sending frames to the model
   - `USB: parked`
   - `USB: preparing`
   - `USB connected, idle`
   - `Comma not connected`
   - `Downloading model`, `Building engine` or `Benchmarking`
   - `Jetlink stopped`, `Jetlink starting` or `Jetlink FAILED`
3. **Model.** The loaded model's name without its date (wrapped onto two lines), `Loading <name>` while one is being prepared, or `No model loaded`.

A line too long for the screen holds for 2 seconds, then scrolls like a marquee.

## How it works

`jetlink_oled.py` is one Python file. Its only dependency is Pillow, which comes with JetPack. It doesn't need root.

| Shows         | Comes from                                                                                                                                                                                |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Wi‑Fi         | `iw dev <iface> link` on the first wireless interface, every 3 s                                                                                                                          |
| Jetlink state | The `jetlink-server` journal for the current boot, followed live (the same log lines `jetlink status` reads), plus `systemctl is-active jetlink-server`                                   |
| Model         | The last `engine ready: <hash>` log line, named from Jetlink's model list (`<cache>/registry/index.json`) or `<cache>/pick.json`. The cache folder is read from `/etc/jetlink/server.env` |

The display is driven directly through `/dev/i2c-7` (header pins 3 and 5) at address `0x3c` as an SSD1306, so no display library is needed.

It's independent of Jetlink's code: it imports nothing from Jetlink, doesn't change any of its files, and doesn't use its web API, which needs a sign-in. It does depend on the **wording of Jetlink's log lines** and the format of its model list. A Jetlink update that changes either can make the status or model name wrong, but it won't crash the display. New models need no changes here, because names are looked up from Jetlink's own model list each time it changes.

## Install

The user who runs it must be in the `i2c` group (for the display) and the `adm` group (to read the journal). The `alexw` user on this Jetson already is.

```bash
ssh alexw@jetson.local 'mkdir -p ~/jetlink-oled'
scp jetlink_oled.py jetlink-oled.service alexw@jetson.local:jetlink-oled/
ssh -t alexw@jetson.local 'sudo install -m 644 ~/jetlink-oled/jetlink-oled.service /etc/systemd/system/ && sudo systemctl daemon-reload && sudo systemctl enable --now jetlink-oled'
```

The service file hard-codes `User=alexw` and the path `/home/alexw/jetlink-oled/`. Change both if you use another user.

To update after editing the script, copy `jetlink_oled.py` again, then run `sudo systemctl restart jetlink-oled`.

## Options

```
python3 jetlink_oled.py              run on the display (what the service does)
python3 jetlink_oled.py --once       print Wi-Fi, status and model, then exit
python3 jetlink_oled.py --png F      render one frame to an image file F, then exit
python3 jetlink_oled.py --test 3     1-pixel checkerboard, inverted every 3 s, to check the panel
  --bus N  --addr 0x3c  --flip  --contrast N
```

Use `--flip` if the case mounts the display upside down. Stop the service before running `--test`, or it will draw over the pattern.

To change the marquee speed and pause, edit `HOLD`, `SPEED` and `GAP` in the script.

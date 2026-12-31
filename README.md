# Marathi Love Song Animation: ESP32 + 1.3" OLED

A boy and girl lyric animation that plays in time with a Marathi love song on a small 128x64 OLED.

![Preview](preview.gif)

## Parts
- ESP32 DevKit board
- 1.3" 128x64 I2C OLED (SH1106)
- 4 jumper wires and a USB data cable

## Wiring

| OLED | ESP32 |
|------|---------|
| VCC | 3V3 |
| GND | GND |
| SCL | GPIO 22 |
| SDA | GPIO 21 |

## Upload
1. Download this repository (**Code > Download ZIP**) and extract it.
2. Open `Marathi_Love_Song_ESP32/Marathi_Love_Song_ESP32.ino` in Arduino IDE.
3. Select the board **ESP32 Dev Module** and your port, then upload.

No extra libraries are needed. The file is large because all 1155 animation frames are inside it.

## Use
Press the **BOOT** button at the moment the song starts. The animation restarts from 0:00 and runs for 57.7 seconds.
The song itself is not included.

## Settings (top of the sketch)

| Setting | Meaning |
|---------|---------|
| `SYNC_MS` | Lyrics late: try `150`. Lyrics early: try `-150` |
| `sh1106` | `true` for the 1.3" OLED, `false` for the 0.96" OLED (SSD1306) |
| `LOOP` | Play again after the end |
| `FLIP_180` | Turn the picture upside down |

Made by **Inventor Vishu**

# Using the Examples

Every example lives under **File → Examples → ANSITerm** in the Arduino IDE after the library is installed.

## Suggested learning path

```text
Basic → Advanced → Buttons → Graphic
                    ↘ ANS files (needs SD card + Mega-class RAM)
Network / ESP examples when you have Wi‑Fi or Ethernet
```

| Order | Example | What you learn | Extra hardware |
|------:|---------|----------------|----------------|
| 1 | [Basic](Example-Basic) | Colors, box, button | USB only |
| 2 | [Advanced](Example-Advanced) | Tables, symbols, animation | USB only; wider window (~70 columns) |
| 3 | [Buttons](Example-Buttons) | Menus with keyboard + mouse | USB only; onboard LED |
| 4 | [Graphic](Example-Graphic) | Game loop, WASD keys | USB only |
| 5 | [ANS files](Example-ANS-Files) | SD card file list | SD module; best on Mega |
| 6 | [Network terminal](Example-Network-Terminal) | UI over TCP | Wi‑Fi or Ethernet |
| 7 | [ESP Wi‑Fi control](Example-ESP-WiFi-Control) | Dual Serial + network dashboard | ESP32 or ESP8266 |

## Shared tips for all examples

1. **Upload first**, then open the terminal — do not leave the Serial Monitor open.  
2. Match the **baud rate** in the sketch header / `Serial.begin(...)`.  
3. Prefer a UTF-8 terminal ([guide](Choosing-a-Terminal-Program)).  
4. If the screen goes blank after you unplug/replug USB on Leonardo-style boards, many demos **redraw automatically**.  
5. Examples that wait for a click also accept **Enter** or **Space** where noted.  

## Which board should I use?

- **Uno / Leonardo** — Basic, Advanced, Buttons, Graphic.  
- **Mega** — All of the above **plus** ANS files (more memory).  
- **ESP32 / ESP8266** — Network terminal + ESP Wi‑Fi control (and the Serial demos too).  

Official compile coverage is listed in the [README](https://github.com/NicholasTracy/ANSITerm#supported--ci-tested-boards).

## Customizing an example

1. Open the example.  
2. Use **File → Save As…** so you edit a copy in your sketchbook (not the library copy).  
3. Change colors, text, or button labels.  
4. Upload and test again.  

When you are ready to write your own sketch from scratch, start from Basic or Buttons and keep the pattern: `Serial.begin` → `terminal.begin` → draw → read input in a loop.

<!-- SCREENSHOTS:gallery:START -->
## What the examples look like

| Example | Preview |
|---------|---------|
| [BasicExample](Example-Basic#screenshot-basic) | ![basic](https://raw.githubusercontent.com/NicholasTracy/ANSITerm/master/docs/screenshots/ex-basic-static.png) |
| [AdvancedExample](Example-Advanced#screenshot-advanced) | ![advanced](https://raw.githubusercontent.com/NicholasTracy/ANSITerm/master/docs/screenshots/ex-advanced-static.png) |
| [ButtonsExample](Example-Buttons#screenshot-buttons) | ![buttons](https://raw.githubusercontent.com/NicholasTracy/ANSITerm/master/docs/screenshots/ex-buttons-static.png) |
| [GraphicExample](Example-Graphic#screenshot-graphic) | ![graphic](https://raw.githubusercontent.com/NicholasTracy/ANSITerm/master/docs/screenshots/ex-graphic-static.png) |
| [ANSFileExample](Example-ANS-Files#screenshot-ansfile) | ![ansfile](https://raw.githubusercontent.com/NicholasTracy/ANSITerm/master/docs/screenshots/ex-ansfile-static.png) |
| [NetworkTerminalExample](Example-Network-Terminal#screenshot-network) | ![network](https://raw.githubusercontent.com/NicholasTracy/ANSITerm/master/docs/screenshots/ex-network-static.png) |
| [ESPWiFiControlExample](Example-ESP-WiFi-Control#screenshot-esp) | ![esp](https://raw.githubusercontent.com/NicholasTracy/ANSITerm/master/docs/screenshots/ex-esp-static.png) |
<!-- SCREENSHOTS:gallery:END -->

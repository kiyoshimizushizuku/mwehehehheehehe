# mwehehehheehehe

A birthday treated like a proper systems architecture problem rather than an emotional impulse. A musical cake intro sequences cleanly into botanical visuals, a Gotham-styled desk, an envelope of ordered notes, a memory book, and a page-turning scrapbook—backed by ESP32 firmware because apparently a browser tab wasn't enough infrastructure.

## The system

- **Browser flow** — a Vite/React sequence featuring a cake-and-audio opener, botanical animations, a two-sided preview, and a Gotham-themed birthday desk.
- **Keepsakes** — an ordered envelope module, a fixed Book of Memories, and a page-turning scrapbook complete with a wish jar.
- **ESP32 cake display** — an animated cake rendered on an ST7735 display with a physical button countdown and buzzer melody.

## Run and publish the birthday website

The root `index.html` contains the complete interactive birthday website. Its personal content is loaded from `scrapbook/src/data/siteData.js`; edit that file to update the messages and memories. Keep the voice note at `assets/hehe.mp3`. Open `index.html` directly in a modern browser, or publish it with GitHub Pages. No local server, Node.js, or Vite build is needed.

For GitHub Pages, set **Settings → Pages → Source** to **GitHub Actions**. The workflow publishes the standalone `index.html`, its `siteData.js` content file, and the voice note; it does not install packages or run a build.

## Hardware project

Open the repository in PlatformIO and build/upload the `esp32dev` environment. The setup expects an ESP32 DevKit V1, ST7735 128x160 TFT, button, and buzzer. Pin assignments and display settings are in `src/main.cpp` and `platformio.ini`.

## Project map

| Path | Purpose |
| --- | --- |
| `index.html` | Standalone birthday website with the complete interactive experience |
| `scrapbook/` | Original app source and assets |
| `flower/` | Botanical animations |
| `src/`, `include/`, `assets/`, `platformio.ini` | ESP32 cake display firmware and assets |
| `scripts/` | Image and font conversion utilities |

---

**Built with intent. Designed to delight.**

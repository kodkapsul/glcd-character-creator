# LCD Custom Character Generator

A browser-based editor for designing custom characters for character LCDs and generating Arduino code. The enhanced community version adds 8x8 character support and vertical byte output for SSD1306Ascii displays.

## Features

- Draw a character on an interactive pixel grid.
- Choose a 5x8 or 8x8 character size.
- Clear or invert the current design.
- Choose green or blue grid colors.
- Generate code in binary or hexadecimal.
- Select parallel or I2C wiring for Arduino character LCD output.
- Switch between horizontal and vertical byte orientation. Vertical orientation generates a `uint8_t` byte array for SSD1306Ascii-style displays.
- View wiring diagrams for Arduino LCD and I2C LCD setups.

## Use

Open `index.html` in a modern web browser. No build step, package installation, or server-side component is required.

1. Click grid pixels to draw a character.
2. Select the character size, orientation, output format, and interface.
3. Copy the generated code from the **Code** panel into your Arduino project.

The page uses its bundled jQuery and Prism.js files and works entirely in the browser.

## Deploy to GitHub Pages

This repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`. After pushing the project to the `main` branch:

1. Open the repository's **Settings → Pages**.
2. Set **Build and deployment → Source** to **GitHub Actions**.
3. The workflow deploys the site on each push to `main`. You can also run it manually from the **Actions** tab.

GitHub will show the published URL in **Settings → Pages** after the first successful deployment.

## Project files

- `index.html` — application layout and configuration controls.
- `css/` — application and syntax-highlighting styles.
- `js/app.js` — pixel editor and code generation.
- `img/` — Arduino LCD wiring diagrams.

## Credits

Enhanced community version by [Bataryum](http://www.bataryum.tr/), with 8x8 and SSD1306Ascii vertical byte support. The project includes jQuery and Prism.js; refer to their respective upstream projects for licensing information.

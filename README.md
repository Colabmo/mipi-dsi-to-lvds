# PCA-003220-00 · MIPI DSI to LVDS adapter

[FPD.DEV](https://www.fpd.dev/) designed this compact board to connect an embedded MIPI DSI host to a **single-link LVDS LCD**. It fits behind a 3ATI display. Other square and rectangular panels can use the same design if their timing, wiring and power requirements match.

[Specifications](https://www.fpd.dev/pca-003220-00#specifications) · [Datasheet and revision information](https://www.fpd.dev/pca-003220-00#documents) · [3D board viewer](https://mipi-dsi-lvds-touch-pwm.fpd.dev/) · [Connector map](https://www.fpd.dev/mipi-dsi-to-lvds-adapter#connectors)

**Engineering draft** · Datasheet A-P14 covers PCBA A-P21. The values below are design targets. Prototype validation is pending.

## Will my panel work?

Check the **input raster** before choosing a video mode. For example, the reference 3ATI LCD has 480 × 480 visible pixels but accepts an 800 × 600 input raster at a typical 40 MHz pixel clock. Use the timing table for your exact panel suffix, including blanking and sync intervals.

| Interface | What to check |
| --- | --- |
| Host · J1 | Match the 22-pin flex pinout and contact orientation. Check the DSI lane count (up to four), RGB666 or RGB888 format and 3.3 V I²C sideband. |
| Video · J3 | The TI SN65DSI84-Q1 feeds one LVDS link. Check the panel’s clock range, bit mapping, pair order and polarity. |
| Power · J4 and J8 | Verify separate 5 V board, 3.3 V LCD logic and nominal 12 V backlight supplies. Check sequencing and inrush before applying power. |
| Mechanical fit | Allow for a 51.10 × 70.00 mm board, 44.00 × 64.00 mm mounting pattern, mated connectors and cable bends. |

## Choose a backlight control method

The adapter provides enable and PWM signals for daylight and night vision imaging system (NVIS) operation. The panel’s backlight driver regulates LED current.

| If your system uses… | Build | Control path |
| --- | --- | --- |
| An external controller | 1 / 1T | Separate 3.3 V enable and PWM inputs on J6 |
| Host software | 2 / 2T | Direct I²C control of the PWM device at `0x40` |
| An analog dimmer | 3 / 3T | A 0–5 V input on J6 with separate stored daylight and NVIS curves |
| A front-panel knob | 4 / 4T | J9 rotary encoder, push-button mode selection and independent lighting PWM |

Choose the **T** variant for the optional J7 I²C touch connection. Check the touch controller address and host driver support. The [integration guide](https://www.fpd.dev/mipi-dsi-to-lvds-adapter) shows the connector locations, dimming curves and mounting clearances.

## Discuss an integration

For a compatibility review, [contact FPD.DEV](https://www.fpd.dev/contactus) with your host model, full panel part number, target video mode and preferred dimming method. Use GitHub Issues for public documentation corrections. Keep proprietary drawings and project details out of public issues.

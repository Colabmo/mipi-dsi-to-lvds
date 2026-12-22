# PCA-003220-00 · MIPI DSI to LVDS adapter

[FPD.DEV](https://www.fpd.dev/?utm_source=github&utm_medium=referral&utm_campaign=github_mipi_dsi_to_lvds&utm_content=readme_home) designed this compact board to connect an embedded MIPI DSI host to a **single-link LVDS LCD**. It fits behind a 3ATI display. Other square and rectangular panels can use the same design if their timing, wiring and power requirements match.

[Specifications](https://www.fpd.dev/pca-003220-00?utm_source=github&utm_medium=referral&utm_campaign=github_mipi_dsi_to_lvds&utm_content=readme_specifications#specifications) · [Datasheet and revision information](https://www.fpd.dev/pca-003220-00?utm_source=github&utm_medium=referral&utm_campaign=github_mipi_dsi_to_lvds&utm_content=readme_documents#documents) · [3D board viewer](https://mipi-dsi-lvds-touch-pwm.fpd.dev/) · [Connector map](https://www.fpd.dev/mipi-dsi-to-lvds-adapter?utm_source=github&utm_medium=referral&utm_campaign=github_mipi_dsi_to_lvds&utm_content=readme_connectors#connectors)

**Engineering draft** · Datasheet A-P14 covers PCBA A-P21. The values below are design targets. Prototype validation is pending.

**[Download the fillable host and panel worksheet](./PCA-003220-00-Host-Panel-Worksheet-A-P01.pdf?raw=true)** (PDF, 2 pages). Save one copy for each host, panel suffix and adapter build. Keep completed copies private.

## Will my panel work?

Check the **input raster** before choosing a video mode. For example, the reference 3ATI LCD has 480 × 480 visible pixels but accepts an 800 × 600 input raster at a typical 40 MHz pixel clock. Use the timing table for your exact panel suffix, including blanking and sync intervals.

| Interface | What to check |
| --- | --- |
| Host · J1 | Match the 22-pin flex pinout and contact orientation. Check the DSI lane count (up to four), RGB666 or RGB888 format and 3.3 V I²C sideband. |
| Video · J3 | The TI SN65DSI84-Q1 feeds one LVDS link. Check the panel’s clock range, bit mapping, pair order and polarity. |
| Power · J4 and J8 | Verify separate 5 V board, 3.3 V LCD logic and nominal 12 V backlight supplies. Check sequencing and inrush before applying power. |
| Mechanical fit | Allow for a 51.10 × 70.00 mm board, 44.00 × 64.00 mm mounting pattern, mated connectors and cable bends. |

## Worked example for a 3ATI display

The host must send the panel’s **800 × 600 active raster**, even though this example displays only **480 × 480** pixels. The bridge converts the interface. The panel determines which part of the incoming image is visible.

| Timing quantity | Horizontal (pixel clocks) | Vertical (lines) |
| --- | ---: | ---: |
| Active input | 800 | 600 |
| Blanking, including sync | 256 | 28 |
| Total | 1,056 | 628 |

At exactly 60 Hz, the pixel clock is **1,056 × 628 × 60 = 39,790,080 Hz** (39.79008 MHz). With the same totals and a 40 MHz clock, the refresh rate is **40,000,000 ÷ 663,168 ≈ 60.317 Hz**. Both clocks fall within the 30–50 MHz range of this example. Confirm the allowed frame rate, individual porches, sync widths, polarity and data enable for the delivered panel. These totals alone cannot define a host video mode.

### Find the visible window

1. Send an unscaled 800 × 600 image with distinct corners and repeated x/y labels across the interior. A cropped image can hide every corner.
2. Record the first and last visible coordinates and check rotation. For a 1:1 unrotated image beginning at (x, y), the last visible pixel should be (x + 479, y + 479).
3. Draw a one-pixel border at those coordinates and check all four edges. Keep unused active pixels black. They are separate from horizontal and vertical blanking.

Record the measured origin in the worksheet. Leave it open until you have checked the actual hardware.

## Choose a backlight control method

The adapter provides enable and PWM signals for daylight and night vision imaging system (NVIS) operation. The panel’s backlight driver regulates LED current.

| If your system uses… | Build | Control path |
| --- | --- | --- |
| An external controller | 1 / 1T | Separate 3.3 V enable and PWM inputs on J6 |
| Host software | 2 / 2T | Direct I²C control of the PWM device at `0x40` |
| An analog dimmer | 3 / 3T | A 0–5 V input on J6 with separate stored daylight and NVIS curves |
| A front-panel knob | 4 / 4T | J9 rotary encoder, push-button mode selection and independent lighting PWM |

Choose the **T** variant for the optional J7 I²C touch connection. Check the touch controller address and host driver support. The [integration guide](https://www.fpd.dev/mipi-dsi-to-lvds-adapter?utm_source=github&utm_medium=referral&utm_campaign=github_mipi_dsi_to_lvds&utm_content=readme_integration_guide) shows the connector locations, dimming curves and mounting clearances.

### Four application examples

| Application | Build | What to verify |
| --- | --- | --- |
| Existing controller with separate DAY and NIGHT outputs | 1 / 1T | Drive DAY enable and PWM on J6 pins 3 and 4, NIGHT on 5 and 6, with 3.3 V logic and pin 2 as return. The external controller must disable both banks, wait for the outgoing light to extinguish, then enable only the requested bank. Measure the dark interval on the installed panel. |
| Software dimmer on an embedded Linux host | 2 / 2T | The host controls the PWM device at `0x40` on the J1 bus. The video bridge uses `0x2C`. Start with both banks off. Verify video, then check one bank at a time. Record measured luminance alongside PWM duty. |
| Instrument panel with a 0–5 V dimmer | 3 / 3T | Reference J6 pin 1 to pin 2. Configure separate 17-point DAY and NVIS curves through the controller at `0x31`. Check both endpoints. **0 V can still produce light.** Use OFF for blanking. |
| Front bezel with an illuminated rotary knob | 4 / 4T | Select J9 through `0x31`. Turn to change brightness and press to change modes. Check host OFF priority and test the knob lamp separately. The display enable gate does not blank the lamp. |

In builds 3 and 4 the PWM device is on the standalone controller’s private bus. Use the controller address from the host. Leave JP2 open in every build. Refer to pages 7–10 of the A-P14 datasheet for the control options.

## Discuss an integration

For a compatibility review, [contact FPD.DEV](https://www.fpd.dev/contactus?utm_source=github&utm_medium=referral&utm_campaign=github_mipi_dsi_to_lvds&utm_content=readme_contact) with your host model, full panel part number, target video mode and preferred dimming method. Use GitHub Issues for public documentation corrections. Keep proprietary drawings and project details out of public issues.

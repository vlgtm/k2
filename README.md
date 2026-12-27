# ZMK config for Sofle (Pro Micro nRF52840 / nice!nano v2)

Build: push to GitHub, then open Actions > Build ZMK firmware > Artifacts.
Flash order: settings_reset first (both halves), then sofle_left and sofle_right.
Left half is the central (USB + Bluetooth host). Right half is the peripheral.

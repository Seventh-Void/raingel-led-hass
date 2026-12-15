# Changelog

## 0.2.1

- Add an integration icon (shown by Home Assistant 2026.3 and later).

## 0.2.0

- Add four microphone-driven music modes (Classic, Roll, Energy, Spectrum) as
  light effects.
- Fix brightness: convert to a 0-100 percentage before sending.
- Keep the Bluetooth connection open instead of disconnecting when idle, and
  reconnect on the next command if the light drops off. The phone app can no
  longer connect while the integration is enabled.

Thanks to Michał Bielawski ([D3X](https://github.com/D3X/raingel-led-hass)) for
these changes.

## 0.1.1

- Initial release.

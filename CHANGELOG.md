# Changelog

## 1.1.0 - 2026-12-13

Minor release for smoother Raspberry Pi carousel motion and simpler deployment.

### Added

- DRV8825 1/32 microstepping, with configurable M0/M1/M2 GPIO pins.
- ARM64 Raspberry Pi Docker image and Docker Compose deployment.

### Changed

- Carousel calibration defaults to 6,400 step pulses per revolution (200 full
  steps/revolution at 1/32 microstepping).
- Step pulse and homing defaults are adjusted for the higher pulse count.
- Flutter app version is now `1.1.0+2`.

### Upgrade notes

- Connect DRV8825 M0, M1, and M2 to BCM GPIO 17, 22, and 26 respectively.
  The application drives all three HIGH to select 1/32 microstepping.
- Update existing Pi configs to `steps_per_revolution: 6400` and the new mode
  GPIO settings before operating the carousel. Recalibrate and verify the
  carousel under supervision; microstepping improves smoothness and command
  resolution, but does not guarantee equivalent absolute-position accuracy.
- Docker deployment requires 64-bit Raspberry Pi OS and privileged access to
  GPIO/camera devices. See [DEPLOYMENT.md](DEPLOYMENT.md).

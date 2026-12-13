# Deployment

## Raspberry Pi Quick Automated Setup

Clone the repository and run the automated installer on the Raspberry Pi:

~~~bash
git clone https://github.com/heyariyan/ai-trash-sorter.git
cd ai-trash-sorter/raspberry-pi
sudo chmod +x setup.sh
sudo ./setup.sh
~~~

The installer configures `/opt/ai-trash-sorter`, sets up `.venv`, copies the model, configures `/etc/ai-trash-sorter/config.json`, and installs & enables the `ai-trash-sorter` systemd service for auto-starting on every Pi boot.

For an existing installation upgrading to 1.1.0, update the stepper wiring and
calibration as described under [Stepper microstepping](#stepper-microstepping)
before enabling the service.

## Docker on Raspberry Pi

The container targets 64-bit Raspberry Pi OS (ARM64). It installs the Pi
`lgpio` and Picamera2 system packages, while Docker Compose grants the
container privileged GPIO/camera access. Use only a trusted image and keep
the Pi on a trusted network.

From the repository root on the Pi:

1. Install Docker Engine and the Docker Compose plugin.
2. Copy `raspberry-pi/config.example.json` to `raspberry-pi/config.json`, then
   set the model paths, Firebase settings, and device-specific GPIO values.
3. Create `model/` and `secrets/`. Copy the model and metadata into `model/`
   as `model.tflite` and `model.json`.
4. If Firebase is enabled, copy its service-account file to
   `secrets/firebase-service-account.json`. The `secrets/` directory is
   git-ignored and mounted read-only into the container.
5. Build and start the container:

~~~bash
docker compose build
docker compose up -d
docker compose logs -f sorter
~~~

The Compose file persists sorter data in the `sorter-data` volume and mounts
the configuration read-only. Stop the service with `docker compose down`.
The container intentionally requires `--confirm-actuators`; clear the
mechanism and provide an emergency power disconnect before running it.

## Stepper microstepping

Version 1.1.0 selects DRV8825 1/32 microstepping by driving M0, M1, and M2
HIGH. The defaults are BCM GPIO 17, 22, and 26. Connect these to the driver
mode inputs (or set alternate free GPIO numbers in the config); do not leave
the mode pins floating. The configured carousel resolution is 6,400 step
pulses per revolution, or 1,600 pulses per quarter-turn for a 200-step motor.

Update old config files with the three `microstep_m*_gpio` values,
`steps_per_revolution: 6400`, and `step_pulse_seconds: 0.001`. Check that the
configured pins do not conflict with other hardware. Test homing and all four
stops with actuator power controlled and the mechanism observed. Fine
microsteps make motion smoother and allow smaller commands; actual mechanical
accuracy still depends on load, motor torque, backlash, and calibration.

### Manual Step-by-Step Alternative:

1. Install Raspberry Pi OS camera support, picamera2, and lgpio.
2. Clone this repository at /opt/ai-trash-sorter.
3. Create `raspberry-pi/.venv`, activate it, and install `pip install -r raspberry-pi/requirements.txt`.
4. Copy `training/models/waste-mobilenet-taco-kaggle-v1.*` to `/opt/ai-trash-sorter/model/model.tflite` and `/opt/ai-trash-sorter/model/model.json`.
5. Copy `raspberry-pi/config.example.json` to `/etc/ai-trash-sorter/config.json`.
6. Put a Firebase service-account JSON in `/etc/ai-trash-sorter/firebase-service-account.json`.
7. Create `/var/lib/ai-trash-sorter`.
8. Enable the systemd service:
~~~bash
sudo install -m 644 raspberry-pi/systemd/ai-trash-sorter.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now ai-trash-sorter
journalctl -u ai-trash-sorter -f
~~~

## Firebase

Enable Realtime Database, Authentication with Email/Password, and Cloud Storage if event images must be viewable in Flutter. Use Firebase Authentication and Realtime Database rules to limit read/write access to authorized operators. The Pi service account must have only the required Realtime Database and Storage access.

Configure Flutter from novi_flutter_app:

~~~bash
dart pub global activate flutterfire_cli
flutterfire configure
flutter pub get
flutter run
~~~

FlutterFire creates platform Firebase settings; they are project identifiers, not a Pi service-account secret. Ensure deviceId in lib/main.dart matches the Pi configuration.

## Recovery

If the service logs homing or movement failure, leave the gate closed, clear the mechanism, correct the physical cause, and request homing from the app or restart the service. The Pi refuses normal movement while its position is unknown.

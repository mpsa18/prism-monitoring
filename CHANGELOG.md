# Changelog

All notable changes to Prism Monitoring are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
semantic versioning.

## [0.2.0] - 2026-12-09

### Added

- Native trends, tag relationships (X–Y, regression) and spectrum (FFT) pages.
- Prism Control API source with auto-discovery of running instances, explicit
  config paths and `instance_name` selection.
- OPC UA, MQTT and built-in demo sources; local alarm threshold rules.
- Built-in SQLite historian with downsampling, retention and per-tag recording.
- Alarm journal with active state, filters, details and a local **Clear log**
  action that does not modify the SCADA journal.
- Preset dashboards with 1–3 columns, trend and X–Y charts, per-line colors,
  normalization, alarm markers and per-tag left/right Y-axis assignment.
- Theme editor with an industrial light palette and `data/theme.toml`.
- Russian and English UI with runtime language switching.
- Background recorder mode: `--hidden`, `--show`, `--quit`, single-instance
  guard and close-to-hide behavior.
- Configurable window size and minimum size for small industrial panels,
  borderless fullscreen at startup and the F12 toggle with a **Windowed mode**
  button.
- English tour configuration compatible with the Prism tour project.
- Deployment, operator, troubleshooting and release documentation.

### Notes

- The application is read-only towards the SCADA: it never writes tags,
  acknowledges alarms or changes the Prism configuration.
- History starts at the utility's first launch; SCADA history is not imported.
- Proprietary license: binary distribution only, source is not public.

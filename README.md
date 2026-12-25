# ha-blueprints

Patched Home Assistant blueprints.

- `sonoff_snzb01m_zha.yaml`: fork of [clagob/sonoff-snzb01m-zha-blueprint](https://github.com/clagob/sonoff-snzb01m-zha-blueprint) (Apache-2.0). Single press now matches `command == single` on any cluster, so buttons 2-4 work.
- `occupancy_lights_off.yaml`: turns off lights and pauses media players in rooms whose occupancy sensors have been clear for a set time.

# ha-blueprints

Patched Home Assistant blueprints.

- `sonoff_snzb01m_zha.yaml`: fork of [clagob/sonoff-snzb01m-zha-blueprint](https://github.com/clagob/sonoff-snzb01m-zha-blueprint) (Apache-2.0). Single press now matches `command == single` on any cluster, so buttons 2-4 work.
- `occupancy_lights_off.yaml`: turns off lights and pauses media players in rooms whose occupancy sensors have been clear for a set time.
- `script/.../announce_on_last_used_satellite.yaml`: says a message on the Assist satellite a person used last, and nothing if none was used within the maximum age.
- `template/.../last_used_satellite.yaml`: sensor holding that satellite; the announce script needs it, as announcements also change a satellite's `last_changed`.

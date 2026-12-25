This is the beta addon for the bleeding edge releases of Frigate. Please reference the [release notes](https://github.com/blakeblackshear/frigate/releases) for breaking changes.

You must create a config file at `/addon_configs/ccab4aaf_frigate-fa-beta/config.yml` ([click here to learn more on how to access this directory](https://docs.frigate.video/configuration/#accessing-add-on-config-dir)).

Frigate brings realtime object detection to any camera video feed supported by FFmpeg. More detailed docs are maintained [here](https://docs.frigate.video).

## Required Dependencies

- MQTT: Frigate communicates with Home Assistant via MQTT

## Backups

Home Assistant backups skip most of the model files that Frigate downloads by itself (semantic search, face recognition, license plate recognition, bird classification and audio transcription) and OpenVINO's compiled model cache. Frigate downloads or rebuilds them after a restore, so it needs internet access then. Everything else in `model_cache`, including your custom classification models and Frigate+ models, is still backed up. If Frigate has no internet access, keep your own copy of `model_cache`.

## Support

Please [open an issue](https://github.com/blakeblackshear/frigate/issues/new/choose) if you need support.

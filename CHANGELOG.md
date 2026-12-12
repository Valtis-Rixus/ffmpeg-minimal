# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com),
and this project adheres to [Semantic Versioning](https://semver.org).

## - 2026-12-12

### Added
- Audio folder encoding for your favorite songs.
- Spatial audio support for single video encoding.
- Spatial audio support for multi-video encoding.
- Ability to encode videos with different resolutions.

### Changed
- Improved spatial audio integration in single video encoding.
- Improved spatial audio integration in multi-video encoding.
- Upmixed audio to the highest number of channels encountered.
- Replaced MP4 container with MKV in the presets for better compatibility.

### Fixed
- Fixed several bugs when trying to encode videos with spatial audio.
- Fixed several bugs when trying to encode videos with different resolutions.

### Removed
- Removed AAC encoding for spatial audio higher than 5.1 channels (unsupported by AAC).

## - 2026-10-26

### Added
- Initial release of `ffmpeg-minimal`.


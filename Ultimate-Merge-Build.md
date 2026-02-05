Latest build for Windows and Linux: https://github.com/Argolein/OrcaSlicer/actions/runs/21671856138

Added features and fixes so far:

- Fixed Windows Installer bug (broken drag & drop and bad performance in general)
- Ported Bambu Studio Improved Interface Layer Feature for mixed materials + added "cooldown" option so that the print temperature gets set at the beginning of the wipe tower:
<img width="441" height="402" alt="image" src="https://github.com/user-attachments/assets/29ea4c97-3f30-4584-83b1-39480d8b4811" />
<img width="658" height="452" alt="image" src="https://github.com/user-attachments/assets/52b8b751-2caa-45ba-a869-d285ba68eaaa" />

- Wipe Tower is added as an EXCLUDE_OBJECT so that Klipper's adaptive mesh bed recognises it
- Wipe Tower fix in general when printing with mixed materials. The Slicer did mix materials in the wiper wall and ignored the set setting (e.g. only PLA, no PETG wipe tower walls)

- Ported Bambu Studio feature "short travel acceleration". The threshold comes from retraction_minimum_travel (extruder/filament setting) 
- Ported and adapted the Bambu Studio filament cooling feature "Consistent Surface layer-cooling logic" (Filament cooling setting)

- Added Sync Option to choose between Sync all or sync filament color only (Preferences -> Online)

- Fixed "AMS" Filament Mapping for tool changers (more than 2 tools)
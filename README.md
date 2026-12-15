<h1 align="center">Movavi Academic - Classroom Video Editing Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-3fb950?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Movavi Academic - video editor for students, screen recorder, caption export, classroom projects</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Movavi Academic on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Setup Assistant</h2>

<p align="center">
  <a href="https://adelza1990.github.io/movavi-academic/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added automatic caption export to SRT and VTT from the timeline, with a language selector in the Export Captions dialog.
* Fixed a crash when importing 4K MP4 recordings longer than 90 minutes into the media bin.
* Improved screen recorder frame pacing so cursor movement stays smooth on 60 Hz displays during window capture.
* Removed the legacy project format option from File > Save As; projects now save only as .mproj.
* Updated the bundled codec pack to resolve playback errors for AV1 files imported from screen recordings.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2.1 | 2026-02-10 | Caption export to SRT/VTT, 4K import fix |
| 2026.1 | 2026-01-14 | Smooth screen recorder pacing, AV1 codec update |
| 2025.4.2 | 2025-11-20 | Timeline zoom presets, batch trim fix |
| 2025.4 | 2025-10-07 | Assignment preset templates, faster proxy generation |
| 2025.3.1 | 2025-08-19 | Audio ducking fix, title preset search |

## Core features

* Edit video and audio on a multitrack timeline with trim, split, and ripple delete.
* Record the screen, webcam, or both together directly into a project.
* Generate captions and export them as SRT or VTT alongside the rendered video.
* Apply built-in title, callout, and transition presets tuned for classroom projects.
* Export to MP4, MOV, AVI, and GIF with presets for common learning platforms.
* Trim, crop, and color correct footage with a histogram and scopes panel.
* Save reusable project templates so students can start from a shared layout.

## Migration from previous versions

Version 2026.2 retires the legacy project file format, so .mproj files created in 2025.x still open but will be converted on first save and cannot be saved back to the old format. Custom title presets stored under the user profile moved to the new Presets folder, and the old Export Captions keystroke was reassigned to open the new dialog.

Before upgrading, run File > Export Settings to a backup folder to keep a copy of your custom presets and export profiles. After installing 2026.2, open Preferences > Import and point it at that backup folder; presets and profiles are restored automatically, and converted projects save in the new format.

## FAQ

### Do captions generated in Movavi Academic work in other editors?

Yes. Caption export writes standard SRT and VTT files that can be opened in most video players and editing tools, including platforms that accept caption sidecar files for uploaded video.
​
### Can the screen recorder capture only a single application window?

Yes. In the recorder, choose Window mode, then pick the application from the list; the recording follows that window and ignores the rest of the desktop, including other open windows.

### What happens to projects saved before version 2026.2?

They open normally and convert to the current .mproj format the first time you save. Keep a copy of the original file if you still need to open it in an older version.

### How are classroom template presets shared between machines?

Export the template from the Presets panel to a single file, then import that file on the second machine through the same panel. Templates carry their title layouts and transitions with them.

## Notes
​
Movavi Academic is a product of Movavi. Windows is a trademark of Microsoft Corporation. Other product names and file format names mentioned in these release notes are trademarks of their respective owners.

<!-- m:1456eace14 -->


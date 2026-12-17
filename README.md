<div align="center">

# SpotifyWidget

**A customizable, transparent desktop media overlay for Windows.**

Keep your currently playing music, playback controls, and audio settings within reach without switching between applications.

[![Download](https://img.shields.io/badge/Download-Latest_Release-1DB954?style=for-the-badge&logo=spotify&logoColor=white)](https://github.com/DarkCreative1/SpotifyWidget/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?style=for-the-badge&logo=windows)](https://github.com/DarkCreative1/SpotifyWidget/releases)
[![License](https://img.shields.io/github/license/DarkCreative1/SpotifyWidget?style=for-the-badge)](LICENSE)

![GitHub Stars](https://img.shields.io/github/stars/DarkCreative1/SpotifyWidget)
![GitHub Downloads](https://img.shields.io/github/downloads/DarkCreative1/SpotifyWidget/total)
![GitHub Release](https://img.shields.io/github/v/release/DarkCreative1/SpotifyWidget)
![GitHub Issues](https://img.shields.io/github/issues/DarkCreative1/SpotifyWidget)
![Last Commit](https://img.shields.io/github/last-commit/DarkCreative1/SpotifyWidget)

[Download](#installation) · [Features](#features) · [Development](#development) · [Contributing](#contributing)

</div>

---

## Overview

SpotifyWidget is an open-source Windows desktop application that provides a transparent, always-on-top media overlay for Spotify.

Built with Electron and native Windows media integrations, it provides convenient access to playback information, media controls, volume management, and customizable audio settings.

The widget does not require a separate Spotify account login or API key.

## Features

| Feature | Description |
|---|---|
| Transparent Overlay | Draggable, always-on-top desktop widget |
| Playback Controls | Play, pause, skip, previous, shuffle, and repeat |
| Volume Management | Adjust Spotify volume directly from the overlay |
| Dynamic Themes | Extract colors from album artwork |
| Audio Equalizer | Optional Equalizer APO integration |
| Audio Boost | Additional audio amplification through Equalizer APO |
| Customizable Interface | Configure size, opacity, colors, and visualizer settings |
| Global Shortcuts | Control media using keyboard shortcuts |
| Smart Positioning | Screen-edge snapping and multi-monitor support |
| Startup Integration | Automatically launch with Windows |
| Persistent Settings | Preserve user preferences between sessions |

## Installation

### Download the Latest Release

The recommended way to use SpotifyWidget is to download the prebuilt Windows executable.

1. Visit the [GitHub Releases](https://github.com/DarkCreative1/SpotifyWidget/releases/latest) page.
2. Download the available Windows executable.
3. Launch Spotify Desktop.
4. Run SpotifyWidget.
5. Customize the overlay through the system tray settings.

### System Requirements

| Requirement | Details |
|---|---|
| Operating System | Windows 10 or Windows 11 |
| Spotify | Desktop application installed and running |
| Node.js | Required only for source development |
| Equalizer APO | Optional, required for audio boost and EQ features |

## Configuration

Right-click the SpotifyWidget system tray icon to access the settings panel.

Available customization options include:

- Overlay scale from 0.7x to 1.8x
- Background opacity and transparency
- Theme colors and album artwork effects
- Audio visualizer settings
- Audio boost and equalizer integration
- Automatic startup with Windows
- Overlay positioning

### Equalizer APO

SpotifyWidget integrates with [Equalizer APO](https://sourceforge.net/projects/equalizerapo/) to provide optional audio processing features.

Equalizer APO is not required for standard playback controls or media information.

Use audio amplification responsibly to avoid clipping, distortion, hearing damage, or damage to audio equipment.

## Development

### Prerequisites

- Windows 10 or Windows 11
- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) — use a supported version compatible with the project dependencies
- npm

### Clone the Repository

```bash
git clone https://github.com/DarkCreative1/SpotifyWidget.git
cd SpotifyWidget
```

### Install Dependencies

```bash
npm install
```

### Run in Development Mode

```bash
npm run dev
```

### Build the Application

```bash
npm run build
```

The build command generates the Windows application using the project's configured packaging process.

## Technology Stack

| Technology | Purpose |
|---|---|
| Electron | Desktop application framework |
| Node.js | Application runtime and system integration |
| JavaScript | Application logic |
| HTML5 | User interface structure |
| CSS3 | Styling and visual effects |
| PowerShell | Windows system-level operations |
| Windows SMTC | Media session information |
| Equalizer APO | Optional audio processing |

## Architecture

SpotifyWidget separates desktop window management, native media integration, persistent settings, and the renderer interface.

```mermaid
flowchart TD
    A[Spotify Desktop] --> B[Windows Media Sessions]
    B --> C[Electron Main Process]
    C <--> D[Preload and IPC]
    D <--> E[Overlay Interface]
    D <--> F[Settings Interface]
    C --> G[Persistent Settings]
    C <--> H[Windows Media Controls]
    C <--> I[Equalizer APO]
```

The main process communicates with Windows media services to retrieve playback information and perform supported media operations.

The renderer process provides the overlay and settings interfaces.

## Project Structure

```text
SpotifyWidget/
├── assets/
│   ├── icon.png
│   ├── tray.png
│   └── promo.png
├── src/
│   ├── main/
│   │   ├── main.js
│   │   ├── nowPlaying.js
│   │   ├── mediaControl.js
│   │   ├── volumeControl.js
│   │   ├── apoController.js
│   │   └── store.js
│   ├── preload/
│   └── renderer/
│       ├── overlay.html
│       ├── overlay.css
│       ├── overlay.js
│       ├── settings.html
│       ├── settings.css
│       └── settings.js
├── package.json
├── LICENSE
└── README.md
```

## Troubleshooting

| Issue | Suggested Solution |
|---|---|
| No media information appears | Make sure Spotify Desktop is running and playing music |
| Overlay is not visible | Check the system tray and overlay settings |
| Audio boost is unavailable | Verify that Equalizer APO is installed and configured |
| Settings are not applied | Restart the widget and check your configuration |
| Dependency installation fails | Verify Node.js compatibility and review npm output |
| Build fails | Check the build logs and report reproducible issues |

## Roadmap

Potential future improvements include:

- [ ] Improve native Windows media integration
- [ ] Optimize CPU and memory usage
- [ ] Improve startup performance
- [ ] Expand theme customization
- [ ] Improve accessibility
- [ ] Add additional visualizer styles
- [ ] Expand multi-monitor support
- [ ] Add automated unit and integration tests
- [ ] Configure GitHub Actions CI
- [ ] Automate Windows release builds
- [ ] Improve developer documentation
- [ ] Expand compatibility with other media applications

## Contributing

Contributions are welcome from developers of all experience levels.

You can contribute by:

- Reporting bugs
- Suggesting improvements
- Optimizing application performance
- Improving Windows integration
- Creating new themes
- Writing automated tests
- Improving documentation
- Submitting pull requests

### Contribution Workflow

1. Fork the repository.
2. Clone your fork.
3. Create a feature branch:

```bash
git checkout -b feature/your-feature
```

4. Implement and test your changes.
5. Commit your changes:

```bash
git commit -m "feat: describe your changes"
```

6. Push your branch:

```bash
git push origin feature/your-feature
```

7. Open a pull request.

Keep changes focused and include a clear explanation of the problem being addressed.

## Issues and Feedback

- [Report a Bug](https://github.com/DarkCreative1/SpotifyWidget/issues/new)
- [Request a Feature](https://github.com/DarkCreative1/SpotifyWidget/issues/new)
- [Browse Issues](https://github.com/DarkCreative1/SpotifyWidget/issues)
- [Browse Pull Requests](https://github.com/DarkCreative1/SpotifyWidget/pulls)

When reporting an issue, include your Windows version, application version, reproduction steps, expected behavior, and relevant error messages.

## Privacy

SpotifyWidget uses local Windows media integrations to retrieve playback information.

A separate Spotify API key or account authentication is not required for the widget's documented functionality.

Review the source code and third-party dependencies for additional information about application behavior.

## License

This project is licensed under the **GNU General Public License v3.0**.

See the [LICENSE](LICENSE) file for the complete license terms.

## Disclaimer

SpotifyWidget is an independent, community-developed project.

It is not affiliated with, endorsed by, or sponsored by Spotify AB.

Spotify and its associated trademarks belong to their respective owners.

## Author and Maintainer

**DarkCreative**

Open Source Developer & Maintainer

- GitHub: [@DarkCreative1](https://github.com/DarkCreative1)
- Website: [darkcreative.xyz](https://darkcreative.xyz)

---

<div align="center">

If you find SpotifyWidget useful, consider starring the repository or contributing to its development.

**Built for music lovers and desktop enthusiasts.**

</div>

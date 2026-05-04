# ErgoDox Infinity Web Configurator

A web-based keymap editor for the ErgoDox Infinity keyboard that allows real-time editing and flashing without command-line tools.
n## About This Project

This is a **visual keymap editor GUI** that makes it easy to customize your ErgoDox Infinity without needing the QMK CLI or C knowledge.

**Problem it solves:**
- QMK command-line workflow is intimidating for non-developers
- Editing C keymap files is error-prone
- No visual feedback while editing
- Flashing requires dfu-util knowledge

**Solution:**
- Drag-and-drop or click-to-edit keymap interface
- Real-time visual preview of all layers
- One-click build and flash
- Save/load profiles locally

**Best for:** Users who want to customize their ErgoDox Infinity without command-line tools.

**Status:** In active development (Phase 1 - MVP foundation)

**Related:** See ergodox-firmware for the base QMK firmware that this tool configures.

## Overview

This project aims to create a user-friendly web interface to:
- **Edit keymaps visually** - Click keys to remap them
- **Preview layers** - See all 5 layers at a glance
- **Flash firmware** - Build and flash directly from the browser
- **Save/Load profiles** - Export and import custom keymaps
- **No command-line needed** - GUI-first approach

## Architecture

```
frontend/                  # React/Vue web UI
├── components/           # Keyboard layout, layer editor, etc.
├── styles/              # CSS for layout visualization
└── index.html

backend/                  # Node.js/Python server (optional for building)
├── builder/             # QMK build wrapper
├── flasher/             # dfu-util wrapper
└── api/                 # REST endpoints

firmware/                # QMK keymap templates
├── templates/          # Base keymap structures
└── macros.h            # Macro definitions

docs/
├── ARCHITECTURE.md     # Design decisions
├── API.md             # Backend API spec
└── FIRMWARE_PROTOCOL.md # How frontend talks to keyboard

## Feature Set

### Phase 1 (MVP)
- [ ] Visual keymap editor
- [ ] Layer switching interface
- [ ] Export keymap as C code
- [ ] Local firmware building (requires QMK CLI installed)
- [ ] Flash via dfu-util

### Phase 2
- [ ] Save/load profiles to browser localStorage
- [ ] Drag-and-drop key assignment
- [ ] Macro editor
- [ ] Layer naming
- [ ] Keyboard visualization with current key preview

### Phase 3
- [ ] Cloud sync (save profiles to account)
- [ ] Preset library (gaming, productivity, Diablo 4, etc.)
- [ ] Real-time keyboard connection detection
- [ ] Live key testing (press keys, see them register)
- [ ] Firmware version detection

## Getting Started

### Prerequisites
- Node.js 14+ (for web server)
- QMK CLI installed locally
- dfu-util (for flashing)
- Modern web browser (Chrome, Firefox, Safari, Edge)

### Installation

```bash
git clone https://github.com/bsohm2/ergodox-web-configurator.git
cd ergodox-web-configurator

# Install dependencies
npm install

# Start dev server
npm run dev

# Navigate to http://localhost:3000
```

## Usage

1. **Open the app** at http://localhost:3000
2. **Select a profile** (Default, Gaming, Diablo 4)
3. **Click a key** to edit it
4. **Choose new key** from dropdown or search
5. **Preview** the change on the visual keyboard
6. **Build & Flash** when ready (requires hardware in bootloader mode)

## Technical Details

### Key Components

**Keyboard Layout**
- 7 columns per side + thumb clusters
- Responsive SVG layout
- Live key highlighting

**Layer System**
- 5 layers (Default) / 4 layers (Gaming/Diablo4)
- Layer toggle buttons
- Transparent key support

**Keymap Parser**
- Parses existing QMK keymaps
- Generates new C code
- Preserves macros and layer definitions

### Build Process

1. Generate keymap C file from editor state
2. Copy to QMK firmware directory
3. Run `qmk compile -kb ergodox_infinity -km [profile]`
4. Output `.bin` file for flashing

### Flash Process

1. Detect DFU device (keyboard in bootloader)
2. Run `dfu-util -D [firmware.bin]`
3. Verify flash success
4. Display completion message

## Project Structure

```
.
├── README.md                    # This file
├── package.json
├── webpack.config.js
├── src/
│   ├── index.js
│   ├── App.jsx
│   ├── components/
│   │   ├── KeyboardLayout.jsx   # SVG keyboard visualization
│   │   ├── LayerEditor.jsx      # Layer selection/editing
│   │   ├── KeySelector.jsx      # Key picker dropdown
│   │   ├── ProfileManager.jsx   # Load/save profiles
│   │   └── FlashPanel.jsx       # Build & flash controls
│   ├── services/
│   │   ├── keymapParser.js      # Parse QMK keymaps
│   │   ├── keymapGenerator.js   # Generate C code from editor state
│   │   ├── qmkBuilder.js        # Invoke QMK CLI
│   │   └── dfu.js               # Invoke dfu-util
│   ├── data/
│   │   ├── keycodes.json        # Complete QMK keycode reference
│   │   ├── layouts.json         # Keyboard layout definitions
│   │   └── profiles/            # Default keymaps (default, gaming, diablo4)
│   └── styles/
│       ├── main.css
│       ├── keyboard.css
│       └── editor.css
├── firmware/
│   ├── templates/
│   │   ├── default.c            # Template for default profile
│   │   ├── gaming.c             # Template for gaming profile
│   │   └── diablo4.c            # Template for Diablo 4 profile
│   └── config_template.h        # Config template
└── docs/
    ├── ARCHITECTURE.md
    ├── API.md
    ├── FIRMWARE_PROTOCOL.md
    └── DEBUGGING.md
```

## Development

### Adding a New Keycode

1. Update `src/data/keycodes.json`
2. Test in the editor
3. Verify it generates correct C code

### Adding Support for New QMK Versions

1. Update QMK version in `package.json`
2. Update keycode reference in `src/data/keycodes.json`
3. Test build/flash process
4. Update `docs/COMPATIBILITY.md`

## Known Limitations

- Requires QMK CLI and dfu-util installed locally
- Cannot edit firmware without rebuilding
- No live-update via USB (requires flashing)
- ErgoDox Infinity specific (not portable to other keyboards)

## Future Enhancements

- [ ] Electron app for easier distribution
- [ ] USB live-update protocol (custom firmware feature)
- [ ] Online build service (no local QMK required)
- [ ] Community keymap sharing
- [ ] Macro video recording
- [ ] Performance profiler (identify slow layers)

## Contributing

Contributions welcome! Please:
1. Fork the repo
2. Create a feature branch
3. Submit a pull request with description

## License

MIT

## Resources

- [QMK Documentation](https://docs.qmk.fm/)
- [ErgoDox Infinity on GitHub](https://github.com/qmk/qmk_firmware/tree/master/keyboards/input_club/ergodox_infinity)
- [QMK Keycode Reference](https://docs.qmk.fm/keycodes)
- [DFU-util Documentation](http://dfu-util.sourceforge.net/)

## Roadmap

**Completed:**
- Project structure

**In Progress:**
- Frontend layout design
- Keymap parser

**Planned:**
- Backend API
- QMK build integration
- Flash functionality
- Test suite

## Contact & Support

Issues? Questions? Open a GitHub issue or reach out.


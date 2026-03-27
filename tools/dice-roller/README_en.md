# Dice Roller

An interactive dice rolling program supporting popular tabletop gaming rules.

## Features

### 🎲 Dice Type Support
- **COC (Call of Cthulhu) Rules**: 100-sided die (d100)
- **DND (Dungeons & Dragons) Rules**: 20-sided die (d20)
- Quick switching between different dice types

### 🎯 Rolling Methods
- **Single Roll**: Click button to roll once
- **Multiple Rolls**: Set roll count (1-100 times), complete multiple rolls at once
- Real-time display of rolling progress and results

### ✨ Animation Effects
- Smooth dice rolling animation
- Dynamic number changing effects
- Option to skip animation and view results directly
- **Animation settings are automatically saved** and persist across visits

### 📊 Results Display
- Clear display of each roll result
- Complete results list for multiple rolls
- Automatic statistics calculation:
  - Sum
  - Average
  - Minimum
  - Maximum

## How to Use

1. **Select Dice Type**: Click COC or DND button at the top to choose dice type
2. **Set Roll Count**: Enter the number of rolls you want (1-100) in the input field
3. **Animation Settings**: Check "Skip animation" to view results directly, or uncheck to show animation effects
4. **Start Rolling**: Click the "Roll Dice" button to begin
5. **View Results**:
   - Single roll: Result displays directly in the large number area
   - Multiple rolls: Results list and statistics appear below

## Technical Implementation

- **Pure Frontend**: HTML + CSS + JavaScript
- **Responsive Design**: Perfect support for desktop and mobile devices
- **Local Storage**: Uses localStorage to save user animation preferences
- **No Dependencies**: No additional libraries or frameworks required
- **Ready to Use**: Simply open `index.html` in a browser

## Browser Compatibility

Supports all modern browsers:
- Chrome / Edge (latest version)
- Firefox (latest version)
- Safari (latest version)
- Mobile browsers

## Quick Start

Simply open the `index.html` file in your browser to start using, no installation or configuration needed.

```bash
# If you have a local server
cd tools/dice-roller
python -m http.server 8000
# Then visit http://localhost:8000
```

Or just double-click the `index.html` file to open it in your browser.

## License

This project follows the main repository's license.

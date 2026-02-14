# QR Code Generator

A standalone, user-friendly QR Code Generator built with pure HTML, CSS, and JavaScript. Generate customizable QR codes instantly in your browser without any server-side dependencies.

## Features

- **Text and URL Support**: Generate QR codes from any text or URL
- **Customizable Size**: Choose from 4 different sizes (128px to 512px)
- **Color Picker**: Customize QR code color with an intuitive color picker
- **Real-time Updates**: QR code updates instantly when you change the color
- **Download Functionality**: Save generated QR codes as PNG images
- **Modern UI**: Beautiful gradient design with smooth animations
- **No Dependencies**: Runs entirely in the browser, no installation required
- **Privacy-Focused**: All processing happens locally in your browser

## How to Use

1. **Open the file**: Simply open `qr_generator_standalone.html` in any modern web browser
2. **Enter your data**: Type any text or URL in the input field
3. **Customize (Optional)**:
   - Select your preferred size from the dropdown
   - Choose a color using the color picker
4. **Generate**: Click the "Generate QR Code" button
5. **Download**: Click the "Download QR Code" button to save your QR code as a PNG file

## Browser Compatibility

This QR Code Generator works on all modern browsers:
- Chrome (recommended)
- Firefox
- Safari
- Edge
- Opera

## Technical Details

- **QR Code Library**: Uses QRCodeJS library from CDN
- **Error Correction Level**: High (H) - can sustain up to 30% damage
- **Output Format**: PNG image format
- **Responsive Design**: Works on desktop and mobile devices

## File Structure

```
QR-Code-Generator/
├── qr_generator_standalone.html   # Main application file (standalone)
├── README.md                       # This file
├── Techstack.txt                   # Technology stack details
└── project_overview.txt            # Project overview
```

## Customization

The application is built as a single HTML file containing all CSS and JavaScript inline. You can easily customize:

- **Colors**: Modify the gradient background in the CSS section
- **Sizes**: Add or modify size options in the size selector
- **Styling**: Adjust the CSS variables for fonts, spacing, and colors
- **Default Values**: Change default color (#000000) or size (256px)

## Features Explained

### Real-time Color Updates
When you change the color picker, the QR code automatically regenerates with the new color without needing to click "Generate" again.

### High-Quality Output
QR codes are generated with high error correction level (H), meaning they can be partially damaged or obscured and still be scannable.

### Local Processing
All QR code generation happens in your browser. No data is sent to any server, ensuring complete privacy.

## License

This project is open source and free to use for personal and commercial purposes.

## Support

For issues, questions, or suggestions, please create an issue in the project repository.

---

**Made with ❤️ by Sivam**

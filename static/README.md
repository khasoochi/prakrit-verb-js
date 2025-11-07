# Prakrit Verb Conjugation - Static Website

This is a fully static HTML/CSS/JavaScript version of the Prakrit Verb Conjugation application. It can be hosted on any static web hosting service without requiring a backend server.

## Features

- **Complete Client-Side Processing**: All verb conjugation logic runs in the browser
- **Dual Script Support**: Works with both Devanagari and Harvard-Kyoto (HK) transliteration
- **Multi-Dialect Support**: Maharashtri, Shauraseni, and Magadhi dialects
- **All Tenses**: Present, Past, Future, and Imperative
- **Voice Support**: Active and Passive voices
- **Export Functions**: Copy to clipboard and CSV export
- **No Build Required**: Single HTML file with everything embedded

## Technology Stack

- **HTML5/CSS3**: Modern responsive design
- **Vanilla JavaScript**: No frameworks required
- **Custom Transliteration Engine**: Built-in Harvard-Kyoto ↔ Devanagari transliteration (no external dependencies)
- **Font Awesome**: Icons (loaded from CDN)
- **Google Fonts**: Noto Sans Devanagari, Playfair Display, Lora (loaded from CDN)

## Files

- `index.html` - Complete standalone application (can be opened directly in a browser)
- `README.md` - This file

## Usage

### Option 1: Open Directly in Browser

Simply double-click `index.html` or open it in any modern web browser. All functionality works without a server.

### Option 2: Serve Locally

For development or testing with a local server:

```bash
# Using Python 3
python3 -m http.server 8000

# Using Node.js
npx http-server -p 8000

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000/index.html`

## Deployment

This application can be deployed to any static hosting service:

### GitHub Pages

1. Push the `static` folder to a GitHub repository
2. Enable GitHub Pages in repository settings
3. Select the appropriate branch and folder

### Netlify

1. Drag and drop the `static` folder to Netlify
2. Or connect your Git repository for continuous deployment

### Vercel

```bash
cd static
vercel --prod
```

### AWS S3

```bash
aws s3 sync static/ s3://your-bucket-name/ --acl public-read
```

### Cloudflare Pages

1. Connect your Git repository
2. Set build output directory to `static`
3. No build command needed

## How It Works

### Transliteration

The application uses a custom-built transliteration engine to convert between Devanagari and Harvard-Kyoto scripts. The engine handles:
- Consonant-vowel combinations with proper matras (vowel marks)
- Aspirated consonants (kh, gh, ch, jh, th, dh, ph, bh, etc.)
- Independent vowels vs dependent vowel matras
- Virama (halant) for consonant clusters
- Special characters (anusvara ं, visarga ः)
- The underscore character for removing inherent 'a' sound

The conversion follows standard Harvard-Kyoto transliteration conventions used in Indological studies.

### Conjugation Engine

The conjugation logic is a direct port of the Python Flask application to JavaScript:

1. **Script Detection**: Automatically detects if input is Devanagari or Harvard-Kyoto
2. **Root Processing**: Applies phonological rules based on verb root endings
3. **Stem Generation**: Creates possible stems based on vowel/consonant endings
4. **Affix Application**: Applies person/number/tense/dialect-specific affixes
5. **Result Formatting**: Outputs forms in both scripts simultaneously

### Linguistic Rules Implemented

- Vowel-ending roots (i/I → e, u/U → o) with probabilistic application
- Passive voice transformations (ijja, Ia infixes)
- Dialect-specific variations:
  - Maharashtri: _i/e forms in 3rd person
  - Shauraseni: di/de forms in 3rd person
  - Magadhi: zi/ze forms in 2nd person
- Mood distinctions (Indicative vs Imperative)
- Vowel shortening before conjunct consonants (optional)
- Special rules for first person singular/plural forms

## Browser Compatibility

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support (iOS 12+)
- Opera: ✅ Full support

All modern browsers with ES6 support are compatible.

## Offline Usage

The application requires an internet connection on first load to fetch:
- Font Awesome icons
- Google Fonts

The transliteration engine is built-in and works offline. To make the entire application fully offline-capable, you would need to:
1. Download Font Awesome and Google Fonts locally
2. Update the `<link>` tags to point to local files

## Credits

- **Original Application**: Created by [Vyom A. Shah](https://svyoma.github.io/about)
- **Flask to Static Port**: Maintains all original functionality with custom transliteration engine

## License

MIT License - Same as the original Flask application

## Related Tools

- [Prakrit Noun Form Generator](https://prakrit-noun-app.onrender.com/)
- [Prakrit Verb Form Analyzer](https://prakrit-verb-parser.onrender.com/)

## Support

For issues or questions about the static version, please refer to the main repository or contact the original author.

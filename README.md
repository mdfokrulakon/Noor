# Noor

**Noor** (নূর) is a responsive, multilingual Quran and Muslim lifestyle guide. It presents Quran verses by everyday themes and includes Hadith, duas, Salah and fasting guidance, a tasbih counter, daily routines, and Islamic reference sections in Arabic, English, and Bangla.

The project is a dependency-light, static web application. It can be deployed directly to Vercel or any static hosting provider.

## Features

- Quran verses organized by feelings and daily situations
- Arabic, English, and Bangla text
- Mishary Rashid Alafasy verse recitation
- Imam Nawawi's Forty Hadith collection
- Daily routine checklist
- Tasbih counter
- Salah and fasting guide
- Prophet, Caliph, Imam, 99 Names, Kalima, and Dajjal/Fitnah reference sections
- Responsive navigation and standalone PWA manifest

## Tech stack

- Plain HTML, CSS, and JavaScript
- Node.js build script
- Vercel static deployment
- Amiri Quran, Playfair Display, and Hind Siliguri fonts

## Run locally

No install step is required to serve the existing static site.

```bash
npx serve public
```

To prepare the recitation audio files first:

```bash
npm install
npm run build
npx serve public
```

The build script downloads Mishary Alafasy audio into `public/audio`. If a download fails, the application falls back to streaming the recitation from the remote source.

## Deploy to Vercel

1. Push this repository to GitHub.
2. Import the repository in Vercel.
3. Keep `public` as the output directory.
4. Deploy the project.

Vercel runs `npm run build` automatically, and `vercel.json` configures `public` as the static output directory.

## Project structure

```text
.
├── public/
│   ├── index.html       # Application markup, styles, and behavior
│   ├── data.json        # Multilingual verse and theme data
│   ├── manifest.json    # PWA metadata
│   └── audio/           # Optional downloaded recitations
├── download-audio.mjs   # Audio download build script
├── package.json
└── vercel.json
```

## Sources and attribution

- Quran Arabic text and Bangla and English translations are sourced from [Quran API](https://github.com/fawazahmed0/quran-api).
- Arabic text uses Uthmani Hafs.
- English text is by M. Pickthall.
- Bangla text is by Muhiuddin Khan.
- Recitation is by Mishary Rashid Alafasy, downloaded from [EveryAyah](https://everyayah.com/).

Theme grouping is provided as a reading aid and is not a prescribed Sunnah. Before production use, the Quran translations and all religious guidance should be reviewed by qualified scholars. Usage and redistribution terms for the translations and recitation must also be checked.

## License

The source code in this repository is licensed under the [MIT License](LICENSE).

The MIT License applies to original code in this project. It does not replace any separate rights or licenses that may apply to Quran text, translations, Hadith texts, recitations, fonts, or third-party materials.

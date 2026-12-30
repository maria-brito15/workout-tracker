# Workout Tracker

[Português](README.md) · **English**

A web app for logging strength training: free, with no account and no data collection. It came from the lack of simple, free options.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?logo=pwa&logoColor=white)

**Demo:** https://minimalistic-workout-tracker.netlify.app

![App preview](assets/preview.jpg)

## Features

- Exercise library with last weight, personal record, warm-up, notes and tags
- Reusable routines
- Logging of sets (warm-up, normal or to failure) and cardio
- Exercise details available during the workout
- Rest timer inside the workout and in its own tab
- Export, import and deletion of all data, in JSON
- Light and dark theme, installable on your phone

## Tech stack

| Layer | Choice |
|---|---|
| Interface | HTML and CSS, with a mobile-first layout |
| Logic | JavaScript in ES6 modules, no dependencies |
| Storage | `localStorage` |
| App | Web manifest and service worker |
| Hosting | Netlify |

## Getting started

Use the [online version](https://minimalistic-workout-tracker.netlify.app) or run it locally:

```bash
git clone https://github.com/maria-brito15/workout-tracker.git
cd workout-tracker
```

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`. The project uses ES6 modules, which browsers don't load when the file is opened directly, so a local server is needed.

To install it on your phone, use "Add to Home Screen" in the browser menu.

## Project structure

```
index.html               # the app
about-us.html, contact.html, privacy-policy.html
scripts/
├── main.js              # startup
├── library.js           # exercise library
├── presets.js           # routines
├── workouts.js          # workout logging
├── timer.js             # timers
├── tags.js              # tags and filters
├── state.js, storage.js # state and localStorage
├── import-export.js     # data backup and restore
├── ui.js, theme.js      # interface and theme
└── sw.js                # service worker
styles/                  # styles
```

## Contributing

Report problems in the [issues](https://github.com/maria-brito15/workout-tracker/issues) or send a pull request.

## License

Apache 2.0. See the [LICENSE](LICENSE) file. If you use or modify the code, please credit it with a link to this repository.

---

Developed by [Maria Brito](https://dudabrito.netlify.app/)

If this tool helped you, [buy me a coffee on Ko-fi](https://ko-fi.com/dudapbrt) ☕

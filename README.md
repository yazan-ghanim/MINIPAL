# MINIPAL

Multilingual 3D cultural tourism, trip planning and shared exploration.

## Download and run

1. Download `MINIPAL-source.zip` and **all** `MINIPAL-assets-*.zip` files from this repository.
2. Extract every archive into the same folder. They combine into one `MINIPAL` project folder. Keep the `public/assets` folders in place.
3. Install Node.js 18 or newer.
4. Open a terminal in the extracted `MINIPAL` folder and run:

```sh
npm ci
npm run build
npm start
```

Open http://127.0.0.1:5180. Windows users can also double-click `START_WINDOWS.bat`.

The complete project README and asset credits are inside `MINIPAL-source.zip`.
Archives exclude installed dependencies, generated builds, caches and private environment files. `.env.example` contains no API key. The core experience runs without a Gemini key; optional live AI requires a private server-side `.env` file.

The archives are separated to fit GitHub's browser upload size limit.

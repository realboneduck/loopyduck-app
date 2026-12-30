# Third-party software

loopyduck is licensed under the GNU AGPL v3 or later with additional terms (see `LICENSE` and `NOTICE.md`). It uses the following, which keep their own licenses.

## Bundled

- **three.js** r128, MIT License, Copyright 2010-2021 three.js authors. Included unmodified at `public/vendor/three.min.js`. https://github.com/mrdoob/three.js
- **mp4-muxer** 5.2.2, MIT License, Copyright (c) 2023 Vanilagy. Puts a video into an MP4 file. Included at `public/vendor/mp4-muxer.js`, unmodified except for a license line added at the top. https://github.com/Vanilagy/mp4-muxer

## Loaded from a CDN when you use a feature that needs it

These are not part of this repository. Your browser downloads them the first time you use the feature, and the app works without them otherwise.

| Library | Used for | License | Loaded from |
| --- | --- | --- | --- |
| **three.js** r128 | the 3D view in the single-file build only (the web build bundles it) | MIT | cdnjs |
| **pdf.js** 3.11.174 | reading text out of PDF files | Apache-2.0 | cdnjs |
| **tesseract.js** 5.1.1 | reading text out of photos | Apache-2.0 | cdnjs (its worker script from jsDelivr) |
| **tesseract.js-core** (the recognition engine, WebAssembly) | photo reading | Apache-2.0 | jsDelivr |
| **English language data** (`eng.traineddata`) | photo reading | Apache-2.0 | jsDelivr |
| **mp4-muxer** 5.2.2 | putting a video into an MP4 file, only if the bundled copy can't load | MIT | jsDelivr |

Photos are processed inside your browser. They are not uploaded anywhere; only the library and language files above are downloaded.

The license names above are as published by each project. Check them again before you redistribute any of these files yourself.

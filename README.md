# UI Shelf

Browse the gallery at https://uishelf-studio.vercel.app. Each detail page includes an interactive preview, a downloadable project and its public prompt.

## Run locally

Install Node.js and Python 3. From the repository root run:

    npm ci
    python3 scripts/clone-sites/restore.py
    npm run dev

The restore step downloads the 20 captured demos from Google Drive and checks their SHA-256 digests. Allow several gigabytes of disk space. On Windows use the installed Python launcher in place of python3. Use npm run build for a production build.

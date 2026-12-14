# NEXA AI

Arabic RTL AI voice and writing studio. The complete source package is stored in [`NEXA-AI-Project.zip`](./NEXA-AI-Project.zip).

## Live site deployment
The GitHub Actions workflow extracts the package, runs static verification, and deploys it to GitHub Pages. For the first deployment, set **Settings → Pages → Build and deployment → Source → GitHub Actions**.

## App setup
After opening the site, go to **الإعدادات والربط** and enter your own Gemini API key from https://aistudio.google.com/api-keys. The key is not stored in this repository. The browser calls Google directly, so this is a personal Bring-Your-Own-Key static deployment, not a secured multi-user SaaS backend.

See the README inside the ZIP for feature details, privacy and limits.

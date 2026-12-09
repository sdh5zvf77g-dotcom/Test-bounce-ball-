# 🌍 AI World – Hunters & Animals

A browser-based ecosystem simulation. Humans must hunt deer and rabbits to survive;
animals graze on regrowing grass, flee from hunters, and reproduce. Watch populations
rise and crash in the live chart.

## Run it with GitHub Pages
1. Create a new GitHub repo and upload `index.html` and `README.md`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then Save.
4. After a minute your world is live at `https://<your-username>.github.io/<repo-name>/`.

## Run locally
Just open `index.html` in a browser. No build step or dependencies.

## Tweak it
Edit the `T` object (speeds, meat value, max energy) and the starting counts in `init()`.
Each creature uses simple AI: hunters chase the nearest prey when hungry, prey flee
hunters and seek out rich grass.

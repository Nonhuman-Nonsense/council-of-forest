# Council of Forest

![Council of Forest](https://github.com/Nonhuman-Nonsense/council-of-forest/blob/main/client/public/council-of-forest-preview.webp?raw=true)

Welcome to the Council of Forest!

What would an ancient pine say about deforestation? How would fishes react to a hydropower plant? Can AI embody the wisdom of a river, a tree, or a reindeer herd?

Through AI, nonhuman entities—trees, fungi, rivers, and animals—gather to deliberate the fate of their shared home. Their voices are shaped by a mix of knowledge systems, including traditional and Indigenous worldviews, ecological science, and data. They are drawn from interviews and conversations with people living in and caring for the Vindelälven-Juhttátahkka biosphere reserve—reindeer herders, forest owners, rewilding organizations, pollinator experts, and cultural workers—each with a deep connection to the land.

Council of Forest functions as an forum where the forest’s inhabitants voice their needs and consider the impact of human activities like logging, rewilding, and climate shifts. Humans are invited to listen, ask questions, and reflect. Each session concludes with a collective statement and a policy recommendation made by the forest. An experiment in ecological thinking and speculative design—exploring how technology can mediate between humans and the more-than-human world.

What does it mean to act in the forest’s best interest? Whose knowledge counts? And what happens when we take nonhuman voices seriously?

## Visit Council of Forest

The project (the code in this repo) is live on [council-of-forest.com](https://council-of-forest.com)

## Who made this?

<a href="https://nonhuman-nonsense.com/"><img src="https://github.com/Nonhuman-Nonsense/council-of-forest/blob/main/logo_nonhuman_nonsense.gif?raw=true" width="120" /></a>


The project is an initiative by art & design collective [Nonhuman Nonsense](https://nonhuman-nonsense.com/) developed in collaboration with [Biosphere area Vindelälven-Juhttátahkka](https://vindelalvenbiosfar.se/), [Gundega Strauberga](https://www.gundegastrauberga.com/), [Albin Karlsson](https://www.polymorf.se/) and others.

[@nonhuman-nonsense](http://instagram.com/nonhuman_nonsense)

Council of Forest is funded by Vinnova ([ref. nr. 2025-00344](https://www.vinnova.se/en/p/council-of-the-forest)) and is a continuation of the project [Council of Foods](https://github.com/Nonhuman-Nonsense/council-of-foods) which has received funding from the European Union’s [Horizon Europe research and innovation programme under grant agreement 101069990](https://cordis.europa.eu/project/id/101069990).

<a href="https://cordis.europa.eu/project/id/101069990"><img src="https://github.com/Nonhuman-Nonsense/council-of-forest/blob/main/logo_vinnova.png?raw=true" width="200" /></a>


---

# Developer instructions

The app has three parts: the client, the server, and (for physical installations) the talk-button stack in [`button/`](button/).

The client is built on React, and the server on Node.js. They communicate via a Socket.io websocket.

See [Server Documentation](server/README.md) for detailed backend instructions and testing modes.

For physical installations — unattended museum kiosks and presented screenings alike — see
[MUSEUM.md](MUSEUM.md) (app mode, button bridge, staff setup).

For how the live client survives socket drops without lost input, deadlocks, or crashes — and
the pattern any new client-driven socket action should follow — see
[RESILIENCE.md](RESILIENCE.md).

For the testing philosophy — what deserves a test, at what level, and what to delete — see
[TESTING.md](TESTING.md).

### Reading diffs of the prompt files

The prompts in [`shared/prompts/`](shared/prompts/) are JSON, and JSON strings cannot contain
literal newlines — each prompt is stored as one very long line, so `git diff` shows an edited
prompt as a single unreadable change. The repo ships a textconv filter that renders these files
as flattened `path: value` lines with multi-line strings expanded, purely for diffing.
`.gitattributes` is committed, but the driver itself has to be registered once per clone:

```
git config diff.jsonprompt.textconv scripts/json-prompt-textconv.py
```

After that `git diff`, `git show` and `git log -p` on those files are readable. Two caveats:
`--stat` still counts raw lines, and these diffs are for reading only — `git apply`, `git add -p`
and merge conflict resolution still operate on the raw JSON.

### Building

During development, to enable automatic reload on changes

```
cd client
npm i
npm run dev
```

simultaniously in another terminal instance

```
cd server
npm i
npm run dev
```

you should then have the app at [http://localhost:5173](http://localhost:5173) (Vite), proxied to the server on port 3001.

Set `PORT` in `server/.env` to run multiple checkouts side by side (e.g. `PORT=3002` → server 3002, Vite 5174). Docker/production still use port 3001 unless overridden at deploy time.


## Release docker images

From the `server/` folder:

```
npm run release                     # build and push all images
npm run release -- logiqs forest    # only these
npm run release -- --no-push        # only build, to check that it works
```

The images are built on your machine from the code on GitHub, so push and merge first; it doesn't matter which branch you have checked out. Nothing is pushed unless every build succeeds. Pushing needs a `docker login`. The images and their branches are listed in [server/scripts/release.mjs](server/scripts/release.mjs).

To build the code you have checked out instead:

```
npm run docker -- test
npm run push -- test
```

## Database example

The server uses MongoDB to store council meetings, this needs to be running locally for development.

Run MongoDB locally for development, on the same image tag production uses (`mongo:9.0` in the server compose file):

```
docker run -d --name council-mongo --restart unless-stopped -e MONGO_INITDB_ROOT_USERNAME=mongoadmin -e MONGO_INITDB_ROOT_PASSWORD=secret -p 127.0.0.1:27017:27017 -v council-mongo-data:/data/db mongo:9.0
```

The named volume `council-mongo-data` keeps the data when the container is recreated. When production moves to a new tag, pull it and recreate the container with the command above, on that tag. Don't use the untagged `mongo` image: it pulls the newest major version, so local drifts ahead of production.

## Converting transparent videos

To convert transparent videos into web compatible formats, use this tool:

https://rotato.app/tools/converter

### Licence

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc]

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg

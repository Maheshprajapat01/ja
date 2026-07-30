# Dev Container

To open this workspace in the dev container, in VS Code open the Command Palette and choose **Dev Containers: Reopen in Container**.

The dev container is configured in `.devcontainer/devcontainer.json` and uses the official Node.js development image.

Node.js usage
-------------

Install dependencies (in container or locally):

```bash
npm install
```

Run the app:

```bash
npm run start
```

Run with auto-reload (requires `nodemon`):

```bash
npm run dev
```

Lint and format:

```bash
npm run lint
npm run format
```

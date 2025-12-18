# Nodemon Quick Setup

Commands (Windows `cmd.exe`):

- Install nodemon globally:

```
npm install -g nodemon
nodemon -v
```

- Install nodemon locally as a dev dependency:

```
npm install --save-dev nodemon
```

- Run directly with `npx`:

```
npx nodemon src/index
```

- Or use the npm script added to `package.json`:

```
npm run dev
```

Notes:
- `package.json` now has `devDependencies.nodemon` and scripts `start` and `dev`.
- `nodemon.json` in project root watches the `src` folder and restarts on changes.

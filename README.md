# Login

> An early-stage scaffold for a login system with a Node.js / Express backend and a MySQL dependency.

![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?logo=nodedotjs&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## Overview

This repository holds the initial setup of a login application split into a `backend` and a `frontend`. It is at an early stage. The backend dependencies are installed, but the server entry file (`backend/server.js`) is still empty, so the project does not run yet.

## Current Status

| Part | State |
|------|-------|
| `backend/` | npm project with `express`, `cors`, `mysql` and `nodemon` installed. `server.js` exists but is empty. |
| `frontend/` | Recorded as a Git submodule reference (gitlink), but there is no `.gitmodules` file, so its contents are not included in this repository. |

## Tech Stack

From `backend/package.json`:

- **Runtime:** Node.js (CommonJS modules)
- **Web framework:** Express 5
- **Middleware:** CORS
- **Database driver:** `mysql` (MySQL / MariaDB)
- **Dev tooling:** nodemon

## Project Structure

```
login/
├── backend/
│   ├── package.json
│   ├── package-lock.json
│   └── server.js        # entry file (currently empty)
└── frontend/            # submodule reference, contents not included
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) and npm
- A MySQL or MariaDB server (for example, through XAMPP) once database code is added

### Installation

```bash
git clone https://github.com/epsilonnotpstu/login.git
cd login/backend
npm install
```

### Running

There are no npm scripts besides the default `test` placeholder yet. When `server.js` has been implemented, it can be started with:

```bash
node server.js
# or, with auto-reload during development
npx nodemon server.js
```

## Notes

- `backend/node_modules/` was committed in the initial commit. A `.gitignore` is now included so that it is not tracked again. To remove the already-tracked copy from the repository (the files stay on disk), run `git rm -r --cached backend/node_modules`.

## Contributing

This is a personal learning project, but suggestions are welcome. Open an issue or submit a pull request.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Md. Afridi Alom Pranto**
Patuakhali Science and Technology University (PSTU), Bangladesh
GitHub: [@epsilonnotpstu](https://github.com/epsilonnotpstu)

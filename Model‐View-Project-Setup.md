# Tooling

| Tool         | Purpose                                                                                                          | Where    |
|--------------|------------------------------------------------------------------------------------------------------------------|----------|
| **Node.js**  | JavaScript runtime that lets you run JavaScript outside the browser. Required for most modern frontend tooling.  | [NodeJS](https://nodejs.org/en/download)         |
| **npm**      | Node package manager. Used to install and manage JavaScript packages.                                            | [npm](https://nodejs.org/en/download)         | 
| **pnpm**     | Fast and disk-efficient alternative to npm. Preferred package manager for this project.                          | [pnpm](https://pnpm.io/installation)        |
| **Vite**     | Modern frontend build tool for fast development and optimized builds.                                            | npm install         |
| **React**    | JavaScript library for building interactive user interfaces.                                                     | npm install         |
| **Tailwind CSS** | Utility-first CSS framework for quickly building custom designs.                                             | npm install         |
| **Python**       | High-level, general-purpose programming language.                                                            | [Python](https://www.python.org/downloads/)          |
| **Flask**        | Python web framework essential for building web applications.                                                | pip install         |
| **SQLite**      | File-based relational database which does not require a separate database server.                             | [SQLite](https://sqlite.org/)         |
| **DBeaver**        | Interface to interact with SQLite locally.                                                                 | [DBeaver](https://dbeaver.io/download/)         |

# Project Creation

## Create the Frontend React App

Run:

`pnpm create vite@latest`

Prompts:

Project name: frontend

Framework: React

Variant: TypeScript

Navigate into project:

```
cd frontend
pnpm install
```

_Note: This process only has to be performed once. Once the package.json has the dependencies, cloning the repository and running an_ `npm install` _will pull in the correct dependencies to run the project._

## Add Tailwind

Tailwind CSS installation (using version 4.0+) steps (from the [official guide](https://tailwindcss.com/docs/guides/vite)):

`npm install tailwindcss @tailwindcss/vite`

In vite.config.ts:

```
import { defineConfig } from 'vite'
import path from "path"
import react from '@vitejs/plugin-react-swc'
import tailwindcss from '@tailwindcss/vite'

// https://vite.dev/config/
export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
})
```

Add an `@import` to your CSS file that imports Tailwind CSS (index.css).

`@import "tailwindcss";`

## Create the Backend Python App

Use pip (Python's package manager) to install Flask:

`pip install flask`

Create `app.py` for Python Flask entrypoint:

```
from flask import Flask, jsonify

app = Flask(__name__)

# Example route
@app.route('/api/health', methods=['GET'])
def health():
    return jsonify(message="Healthy!")

if __name__ == '__main__':
    app.run(debug=True)
```

Python Version Requirements:

```
flask==2.3.3
flask-cors==4.0.0
python-dotenv==1.0.0
```


# Project Structure

```
model-view/
├── frontend/             # React app (Vite + Tailwind)
│   ├── public/
│   ├── src/
│   ├── index.html
│   ├── package.json
│   └── ...vite, typescript and other config files
├── backend/              # Python Flask app
│   ├── app/
│   │   ├── __init__.py
│   │   ├── routes.py
│   │   └── app.py
│   ├── requirements.txt
│   └── run.py
├── README.md
├── .gitignore
```

* Separation of concerns: UI and backend stay isolated but are still under the same umbrella.
* Ease of use: Only need to clone one repo.
* Shared issues/project boards: Keep tracking features and bugs in one place.
* Simpler deployment setup (at least early on).


# Running Project

React Frontend:

```
cd frontend
npm install
npm run dev
```

Python Backend:

```
cd backend
python -m venv venv
pip install -r requirements.txt
python app.py
```
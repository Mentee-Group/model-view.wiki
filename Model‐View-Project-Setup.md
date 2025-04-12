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

# Project Creation

## Create the Frontend React App

Run:

`pnpm create vite@latest`

Prompts:

Project name: (e.g. model-view-frontend)

Framework: Select React

Variant: TypeScript

Navigate into project:

```
cd model-view-frontend
pnpm install
```


## Add Tailwind

## Create the Backend Python App

# Project Structure

```
model-view/
├── frontend/             # React app (Vite + Tailwind)
│   ├── public/
│   ├── src/
│   ├── index.html
│   ├── package.json
│   └── ...vite and typescript config files
├── backend/              # Python Flask app
│   ├── app/
│   │   ├── __init__.py
│   │   ├── routes.py
│   │   └── ...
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
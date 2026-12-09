# BuyMeCoffee

BuyMeCoffee is a MERN prototype for helping developers showcase their projects and investors discover what people are building. Developers can publish and revise project listings, and investors can browse projects and learn about the people behind them.

## What I worked on

I built parts of the React frontend, including the login flow, login and logout state, project submission and editing, and the project, developer, and investor detail views. I also worked on image uploads and responsive layouts. I built this as part of a team project.

## What you can do

| Developer | Investor |
| --- | --- |
| Create and edit a project listing with an image | Browse the project gallery and open project details |
| Browse the investor directory and view investor profiles | View developer profiles and their projects |
| Edit your developer profile | Edit your investor profile |

## How it works

```mermaid
flowchart LR
    UI["React · pages and forms"] --> API["Express · account and project routes"]
    API --> DB["MongoDB · profiles and listings"]
    API --> Images["Multer · image uploads"]
```

The frontend uses React Router for navigation and Axios for API calls. The backend uses Node.js and Express, with Mongoose models for developers, investors, and projects.

## Run locally

Install Node.js and npm, and start a local MongoDB instance. Create the ignored file `backend/config/secrets.js` with a connection string for your local database.

```js
module.exports = {
  mongo_connection: "mongodb://127.0.0.1:27017/buymecoffee",
};
```

The original deployment URLs are set in the source. For a local run, set `BackendURL` in `src/BackendURL.js` to `http://localhost:8080`. To preview uploaded images locally, set `baseImageUrl` in `backend/server.js` to `http://localhost:8080/images/`.

From the repository root, run the API in one terminal and the React app in another.

```sh
npm --prefix backend ci
npm --prefix backend start
```

```sh
npm ci
npm start
```

Open the app at [localhost:3000](http://localhost:3000). Create a developer account to add a project, then use a separate investor account to browse it.

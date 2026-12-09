# BuyMeCoffee

BuyMeCoffee is a MERN prototype where developers showcase projects and investors discover what people are building. Developers can publish and edit project listings, find investors by industry, and send a pitch by email. Investors can browse projects and see the people behind them.

## What I worked on

As part of the team, I contributed to the overall app design, including how we structured the MongoDB schemas and decided what information to store for developers, investors, and projects. I tested the Express API endpoints to validate their behavior.

On the React frontend, I worked on the login flow, login and logout state, project submission and editing, and the project, developer, and investor detail views. I also worked on image uploads and responsive layouts.

## Features

| Developer | Investor |
| --- | --- |
| Create or edit a listing with a title, industry, description, funding amount, and optional image | Filter the project gallery by industry and open a listing to see its description, funding amount, and owner |
| Filter the investor gallery by industry and view profiles with bios, funding amounts, and past startups | Open developer profiles and browse the projects they’ve published |
| Use **Pitch Me Your Coffee** on an investor profile to open an email draft | Create and update a profile with a bio and optional photo |
| Manage your profile and listings from the developer dashboard | Sign in to a project gallery tailored to the investor role |

Both galleries use a horizontal industry menu on desktop and a dropdown on smaller screens.

## How the frontend, API, and database work together

```mermaid
flowchart LR
    UI["React pages and forms"] <-->|"Axios requests and JSON responses"| API["Node.js + Express routes"]
    API <-->|"Mongoose queries and updates"| DB[("MongoDB · developers, investors, projects")]
    API -->|"Multer writes files; Express serves them"| Images["backend/images/"]
```

React Router maps account, gallery, profile, and project pages. The React components send requests to the Express API with Axios and use the returned JSON to populate cards, detail views, and edit forms. Express routes use Mongoose to read and write the MongoDB collections.

### Publishing and finding a project

1. **Submit.** The developer fills out the project form. If they attach a photo, React sends it to `POST /upload` first. Multer saves the file, and Express returns the URL React will include with the listing.
2. **Store.** React sends the listing to `POST /api/project`. The Express handler creates a project document with the developer’s ID as `ownerId` and adds the new project ID to that developer’s profile. MongoDB stores the image link, and Express serves the image file from `/images`.
3. **Discover.** When an investor chooses an industry, the gallery sends it to `GET /api/project` as a filter. The API queries MongoDB and returns matching listings for React to render. Opening a card fetches that project by ID.

### Accounts and data model

Sign-up creates a developer or investor document. The account routes hash passwords with bcrypt, and the login routes check the submitted password against the stored hash. After a successful login, React takes the user to the gallery for their role.

| Mongoose model | What it stores |
| --- | --- |
| Developer | Account details and password hash, bio, industries, photo link, and IDs of published projects |
| Investor | Account details and password hash, bio, industries, past startups, funding amount, and photo link |
| Project | Title, industry, description, funding amount, photo link, and the developer’s ID |

## Repository layout

| Path | What’s inside |
| --- | --- |
| [`src/`](src/) | React pages, shared components, styles, and API URL configuration |
| [`public/`](public/) | HTML entry point, favicon, and web app manifest |
| [`backend/server.js`](backend/server.js) | Express startup, MongoDB connection, and image upload and serving |
| [`backend/routes/`](backend/routes/) | Account, profile, and project endpoints |
| [`backend/models/`](backend/models/) | Mongoose schemas for developers, investors, and projects |
| [`Assets/`](Assets/) | Project artwork |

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

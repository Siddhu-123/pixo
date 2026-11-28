<a id="readme-top"></a>

<div align="center">

<!-- No screenshot in the repo; the architecture diagram below is the main visual. -->
<h1>Pixo — NFT Marketplace</h1>

<p><b>A React NFT marketplace where users connect a wallet, mint collections and NFTs, and trade them through an Express + MongoDB API.</b><br/>
One connected MetaMask address drives the whole app, from owner profiles to listings and offers.</p>

<p>
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p>
  <img src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-000000?logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/status-prototype-yellow" alt="Status: prototype" />
</p>

</div>

## Highlights

- **Two-process architecture.** A React 18 frontend talks to its own Express REST API on port 5001, which persists users, collections and NFTs through Mongoose.
- **Wallet-driven identity.** The MetaMask address from `window.ethereum` is passed into every route, so the connected account selects the profile and actions shown.
- **Media on disk.** Multer handles NFT, collection, profile and background image uploads and serves them from the filesystem, while structured records live in MongoDB.
- **Image tagging service.** A separate Flask endpoint sends an NFT image to Gemini (`gemini-pro-vision`) and writes the returned tags back to the NFT record.
- **Trading state on the server.** Listing, editing, removing, offering, buying, likes, follows, views and cart changes are all explicit REST routes, not local UI state.

## Features

### Wallet and pages

- **Wallet connection.** MetaMask (`window.ethereum`) supplies the connected address that drives the whole app.
- **Five routes.** Home, account, owner profile, asset detail and collection pages in `App.js`.
- **Dark theme.** Toggled with a `dark-theme` class on `body`.
- **Custom cursor.** A dedicated cursor component plus CanvasJS line graphs for price history on asset and collection pages.

### Creating and managing assets

- **Create records.** Users, collections and NFTs are created through REST routes; images are uploaded through multer and served from disk.
- **Social actions.** Likes, follows, view counts, and cart add/remove and clear-all.
- **Trading actions.** List for sale, edit listing, remove listing, make an offer, accept an offer and buy now.
- **Profile media.** Profile and background image uploads.
- **Seeded data.** Sample users, collections and NFTs in `pixelopolis/src/databaseinfo/`.

### AI tags

- **Gemini tag extraction.** `backend/features_extraction.py` sends an NFT image to Gemini (`gemini-pro-vision`) and stores the returned tags on the NFT record.

## How it works

```mermaid
flowchart LR
  A["MetaMask wallet"] --> B["React app"]
  B --> C["Express API on port 5001"]
  C --> D["MongoDB records"]
  C --> E["Multer disk uploads"]
  B --> F["Flask tag service"]
  F --> G["Gemini vision"]
  F --> D
```

The React app reads the connected address from MetaMask and calls the Express API for users, collections, NFTs and trading actions. Express writes structured records to MongoDB through Mongoose and saves uploaded images to disk with multer. A separate Flask service reads an image, asks Gemini for tags and writes them to the matching NFT record. Both the frontend and backend processes must run for the app to work.

## Progress

| Area / Feature | Status | Notes |
|---|---|---|
| Marketplace UI and routing | ✅ Done | 5 routes in `App.js` |
| User / collection / NFT creation | ✅ Done | REST routes in `backend/server.js` |
| Likes, follows, cart, listings, offers | ✅ Done | One route per action |
| Image uploads | ✅ Done | multer disk storage |
| AI tag extraction from images | ✅ Done | Flask + Gemini script, needs `GOOGLE_API_KEY` |
| Fingerprint-style challenge auth | 🚧 In progress | `/authenticate` accepts any non-empty credentials |
| Deployment | 🚧 In progress | `versel.json` and `gh-pages` config present |

## Quick start

Prerequisites: Node.js, npm, a MongoDB database (Atlas or local), and MetaMask in the browser.

1. Start the backend:

   ```bash
   cd backend
   npm install
   npm start        # nodemon server.js, listens on port 5001
   ```

2. Put your own MongoDB connection string in `backend/server.js` — the current one is committed inline and should be replaced.

3. Start the frontend:

   ```bash
   cd pixelopolis
   npm install
   npm start        # http://localhost:3000
   ```

4. Optional AI tags:

   ```bash
   pip install flask flask-cors google-generativeai pillow pymongo
   export GOOGLE_API_KEY=<your key>
   python backend/features_extraction.py   # serves /process_data
   ```

The frontend calls the API at `http://localhost:5001`, so both processes need to run.

| Variable | Used by | Purpose |
|---|---|---|
| `GOOGLE_API_KEY` | `backend/features_extraction.py` | Gemini vision access for tag extraction |

MongoDB credentials are currently written into `backend/server.js` and `backend/features_extraction.py`; swap them for your own connection string or environment variables before deploying.

<details>
<summary><b>Project structure</b></summary>

```
pixo/
├── backend/               # Express API, Mongoose models, Gemini script
│   ├── models/            # user, collection, nft schemas
│   └── server.js          # all REST routes, port 5001
├── pixelopolis/           # React frontend (CRA)
│   └── src/
│       ├── components/    # homepage, account, collection, card details
│       └── databaseinfo/  # sample users, collections, NFTs
├── package.json           # gh-pages deploy scripts only
└── .gitattributes
```

</details>

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 18 (Create React App), React Router 6 |
| UI | Bootstrap 5, CanvasJS line graphs, Lucide icons (Chart.js, Highcharts, react-dnd and intro.js are installed but unused in `src/`) |
| Backend | Express 4, Mongoose 6, multer, cors, body-parser |
| Database | MongoDB Atlas |
| Wallet | Web3.js and MetaMask |
| AI service | Flask + `google-generativeai` for the image tagging service |

## Known limitations

- The frontend `package.json` sets `homepage` to `https://Siddhu-123.github.io/pixo` and has `gh-pages` deploy scripts; the Pages site is not live at the moment.
- `backend/versel.json` builds `backend/server.js` as a Vercel Node function.
- `backend/requests.rest` still contains leftover `/todos` sample requests that do not match this API.

<p align="right"><a href="#readme-top">Back to top ↑</a></p>

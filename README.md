# Pixo — NFT Marketplace

> A React NFT marketplace where users connect a wallet, mint collections and NFTs, and trade them through an Express + MongoDB API.

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype-yellow)

## At a glance
| | |
|---|---|
| **What** | NFT marketplace UI with its own REST backend for users, collections, NFTs, likes and cart |
| **Stack** | React 18, Express, Mongoose/MongoDB, Web3, Gemini vision API |
| **Status** | Prototype |
| **Run it** | `cd pixelopolis && npm start`, plus `cd backend && npm start` for the API |

## Features
- Wallet connection through MetaMask (`window.ethereum`) — the connected address drives the whole app.
- Routes for home, account, owner profile, asset detail and collection pages.
- Create users, collections and NFTs; images are uploaded through multer and served from disk.
- Likes, follows, view counts, cart add/remove and clear-all.
- List for sale, edit listing, remove listing, make an offer, accept an offer and buy now.
- Profile and background image uploads.
- AI tag extraction: `backend/features_extraction.py` sends an NFT image to Gemini (`gemini-pro-vision`) and stores the returned tags on the NFT record.
- Seeded sample data for users, collections and NFTs in `pixelopolis/src/databaseinfo/`.
- Custom cursor component, and CanvasJS line graphs for price history on asset and collection pages.
- Dark theme toggle handled through a `dark-theme` class on `body`.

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

1. Backend:
   ```
   cd backend
   npm install
   npm start        # nodemon server.js, listens on port 5001
   ```
2. Put your own MongoDB connection string in `backend/server.js` — the current one is committed inline and should be replaced.
3. Frontend:
   ```
   cd pixelopolis
   npm install
   npm start        # http://localhost:3000
   ```
4. Optional AI tags: `pip install flask flask-cors google-generativeai pillow pymongo`, export `GOOGLE_API_KEY`, then run `python backend/features_extraction.py` (serves `/process_data`).

The frontend calls the API at `http://localhost:5001`, so both processes need to run.

## Configuration
| Variable | Used by | Purpose |
|---|---|---|
| `GOOGLE_API_KEY` | `backend/features_extraction.py` | Gemini vision access for tag extraction |

MongoDB credentials are currently written into `backend/server.js` and `backend/features_extraction.py`; swap them for your own connection string or environment variables before deploying.

## Project structure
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

## Tech stack
- React 18 (Create React App), React Router 6
- Bootstrap 5, CanvasJS line graphs, Lucide icons (Chart.js, Highcharts, react-dnd and intro.js are installed but unused in `src/`)
- Express 4, Mongoose 6, multer, cors, body-parser
- MongoDB Atlas
- Web3.js and MetaMask
- Flask + `google-generativeai` for the image tagging service

## Notes
- The frontend `package.json` sets `homepage` to `https://Siddhu-123.github.io/pixo` and has `gh-pages` deploy scripts (the Pages site is not live at the moment).
- `backend/versel.json` builds `backend/server.js` as a Vercel Node function.
- `backend/requests.rest` still contains leftover `/todos` sample requests that do not match this API.

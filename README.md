# MERN E-Commerce Platform

A full-featured e-commerce application built with the **MERN stack** (MongoDB, Express, React, Node.js). The platform supports three distinct user roles with tailored experiences:

- **Buyers** — Browse categories, products, and brands
- **Sellers / Merchants** — Manage their own brand components
- **Admins** — Oversee and control the entire store

---

## Features

- **Backend:** Node.js + Express for RESTful API routing and middleware
- **Database:** MongoDB with Mongoose schemas for data modeling
- **Frontend:** React for component-based UI
- **State Management:** Redux with Redux Thunk for async actions
- **Bundling:** Webpack for module bundling and optimized builds
- **Real-time:** Socket.io for real-time communication
- **Containerization:** Docker and Docker Compose support
- **Deployment:** Ready for Vercel (both client and server)

---

## Demo

- Live application: [mern-store-gold.vercel.app](https://mern-store-gold.vercel.app)
- Admin dashboard demo: [View demo](https://mernstore-bucket.s3.us-east-2.amazonaws.com/admin.mp4)

---

## Getting Started

### Prerequisites

- Node.js >= 14.x
- MongoDB instance (local or Atlas)
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/ahmed-yousef99/Ecommerce-st.git
cd Ecommerce-st

# Install dependencies (root, client, and server)
npm install
```

### Environment Variables

Create `.env` files for both client and server using the provided examples:

- [Frontend ENV example](client/.env.example)
- [Backend ENV example](server/.env.example)

### Database Seed

Seed the database with an initial admin user:

```bash
npm run seed:db [email] [password]
```

> See the seed script for details: [server/utils/seed.js](server/utils/seed.js)

### Start Development

```bash
npm run dev
```

This runs both the client and server in development mode concurrently.

---

## Docker

A `docker-compose.yml` is provided for containerized local development.

```bash
# Build and start containers
docker-compose build
docker-compose up
```

Make sure to update `MONGO_URI` and `JWT_SECRET` in the `docker-compose.yml` file before running.

---

## Deployment

Both the frontend and backend are configured for deployment on **Vercel** from the same repository. When importing the project on Vercel, specify the root directory as `client` for the frontend and `server` for the backend.

- [Client Vercel config](client/vercel.json)
- [Server Vercel config](server/vercel.json)

---

## Tech Stack

| Technology | Description |
|------------|-------------|
| [Node.js](https://nodejs.org/) | JavaScript runtime |
| [Express](https://expressjs.com/) | Web framework |
| [Mongoose](https://mongoosejs.com/) | MongoDB ODM |
| [React](https://reactjs.org/) | Frontend library |
| [Redux](https://redux.js.org/) | State management |
| [Webpack](https://webpack.js.org/) | Module bundler |
| [Socket.io](https://socket.io/) | Real-time engine |
| [Docker](https://www.docker.com/) | Containerization |

---

## Code Formatting

This project uses **Prettier** for consistent code style. To enable format-on-save in VS Code:

1. Create a `.vscode/settings.json` file
2. Install the Prettier extension
3. Add the following configuration:

```json
{
  "editor.formatOnSave": true,
  "prettier.singleQuote": true,
  "prettier.arrowParens": "avoid",
  "prettier.jsxSingleQuote": true,
  "prettier.trailingComma": "none",
  "javascript.preferences.quoteStyle": "single"
}
```

---

## License

[MIT](LICENSE)

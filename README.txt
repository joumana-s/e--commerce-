Full-Stack E-Commerce Project
==============================

About the project
-----------------
This is a full-stack online shop I built for the capstone. On the
frontend you can browse products, filter and search them, look at a
product detail page, add things to a cart and log in. There is also an
admin area where you can add, edit and delete products and categories.
The backend is a REST API built with Node and Express, and it talks to
a PostgreSQL database through Prisma. Authentication uses JWT, and there
is role-based access (regular customer vs admin).

Everything runs with Docker, so you don't have to install anything
yourself besides Docker Desktop.

Technologies used
-----------------
Backend:
- Node.js
- Express
- Prisma ORM + PostgreSQL
- JSON Web Tokens (JWT) for login
- Multer for product image upload

Frontend:
- React (with Vite)
- Axios for API calls
- React Query for data fetching
- React Router for navigation
- Context API for auth and cart state

Other:
- Docker and docker-compose to run the whole thing

How to run it (Docker)
----------------------
1. Install Docker Desktop and make sure it is running.
2. Open a terminal in the project folder.
3. Run:

       docker compose up --build

4. Wait a bit while it builds and starts. The first time it also runs
   the database migrations and seeds some demo data.
5. Open these in your browser:
       Frontend:  http://localhost:3000
       Backend:   http://localhost:5000

To stop it, press Ctrl+C in the terminal, or run "docker compose down".

How to run it without Docker (local dev)
----------------------------------------
- Start your own PostgreSQL database named "ecommerce".
- Backend:
      cd backend
      npm install
      npx prisma generate
      npx prisma migrate deploy
      npm run seed
      npm run dev
- Frontend (another terminal):
      cd frontend
      npm install
      npm run dev
- Open http://localhost:3000

You can copy .env.example in the root, backend and frontend folders to
a real .env file and fill in your own values. The .env files are not
committed to the repo.

Important notes
---------------
- Products, categories, the cart and the two demo accounts are created
  by the seed script, so the shop already has data the first time you
  run it.
- The admin pages are only visible if you are logged in as the admin
  account.
- Product images are uploaded and served from the backend at /uploads.
- PostgreSQL is exposed on port 5433 on your machine (so it doesn't
  fight with a local Postgres on 5432). Inside Docker it uses 5432.

Project URLs
------------
Frontend:            http://localhost:3000
Backend:             http://localhost:5000
Backend health check: http://localhost:5000/api/ping

Test accounts (created by the seed data)
-----------------------------------------
These accounts are generated automatically when the project starts, so
you don't need to create them yourself.

Admin:
    Email:    admin@example.com
    Password: admin123

Customer:
    Email:    customer@example.com
    Password: customer123

How to try it:
- Go to http://localhost:3000/login
- Log in as the admin to open the admin dashboard
  (http://localhost:3000/admin) and manage products.
- Log in as the customer (or sign up a new account) to add products
  to the cart and view it at http://localhost:3000/cart.

Project structure
------------------
backend/   -> Express API, Prisma schema, seed script
frontend/  -> React app (Vite)
docker-compose.yml -> starts db + backend + frontend together

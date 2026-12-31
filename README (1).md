# 🔗 URL Shortener API

A backend REST API that converts long URLs into short, shareable links.
Users can register, log in, create short URLs, view the URLs they have
created, and delete their own links.

Built with **Node.js, Express, PostgreSQL, Drizzle ORM, and JWT
authentication**.

------------------------------------------------------------------------

## ✨ Features

-   **User authentication** --- register and log in using dedicated auth
    routes.
-   **JWT-based authorization** --- protect routes that require a
    logged-in user.
-   **URL shortening** --- generate a short URL from a long URL.
-   **URL redirection** --- redirect a short code to its original URL.
-   **User-specific URL listing** --- retrieve URLs created by the
    authenticated user.
-   **Ownership-based deletion** --- users can delete only URLs that
    belong to them.
-   **PostgreSQL database** --- store user and URL data in a relational
    database.
-   **Drizzle ORM** --- work with the database using a type-safe schema
    and queries.

------------------------------------------------------------------------

## 🧰 Tech Stack

  Category                Technology                Purpose
  ----------------------- ------------------------- ---------------------------------------
  Backend                 Node.js + Express         REST API development
  Database                PostgreSQL                Relational data storage
  ORM                     Drizzle ORM               Type-safe database queries and schema
  Containerization        Docker + Docker Compose   Run PostgreSQL locally
  Authentication          JSON Web Token (JWT)      Secure protected routes
  Password security       bcrypt                    Password hashing
  Environment variables   dotenv                    Load configuration from `.env`
  API testing             Postman                   Manual API testing

------------------------------------------------------------------------

## ✅ Prerequisites

Make sure the following tools are installed:

-   [Node.js](https://nodejs.org/) --- v18 or above recommended
-   [Docker Desktop](https://www.docker.com/products/docker-desktop/)
-   [Postman](https://www.postman.com/)
-   A code editor such as [Visual Studio
    Code](https://code.visualstudio.com/)

------------------------------------------------------------------------

## 📦 Installation

### 1. Clone the repository

``` bash
git clone <your-repository-url>
cd <your-project-folder>
```

### 2. Install dependencies

``` bash
npm install
```

The project uses the following main packages:

``` bash
npm install express drizzle-orm pg jsonwebtoken bcrypt dotenv
```

> If the repository already contains a `package-lock.json`, prefer
> `npm install` so the dependency versions recorded by the project are
> installed.

### 3. Configure environment variables

Create a `.env` file in the project root and add the configuration
required by your local setup.

``` env
PORT=8000
DATABASE_URL=postgresql://<username>:<password>@localhost:<port>/<database>
JWT_SECRET=<your-secret-key>
```

Replace the placeholders with your PostgreSQL credentials and a secure
JWT secret. Keep `.env` out of version control; do not commit real
credentials.

### 4. Start PostgreSQL

Start your local PostgreSQL container using the Docker configuration
included in your project. Make sure the database connection string in
`.env` matches the host port, database name, username, and password
configured for that container.

### 5. Start the API

Run the development or start script defined in your `package.json`. For
example, if your project has a `dev` script:

``` bash
npm run dev
```

------------------------------------------------------------------------

## 🔐 API Routes

Use the base URL of your running server when sending requests. The
examples below use:

``` text
http://localhost:8000
```

### Authentication Routes

These routes do not require authentication.

  Method   Endpoint    Description                  Authentication
  -------- ----------- ---------------------------- ----------------
  `POST`   `/signup`   Register a new user          ❌ No
  `POST`   `/login`    Log in and receive a token   ❌ No

### URL Routes

  -----------------------------------------------------------------------
  Method            Endpoint          Description       Authentication
  ----------------- ----------------- ----------------- -----------------
  `POST`            `/shorten`        Create a short    ✅ Yes
                                      URL from a long   
                                      URL               

  `GET`             `/:shortCode`     Redirect to the   ❌ No
                                      original URL      

  `GET`             `/urls`           Get all URLs      ✅ Yes
                                      created by the    
                                      logged-in user    

  `DELETE`          `/urls/:id`       Delete a short    ✅ Yes
                                      URL if it belongs 
                                      to the logged-in  
                                      user              
  -----------------------------------------------------------------------

### Authentication header

For protected routes, send the JWT returned by the login endpoint in the
request's `Authorization` header:

``` http
Authorization: Bearer <your-jwt-token>
```

The redirect route is public so anyone with a valid short URL can use
it.

------------------------------------------------------------------------

## 🧪 Testing with Postman

You can test the API manually with Postman:

1.  Start the API and PostgreSQL database.
2.  Send a `POST` request to `/signup` to register a user.
3.  Send a `POST` request to `/login` and obtain the JWT.
4.  Add the JWT to the `Authorization` header for protected URL routes.
5.  Send a `POST` request to `/shorten` to create a short URL.
6.  Open `GET /:shortCode` to test redirection.
7.  Use `GET /urls` to view your URLs.
8.  Use `DELETE /urls/:id` to delete a URL owned by the logged-in user.

> Request body field names and response formats depend on the
> implementation in the route handlers. Check the source code for the
> exact JSON payload expected by each endpoint.

------------------------------------------------------------------------

## 📁 Suggested Project Structure

Your actual folder names may differ. A typical structure for this API
could look like this:

``` text
url-shortener/
├── src/
│   ├── db/
│   │   ├── index.js
│   │   └── schema.js
│   ├── routes/
│   │   ├── auth.routes.js
│   │   └── url.routes.js
│   └── index.js
├── .env
├── .gitignore
├── docker-compose.yml
├── package.json
└── README.md
```

------------------------------------------------------------------------

## 🔒 Security Notes

-   Passwords should be stored as bcrypt hashes, never as plain text.
-   Keep your JWT secret and database credentials private.
-   Do not commit `.env` files or production secrets.
-   Validate submitted URLs and handle invalid or missing short codes.
-   Check URL ownership before deleting a record.

------------------------------------------------------------------------

## 🛠️ Future Improvements

-   Add URL expiration.
-   Add click analytics and visit counts.
-   Add custom short codes.
-   Add rate limiting to reduce abuse.
-   Add automated API tests.
-   Add API documentation with Swagger / OpenAPI.

------------------------------------------------------------------------

## 👨‍💻 Author

**Pankaj Kumar**

-   GitHub: [@Pankaj000899](https://github.com/Pankaj000899)

------------------------------------------------------------------------

```{=html}
<p align="center">
```
Made with ❤️ using Node.js and PostgreSQL
```{=html}
</p>
```

# DevPulse — RESTful Posts Management API

DevPulse is a RESTful API built with **Node.js, Express.js, MongoDB, and Mongoose** to manage developer posts. It provides complete CRUD functionality with schema validation, MongoDB ObjectId validation, structured JSON responses, and centralized error handling.

## Features

- Create new posts.
- Retrieve all posts.
- Retrieve a single post by ID.
- Update existing posts.
- Delete posts.
- Mongoose schema validation.
- MongoDB ObjectId validation.
- Centralized error handling.
- Automatic `createdAt` and `updatedAt` timestamps.
- Structured JSON API responses.

## Tech Stack

- **Node.js** — JavaScript runtime.
- **Express.js** — Backend web framework.
- **MongoDB** — NoSQL database.
- **Mongoose** — MongoDB object modeling.
- **dotenv** — Environment variable management.
- **Nodemon** — Development server auto-restart.
- **Thunder Client** — API testing during development.

## Project Structure

```text
devpulse-post-management-api/
│
├── config/
│   └── config.js
│
├── controllers/
│   └── postController.js
│
├── middleware/
│   └── errorMiddleware.js
│
├── models/
│   └── Post.js
│
├── routes/
│   └── postRoutes.js
│
├── .gitignore
├── index.js
├── package.json
├── package-lock.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js
- npm
- MongoDB Atlas account or a local MongoDB instance

### 1. Clone the Repository

```bash
git clone https://github.com/abdul-moiz1687/devpulse-post-management-api.git
```

### 2. Navigate to the Project Directory

```bash
cd devpulse-post-management-api
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
```

Replace the placeholder with your MongoDB connection string.

**Important:** Never upload your actual `.env` file or database credentials to GitHub.

### 5. Run the Development Server

```bash
npm run dev
```

The API will run at:

```text
http://localhost:5000
```

## API Endpoints

**Base URL:** `http://localhost:5000/api/posts`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/posts` | Create a new post |
| GET | `/api/posts` | Retrieve all posts |
| GET | `/api/posts/:id` | Retrieve a single post |
| PUT | `/api/posts/:id` | Update an existing post |
| DELETE | `/api/posts/:id` | Delete a post |

## Post Data Structure

Each post supports the following fields:

| Field | Type | Required | Description |
|---|---|---|---|
| title | String | Yes | Post title |
| content | String | Yes | Post content |
| authorName | String | Yes | Author's name |
| category | String | Yes | Post category |
| tags | Array of Strings | No | Post tags |
| status | String | No | `draft` or `published` |

Additional details:

- Title must contain 3–120 characters.
- Content must contain at least 10 characters.
- Tags default to an empty array.
- Status defaults to `draft`.
- Mongoose automatically manages creation and update timestamps.

## Example Request Body

Use this JSON body to create a new post:

```json
{
  "success": true,
  "data": {
    "_id": "your_mongodb_post_id",
    "title": "My First REST API Post",
    "content": "Building and testing a RESTful API using Node.js, Express and MongoDB.",
    "authorName": "Moiz",
    "category": "Technology",
    "tags": [],
    "status": "draft",
    "createdAt": "2026-12-17T00:46:40.978Z",
    "updatedAt": "2026-12-17T00:46:40.978Z",
    "__v": 0
  }
}
```

For update requests, you can provide the fields you want to change.

## HTTP Status Codes

| Status Code | Description |
|---|---|
| 200 | Request successful |
| 201 | Post created successfully |
| 400 | Invalid request or validation error |
| 404 | Requested post or route not found |
| 500 | Internal server error |

## API Testing

The API was manually tested during development using Thunder Client.

CRUD testing covered:

- Creating new posts.
- Retrieving all posts.
- Retrieving individual posts by ID.
- Updating existing posts.
- Deleting posts.

The API also includes validation for required fields and MongoDB ObjectIds.

## What I Learned

Through this project, I practised:

- Understanding client-server architecture.
- Building RESTful APIs with Express.js.
- Connecting Node.js applications to MongoDB.
- Creating schemas and models with Mongoose.
- Implementing CRUD operations.
- Handling asynchronous operations using `async/await`.
- Using middleware for request processing and error handling.
- Testing API endpoints.

## Author

**Abdul Moiz**

GitHub: [abdul-moiz1687](https://github.com/abdul-moiz1687)

Project Repository: [DevPulse — Post Management API](https://github.com/abdul-moiz1687/devpulse-post-management-api)

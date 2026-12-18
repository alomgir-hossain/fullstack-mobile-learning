# Module 7: Express Backend

**Save this file as:** `notes/module-07.md`
**Your server goes in:** `practice/server/` (a new folder next to `practice/mobile/`)

**Before you start:** finish Module 6 and commit it. You'll work in two terminals from now on: one for the server, one for Expo.

**Versions (checked December 2026):** `npm install express` now installs **Express 5**. It requires Node 18 or higher (you have Node 26). Express 5 differs from the Express 4 you'll see in most older tutorials, and the differences are listed in Part 4.5. This module uses plain JavaScript with ES modules. Node 26 comfortably supports `--watch` and `--env-file`, so you don't need nodemon or dotenv.

**What you will learn:** how HTTP and REST work, Node basics, Express routing, request and response objects, middleware, validation with Zod, centralized error handling, environment variables, project structure, testing an API, and connecting your phone to a server on your Mac.

**What you will build:** a complete REST API for posts and comments (with an in-memory store) and then you point your Expo app at it. In Module 8 the in-memory store is replaced by MongoDB, and nothing else needs to change. That is the point of the structure.

## Contents

1. How the web works: HTTP and REST
2. Node.js basics
3. Create the server project
4. Express fundamentals
5. Middleware
6. Validation with Zod
7. Error handling
8. Environment variables
9. Project structure
10. Build 1: project setup
11. Build 2: config, errors and the store
12. Build 3: schemas and validation middleware
13. Build 4: service, controller and routes
14. Build 5: app, middleware and server
15. Build 6: test the API
16. Build 7: connect the Expo app
17. Test script
18. Challenges
19. Common errors
20. Self-check questions and answers
21. Checklist and Git

---

## 1. How the web works: HTTP and REST

### 1.1 Client and server

Your app (the **client**) sends a **request** over the network. A program running somewhere (the **server**) sends back a **response**. That's all a backend is: a program that waits for requests and answers them.

```
Phone (Expo app)  ──request──▶  Server (Express)  ──▶  data
                  ◀─response──
```

### 1.2 A request has

| Part | Example |
|---|---|
| **Method** | `GET`, `POST`, `PATCH`, `DELETE` |
| **URL** | `http://192.168.1.5:3000/api/posts?page=2` |
| **Headers** | `Content-Type: application/json`, `Authorization: Bearer ...` |
| **Body** (optional) | `{ "title": "Hi" }` |

A URL breaks into: **protocol** (`http`), **host** (`192.168.1.5`), **port** (`3000`), **path** (`/api/posts`), **query** (`?page=2`).

### 1.3 A response has

A **status code**, **headers**, and usually a **JSON body**.

### 1.4 Methods

| Method | Meaning | Has body | Example |
|---|---|---|---|
| `GET` | read | no | get a list of posts |
| `POST` | create | yes | create a post |
| `PUT` | replace everything | yes | replace a post |
| `PATCH` | change some fields | yes | edit a post's title |
| `DELETE` | remove | no | delete a post |

`GET` must never change data. Browsers and tools may repeat it freely.

### 1.5 Status codes

| Code | Meaning | When you use it |
|---|---|---|
| `200` | OK | a successful read or update |
| `201` | Created | a successful `POST` |
| `204` | No Content | a successful `DELETE` (no body) |
| `400` | Bad Request | invalid input |
| `401` | Unauthorized | not signed in (Module 9) |
| `403` | Forbidden | signed in but not allowed (Module 9) |
| `404` | Not Found | no such thing |
| `409` | Conflict | duplicates, such as an email already registered |
| `500` | Server Error | a bug on your side |

The first digit tells the story: **2xx** success, **4xx** the client did something wrong, **5xx** the server failed.

### 1.6 REST

REST is a convention for designing URLs and methods:

- URLs name **things** (nouns, plural): `/posts`, `/posts/5`, `/posts/5/comments`.
- The **method** says the action. Not `/getPosts` or `/deletePost`.

| Request | What it does |
|---|---|
| `GET /api/posts` | list posts |
| `POST /api/posts` | create a post |
| `GET /api/posts/5` | get post 5 |
| `PATCH /api/posts/5` | edit post 5 |
| `DELETE /api/posts/5` | delete post 5 |
| `GET /api/posts/5/comments` | comments of post 5 |

### 1.7 JSON

The format everything speaks: `{ "title": "Hi", "likes": 3, "tags": ["a", "b"] }`. Keys are in double quotes. There are strings, numbers, booleans, arrays, objects and `null`. No comments, no trailing commas.

---

## 2. Node.js basics

Node runs JavaScript outside the browser. There is no `window` or `document`, but you get the file system, networking and `process`.

### 2.1 Running a file

```bash
node hello.js
```

### 2.2 ES modules

We use the same `import` and `export` syntax as in your app. To turn it on, `package.json` needs `"type": "module"`.

```js
// math.js
export function add(a, b) {
  return a + b;
}

// main.js
import { add } from "./math.js";
```

**Two rules that bite beginners:**

1. **Local imports must include the file extension:** `"./math.js"`, not `"./math"`. (Your Expo app doesn't need this. Node does.)
2. Without `"type": "module"` you get "Cannot use import statement outside a module".

Built-in modules use the `node:` prefix: `import fs from "node:fs/promises"`, `import path from "node:path"`.

### 2.3 npm and `package.json`

`package.json` lists your project's name, scripts and dependencies. `npm install express` downloads it into `node_modules/` and records it. **Never commit `node_modules/`.** Anyone can recreate it with `npm install`.

### 2.4 `process`

- `process.env.PORT`: environment variables.
- `process.exit(1)`: stop the program (1 means "failed").
- `process.on("SIGINT", ...)`: react to Ctrl + C.

### 2.5 Async code

Same as in the app. `async/await`, Promises, `try/catch`. Node's file and network functions are asynchronous so one slow request doesn't block everyone else. Never write a long blocking loop in a request handler.

### 2.6 Dev tools built into Node

- `node --watch file.js` restarts the program when files change.
- `node --env-file=.env file.js` loads variables from a `.env` file into `process.env`.

---

## 3. Create the server project

You'll do this in Build 1. The folder structure:

```
fullstack-mobile-learning/
└── practice/
    ├── mobile/          ← your Expo app
    └── server/          ← new
```

---

## 4. Express fundamentals

```bash
npm install express
```

### 4.1 Hello Express

```js
import express from "express";

const app = express();

app.get("/hello", (req, res) => {
  res.json({ message: "Hello" });
});

app.listen(3000, () => console.log("Listening on 3000"));
```

- `app.get(path, handler)` handles `GET` requests to that path. `app.post`, `app.patch`, `app.delete` are the others.
- A **handler** receives `req` (the request) and `res` (the response). It **must send a response**, or the client waits forever.
- `app.listen(port)` starts the server.

### 4.2 The request object

| Property | Contains | Example |
|---|---|---|
| `req.params` | values from the path | `/posts/:id` → `req.params.id` (a string) |
| `req.query` | the `?key=value` part | `?page=2` → `req.query.page` (a string) |
| `req.body` | the parsed body | needs `express.json()` |
| `req.headers` | headers (lowercase names) | `req.headers.authorization` |
| `req.method`, `req.originalUrl` | method, full URL | |

**Everything from the outside is a string or unknown.** Params and query values are always strings. Never trust them. That's why we validate (Part 6).

### 4.3 The response object

| Call | Does |
|---|---|
| `res.json(data)` | sends JSON with status 200 |
| `res.status(201).json(data)` | sets the status, then sends |
| `res.status(204).end()` | status with no body |
| `res.location(url)` | sets the `Location` header |
| `res.set("X-Total", "50")` | sets a header |

Only send **one** response per request. Sending twice causes "Cannot set headers after they are sent".

### 4.4 Routers

A `Router` is a mini-app for a group of routes, so you don't put everything in one file.

```js
import { Router } from "express";

const router = Router();
router.get("/", listPosts);
router.get("/:id", getPost);
export default router;

// in the app:
app.use("/api/posts", router);
```

**Order matters.** Express checks routes top to bottom and uses the first match. Put specific routes (`/posts/featured`) before dynamic ones (`/posts/:id`).

### 4.5 Express 5 vs the Express 4 you'll see in tutorials

- **Async errors are handled for you.** A rejected promise or a thrown error in an `async` handler is passed to your error middleware automatically. In Express 4 you needed `try/catch` plus `next(err)`, or a wrapper library. **Don't install `express-async-errors`.**
- **`req.body` is `undefined`** if no body parser ran (Express 4 gave `{}`).
- **Wildcards need names:** `app.get("/*", ...)` becomes `app.get("/*splat", ...)`. Optional segments use braces: `/user{/:id}`.
- `req.query` is read-only (you can't reassign it).
- Removed: `req.param()`, `res.send(status)`, `app.del()`.
- Node 18 or higher is required.

---

## 5. Middleware

### 5.1 The idea

**Middleware** is a function that runs **between** the request arriving and your handler. It can read or change `req` and `res`, end the request early, or pass control on by calling **`next()`**.

```js
function logger(req, res, next) {
  console.log(req.method, req.originalUrl);
  next();                       // go to the next function in the chain
}

app.use(logger);
```

A request travels through a **chain**:

```
request → helmet → cors → morgan → express.json → routes → [handler] → response
                                                     ↘ error? → errorHandler
```

Rules:

- **Order matters.** `express.json()` must come before routes that read `req.body`.
- A middleware must either call `next()` or send a response. If it does neither, the request hangs.
- Calling `next(error)` skips ahead to the error handler.

### 5.2 Types

| Type | Example |
|---|---|
| **Built-in** | `express.json()` parses JSON bodies |
| **Third-party** | `cors`, `helmet`, `morgan` |
| **Your own** | `validate(schema)`, authentication (Module 9) |
| **Error-handling** | has **four** arguments `(err, req, res, next)` |

### 5.3 The third-party ones we use

- **helmet**: sets safe HTTP headers.
- **cors**: allows browsers on other origins to call your API. **React Native apps don't need CORS** (it's a browser rule), but the Expo web version and browser tools do. `cors()` with no options allows every origin, which is fine for development. Restrict it in production.
- **morgan**: logs each request (`GET /api/posts 200 4ms`).

### 5.4 Route-level middleware

Middleware can be placed on a single route:

```js
router.post("/", validate({ body: createPostBody }), controller.create);
```

Express runs `validate`, and only if it calls `next()` does `controller.create` run.

---

## 6. Validation with Zod

**Never trust data from outside.** The body might be missing, a number might arrive as text, a string might be 10 MB long. Validate every input at the edge of your server.

```bash
npm install zod
```

```js
import { z } from "zod";

const createPostBody = z.object({
  title: z.string().trim().min(1).max(120),
  body: z.string().trim().min(1).max(2000),
});

const result = createPostBody.safeParse(req.body);

if (!result.success) {
  result.error.issues;   // list of problems with paths and messages
} else {
  result.data;           // the clean, typed, trimmed data
}
```

- `safeParse` never throws. It returns `{ success, data }` or `{ success, error }`.
- **Coercion:** query and params arrive as strings. `z.coerce.number()` converts `"2"` to `2` and rejects `"abc"`.
- **Defaults:** `.default(1)` fills in missing values.
- `.trim()` cleans strings. `.optional()` allows missing. `.partial()` makes every field optional. `.omit({...})` removes fields.
- `.refine(fn, { message })` adds a custom rule.

**Two layers of checking** you'll use for the whole course:

1. **Shape and type validation** (Zod, at the edge): is this a valid request?
2. **Business rules** (in the service): does this post exist? Is this email taken?

---

## 7. Error handling

### 7.1 One place for errors

Instead of each handler building its own error response, handlers **throw**, and one **error-handling middleware** at the end turns errors into responses.

```js
class HttpError extends Error {
  constructor(status, message, details) {
    super(message);
    this.status = status;
    this.details = details;
  }
}

// anywhere in your code:
throw new HttpError(404, "Post not found");
```

```js
// four arguments = error middleware, registered LAST
app.use((err, req, res, next) => {
  res.status(err.status ?? 500).json({ error: { message: err.message } });
});
```

### 7.2 A consistent error shape

Every error from your API looks the same, so the app can handle it in one place (our Axios interceptor):

```json
{ "error": { "message": "Validation failed", "details": [ { "path": "title", "message": "..." } ] } }
```

### 7.3 Two special cases

- **404 for unknown routes:** a middleware placed **after** all routes that creates a 404 error.
- **500 for bugs:** unknown errors must not leak details to users. Log the real error on the server, and send a generic message in production.

---

## 8. Environment variables

Settings that change between your laptop and a real server (port, database address, secret keys) are **not written in code**. They're read from the environment.

```
# .env
PORT=3000
NODE_ENV=development
```

```js
process.env.PORT   // "3000" (always a string)
```

**Rules:**

1. `.env` holds real values and secrets. **Never commit it.** Put it in `.gitignore`.
2. `.env.example` lists the names with fake or empty values, and **is** committed, so others know what to set.
3. Validate the variables when the app starts (we use Zod), so a missing value fails immediately with a clear message, not later in a mysterious way.
4. Everything in `process.env` is a string. Convert numbers.

---

## 9. Project structure

```
server/
├── package.json
├── .env                  ← secrets, never committed
├── .env.example
├── .gitignore
├── requests.http         ← optional, for testing
└── src/
    ├── server.js         ← starts listening
    ├── app.js            ← builds the Express app
    ├── config/
    │   └── env.js        ← validated environment variables
    ├── data/
    │   └── store.js      ← in-memory data (replaced by MongoDB in Module 8)
    ├── schemas/
    │   └── posts.schemas.js
    ├── middleware/
    │   ├── validate.js
    │   ├── notFound.js
    │   └── errorHandler.js
    ├── utils/
    │   └── HttpError.js
    ├── routes/
    │   ├── index.js
    │   └── posts.routes.js
    ├── controllers/
    │   └── posts.controller.js
    └── services/
        └── posts.service.js
```

**The layers, and what each is allowed to do:**

| Layer | Job | Knows about |
|---|---|---|
| **Route** | match URL and method, attach middleware | controllers |
| **Controller** | read the request, call the service, send the response | `req`, `res`, services |
| **Service** | the real logic and rules | data layer, **not** `req`/`res` |
| **Data (store)** | read and write data | nothing else |

Why bother? In Module 8 we replace `store.js` and the service's data access with MongoDB, and the routes, controllers and validation stay **exactly** as they are. Also, `app.js` (builds the app) is separate from `server.js` (listens) so you could test the app without opening a port.

---

## 10. Build 1: project setup

From the repo root:

```bash
cd practice
mkdir server
cd server
npm init -y
npm install express cors helmet morgan zod
mkdir -p src/config src/data src/schemas src/middleware src/utils src/routes src/controllers src/services
```

**Edit `package.json`.** Replace the whole file with this (npm wrote versions for you in `dependencies`, so **keep your existing `dependencies` block** and change the rest):

```json
{
  "name": "server",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "engines": { "node": ">=20.6" },
  "scripts": {
    "dev": "node --watch --env-file=.env src/server.js",
    "start": "node --env-file=.env src/server.js"
  },
  "dependencies": {
    "cors": "...keep what npm wrote...",
    "express": "...keep what npm wrote...",
    "helmet": "...keep what npm wrote...",
    "morgan": "...keep what npm wrote...",
    "zod": "...keep what npm wrote..."
  }
}
```

**What changed:** `"type": "module"` turns on `import`/`export`. `"private": true` prevents accidental publishing. The scripts run Node with auto-restart (`--watch`) and automatic loading of `.env` (`--env-file`).

**Create `.gitignore`:**

```
node_modules
.env
```

**Create `.env`:**

```
NODE_ENV=development
PORT=3000
HOST=0.0.0.0
```

**Create `.env.example`** (same names; this one **is** committed):

```
NODE_ENV=development
PORT=3000
HOST=0.0.0.0
```

`HOST=0.0.0.0` means "accept connections from other devices on the network", which your phone needs. (`localhost` would only accept connections from the Mac itself.)

---

## 11. Build 2: config, errors and the store

**File:** `src/config/env.js`

```js
import { z } from "zod";

const schema = z.object({
  NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
  PORT: z.coerce.number().int().positive().default(3000),
  HOST: z.string().default("0.0.0.0"),
});

const parsed = schema.safeParse(process.env);

if (!parsed.success) {
  console.error("Invalid environment variables:");
  for (const issue of parsed.error.issues) {
    console.error(`- ${issue.path.join(".")}: ${issue.message}`);
  }
  process.exit(1);
}

export const env = parsed.data;
```

**Explanation**

- The schema describes every variable the server needs, with defaults.
- `z.coerce.number()` turns `"3000"` (a string) into the number `3000`.
- If validation fails, the server prints exactly what's wrong and **exits** with code 1. A bad config should stop the server at startup, not cause strange behavior later.
- `export const env` gives the rest of the code a clean, validated object. Nobody else should read `process.env` directly.

**File:** `src/utils/HttpError.js`

```js
export class HttpError extends Error {
  constructor(status, message, details) {
    super(message);
    this.name = "HttpError";
    this.status = status;
    this.details = details;
  }
}
```

**Explanation:** our own error type that carries an HTTP `status` and optional `details`. Any layer can `throw new HttpError(404, "...")`, and the error handler (Build 5) turns it into a response.

**File:** `src/data/store.js`

```js
export const db = {
  posts: [],
  comments: [],
  nextPostId: 1,
  nextCommentId: 1,
};

function seed() {
  for (let i = 1; i <= 50; i++) {
    const post = {
      id: db.nextPostId++,
      userId: ((i - 1) % 5) + 1,
      title: `Sample post ${i}`,
      body: `This is the body of sample post ${i}. It was created by the seed function when the server started.`,
      createdAt: new Date(Date.UTC(2026, 0, 1) + i * 3600 * 1000).toISOString(),
    };
    db.posts.push(post);

    for (let c = 1; c <= 3; c++) {
      db.comments.push({
        id: db.nextCommentId++,
        postId: post.id,
        name: `Comment ${c} on post ${i}`,
        email: `reader${c}@example.com`,
        body: `This is comment number ${c} on post ${i}.`,
      });
    }
  }
}

seed();
```

**Explanation**

- `db` holds everything in memory: two arrays and two counters that act like auto-increment ids.
- `seed()` runs once when this file is first imported and creates 50 posts with 3 comments each, with stable fake data.
- `Date.UTC(...) + i * 3600 * 1000` gives each post a timestamp one hour after the previous.
- **Everything resets when the server restarts**, because it's only in memory. That's the limitation MongoDB removes in Module 8.

---

## 12. Build 3: schemas and validation middleware

**File:** `src/schemas/posts.schemas.js`

```js
import { z } from "zod";

export const idParams = z.object({
  id: z.coerce.number().int().positive(),
});

export const listQuery = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(50).default(10),
});

export const createPostBody = z.object({
  title: z.string().trim().min(1).max(120),
  body: z.string().trim().min(1).max(2000),
  userId: z.coerce.number().int().positive().default(1),
});

export const updatePostBody = createPostBody
  .omit({ userId: true })
  .partial()
  .refine((value) => Object.keys(value).length > 0, {
    message: "Provide at least one field to update",
  });
```

**Explanation**

- `idParams`: the `:id` in the URL arrives as text. `z.coerce.number().int().positive()` converts it and rejects `"abc"`, `"1.5"`, `"-3"` and `"0"`.
- `listQuery`: page defaults to 1, limit defaults to 10 and can't exceed 50. **Capping the limit** protects your server from a client asking for a million rows.
- `createPostBody`: title and body must be non-empty after trimming and within length limits. `userId` defaults to 1 for now. In Module 9 it comes from the signed-in user, **not** from the client.
- `updatePostBody`: start from the create schema, drop `userId` (nobody can change the author), make every field optional with `.partial()`, and require **at least one** field with `.refine`.

**File:** `src/middleware/validate.js`

```js
import { HttpError } from "../utils/HttpError.js";

export function validate(schemas) {
  return (req, res, next) => {
    const validated = {};
    const details = [];

    for (const part of ["params", "query", "body"]) {
      const schema = schemas[part];
      if (!schema) continue;

      const result = schema.safeParse(req[part]);
      if (result.success) {
        validated[part] = result.data;
      } else {
        for (const issue of result.error.issues) {
          details.push({
            in: part,
            path: issue.path.join("."),
            message: issue.message,
          });
        }
      }
    }

    if (details.length > 0) {
      return next(new HttpError(400, "Validation failed", details));
    }

    res.locals.validated = validated;
    next();
  };
}
```

**Explanation**

- `validate(schemas)` is a **middleware factory**: a function that **returns** a middleware. You call it once per route with the schemas for that route.
- It checks `params`, `query` and `body` (whichever have a schema), collects **all** problems instead of stopping at the first, and tags each with where it came from.
- On any problem: `next(new HttpError(400, ...))` skips to the error handler. The handler (route function) never runs.
- On success it stores the **clean, converted** values in `res.locals.validated`. `res.locals` is the per-request scratchpad Express provides for passing data between middleware and handlers.
- We don't write back into `req.query`, because in Express 5 it's read-only.
- A missing body is `undefined` in Express 5. `safeParse(undefined)` fails for an object schema, which correctly gives a 400.

---

## 13. Build 4: service, controller and routes

**File:** `src/services/posts.service.js`

```js
import { db } from "../data/store.js";
import { HttpError } from "../utils/HttpError.js";

export function listPosts({ page, limit }) {
  const sorted = [...db.posts].sort((a, b) => b.id - a.id);
  const start = (page - 1) * limit;
  const data = sorted.slice(start, start + limit);

  return {
    data,
    page,
    limit,
    total: sorted.length,
    hasMore: start + data.length < sorted.length,
  };
}

export function getPost(id) {
  const post = db.posts.find((p) => p.id === id);
  if (!post) {
    throw new HttpError(404, `Post ${id} not found`);
  }
  return post;
}

export function createPost({ title, body, userId }) {
  const post = {
    id: db.nextPostId++,
    userId,
    title,
    body,
    createdAt: new Date().toISOString(),
  };
  db.posts.push(post);
  return post;
}

export function updatePost(id, changes) {
  const post = getPost(id);
  Object.assign(post, changes, { updatedAt: new Date().toISOString() });
  return post;
}

export function deletePost(id) {
  const index = db.posts.findIndex((p) => p.id === id);
  if (index === -1) {
    throw new HttpError(404, `Post ${id} not found`);
  }
  db.posts.splice(index, 1);
  db.comments = db.comments.filter((c) => c.postId !== id);
}

export function listComments(postId) {
  getPost(postId);
  return db.comments.filter((c) => c.postId === postId);
}
```

**Explanation**

- The service holds the **logic and rules**, and knows nothing about `req` or `res`.
- `listPosts`: copies the array (`[...db.posts]`, so we don't reorder the original), sorts **newest first** (highest id), takes one page with `slice`, and returns the page together with `total` and `hasMore`. Your app's infinite scroll can use `hasMore`.
- `getPost` and `deletePost` throw a **404 `HttpError`** if the post doesn't exist. They don't send responses. They just throw, and the error handler sends it.
- `updatePost` reuses `getPost`, so the 404 rule lives in one place. `Object.assign` merges the changes into the post.
- `deletePost` also removes the post's comments (like a database cascade).
- `listComments` calls `getPost` first so asking for comments of a missing post gives a 404 instead of an empty list.

**File:** `src/controllers/posts.controller.js`

```js
import * as postsService from "../services/posts.service.js";

export function list(req, res) {
  const { query } = res.locals.validated;
  res.json(postsService.listPosts(query));
}

export function getOne(req, res) {
  const { params } = res.locals.validated;
  res.json(postsService.getPost(params.id));
}

export function create(req, res) {
  const { body } = res.locals.validated;
  const post = postsService.createPost(body);
  res.status(201).location(`/api/posts/${post.id}`).json(post);
}

export function update(req, res) {
  const { params, body } = res.locals.validated;
  res.json(postsService.updatePost(params.id, body));
}

export function remove(req, res) {
  const { params } = res.locals.validated;
  postsService.deletePost(params.id);
  res.status(204).end();
}

export function listComments(req, res) {
  const { params } = res.locals.validated;
  res.json(postsService.listComments(params.id));
}
```

**Explanation**

- Controllers are thin. Each one: **read validated input → call the service → send the response**.
- They read from `res.locals.validated`, the clean data from the validation middleware, never from raw `req`.
- `create` answers `201 Created` and sets a `Location` header pointing at the new resource (a REST convention).
- `remove` answers `204 No Content`: success with no body.
- No `try/catch`. In Express 5, if the service throws, the error goes straight to the error handler.
- `import * as postsService` imports every exported function as one object.

**File:** `src/routes/posts.routes.js`

```js
import { Router } from "express";
import { validate } from "../middleware/validate.js";
import * as controller from "../controllers/posts.controller.js";
import {
  createPostBody,
  idParams,
  listQuery,
  updatePostBody,
} from "../schemas/posts.schemas.js";

const router = Router();

router.get("/", validate({ query: listQuery }), controller.list);
router.post("/", validate({ body: createPostBody }), controller.create);

router.get("/:id", validate({ params: idParams }), controller.getOne);
router.patch(
  "/:id",
  validate({ params: idParams, body: updatePostBody }),
  controller.update
);
router.delete("/:id", validate({ params: idParams }), controller.remove);

router.get("/:id/comments", validate({ params: idParams }), controller.listComments);

export default router;
```

**Explanation:** this file reads like a table of contents for the API. Each line: method, path, the validation it needs, and the controller that handles it. The route file contains **no logic**.

**File:** `src/routes/index.js`

```js
import { Router } from "express";
import postsRoutes from "./posts.routes.js";

const router = Router();

router.get("/health", (req, res) => {
  res.json({ status: "ok", time: new Date().toISOString() });
});

router.use("/posts", postsRoutes);

export default router;
```

**Explanation:** the top-level router. `/health` is a simple endpoint to check the server is alive (used by hosting platforms later). `router.use("/posts", postsRoutes)` mounts the posts routes under `/posts`. The whole thing will be mounted under `/api` in `app.js`, so the final URLs are `/api/health` and `/api/posts/...`.

---

## 14. Build 5: app, middleware and server

**File:** `src/middleware/notFound.js`

```js
import { HttpError } from "../utils/HttpError.js";

export function notFound(req, res, next) {
  next(new HttpError(404, `Route not found: ${req.method} ${req.originalUrl}`));
}
```

**File:** `src/middleware/errorHandler.js`

```js
import { env } from "../config/env.js";
import { HttpError } from "../utils/HttpError.js";

export function errorHandler(err, req, res, next) {
  if (res.headersSent) {
    return next(err);
  }

  if (err instanceof HttpError) {
    return res.status(err.status).json({
      error: { message: err.message, details: err.details },
    });
  }

  if (typeof err.status === "number" && err.status < 500 && err.expose) {
    return res.status(err.status).json({
      error: { message: err.type === "entity.parse.failed" ? "Invalid JSON body" : err.message },
    });
  }

  console.error(err);
  res.status(500).json({
    error: {
      message: env.NODE_ENV === "production" ? "Internal server error" : err.message,
    },
  });
}
```

**Explanation**

- **Four parameters** is what tells Express this is an error handler. It must be registered **last**. You must keep all four even if you don't use `next`.
- `res.headersSent`: if a response has already started, hand the error to Express's default handler instead of trying to send again.
- **Our own errors** (`HttpError`): send their status and message with the consistent shape.
- **Errors from Express itself,** like malformed JSON (`entity.parse.failed`) or a body that's too large: these carry a 4xx `status` and `expose: true`, meaning "safe to show the client". We pass them on with their status.
- **Anything else is a bug.** We log the full error on the server (`console.error`), and send a **generic** message in production so internal details never leak. In development you see the real message.

**File:** `src/app.js`

```js
import express from "express";
import cors from "cors";
import helmet from "helmet";
import morgan from "morgan";
import { env } from "./config/env.js";
import routes from "./routes/index.js";
import { notFound } from "./middleware/notFound.js";
import { errorHandler } from "./middleware/errorHandler.js";

export function createApp() {
  const app = express();

  app.use(helmet());
  app.use(cors());

  if (env.NODE_ENV !== "test") {
    app.use(morgan(env.NODE_ENV === "production" ? "combined" : "dev"));
  }

  app.use(express.json({ limit: "100kb" }));

  app.use("/api", routes);

  app.use(notFound);
  app.use(errorHandler);

  return app;
}
```

**Explanation:** the order is the design:

1. `helmet()` and `cors()` first: headers apply to every response.
2. `morgan` logs each request. We skip it in tests.
3. `express.json({ limit: "100kb" })` parses JSON bodies, and **rejects anything over 100 KB**. A body-size limit is basic protection.
4. `app.use("/api", routes)`: the real API.
5. `notFound`: reached only if no route matched.
6. `errorHandler`: last, catches everything passed to `next(err)` or thrown.

**File:** `src/server.js`

```js
import { createApp } from "./app.js";
import { env } from "./config/env.js";

const app = createApp();

const server = app.listen(env.PORT, env.HOST, () => {
  console.log(`API running at http://${env.HOST}:${env.PORT} (${env.NODE_ENV})`);
});

function shutdown(signal) {
  console.log(`${signal} received, shutting down...`);
  server.close(() => process.exit(0));
}

process.on("SIGINT", () => shutdown("SIGINT"));
process.on("SIGTERM", () => shutdown("SIGTERM"));
```

**Explanation**

- `createApp()` builds the app, `app.listen(port, host, callback)` starts it.
- `shutdown` handles Ctrl + C (`SIGINT`) and the signal hosting platforms send to stop a server (`SIGTERM`). `server.close` stops accepting new connections and lets running requests finish before exiting. This matters in Module 8 when we also need to close the database cleanly.

**Run it:**

```bash
npm run dev
```

You should see `API running at http://0.0.0.0:3000 (development)`. Leave this terminal open. Save a file and watch it restart on its own.

---

## 15. Build 6: test the API

Open a **second terminal**.

```bash
# health
curl http://localhost:3000/api/health

# list (3 posts, newest first)
curl "http://localhost:3000/api/posts?page=1&limit=3"

# one post
curl http://localhost:3000/api/posts/5

# create
curl -X POST http://localhost:3000/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"My first post","body":"Hello from curl"}'

# update
curl -X PATCH http://localhost:3000/api/posts/51 \
  -H "Content-Type: application/json" \
  -d '{"title":"Edited title"}'

# comments
curl http://localhost:3000/api/posts/5/comments

# delete (-i shows the status line)
curl -i -X DELETE http://localhost:3000/api/posts/51
```

**Now test the failures on purpose.** A good API fails well.

```bash
# 404: missing post
curl -i http://localhost:3000/api/posts/9999

# 404: unknown route
curl -i http://localhost:3000/api/nothing

# 400: bad id
curl -i http://localhost:3000/api/posts/abc

# 400: empty title
curl -i -X POST http://localhost:3000/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"","body":"x"}'

# 400: limit too big
curl -i "http://localhost:3000/api/posts?limit=500"

# 400: broken JSON
curl -i -X POST http://localhost:3000/api/posts \
  -H "Content-Type: application/json" \
  -d '{bad json'

# 400: no body at all
curl -i -X POST http://localhost:3000/api/posts
```

**What to look for:** the right status line, and the same error shape every time:

```json
{ "error": { "message": "Validation failed", "details": [ { "in": "body", "path": "title", "message": "..." } ] } }
```

Also watch the **server terminal**. Morgan prints one line per request with its status and time.

**Other ways to test**

- **VS Code REST Client extension:** create `requests.http` in `server/`:

```
@host = http://localhost:3000/api

### health
GET {{host}}/health

### list
GET {{host}}/posts?page=1&limit=3

### create
POST {{host}}/posts
Content-Type: application/json

{ "title": "Hello", "body": "From REST Client" }
```

  Each request gets a "Send Request" link above it.
- **Postman**, **Insomnia** or **Bruno**: graphical tools that save your requests.

---

## 16. Build 7: connect the Expo app

Now your phone talks to **your** server instead of JSONPlaceholder.

### 16.1 Find your Mac's address on the Wi-Fi network

```bash
ipconfig getifaddr en0
```

You get something like `192.168.1.23`. (`en0` is the Wi-Fi interface on most MacBooks. If it prints nothing, try `en1`, or look in System Settings → Wi-Fi → Details → IP address.)

Your phone and Mac must be on the **same Wi-Fi network**. `localhost` on your phone means the phone itself, which is why we need the Mac's address.

First check it from your phone's browser: open `http://192.168.1.23:3000/api/health` (use **your** IP). You should see the JSON. If not:

- Are both on the same Wi-Fi?
- Did macOS ask "Do you want node to accept incoming network connections?" Choose **Allow**. If you clicked Deny, allow it in System Settings → Network → Firewall options.
- Is the server running with `HOST=0.0.0.0`?

### 16.2 Tell the app where the server is

In `practice/mobile`, create **`.env.local`** (next to `package.json`):

```
EXPO_PUBLIC_API_URL=http://192.168.1.23:3000/api
```

(Use your own IP.) Variables starting with `EXPO_PUBLIC_` are built into the app so your code can read them. **Everything with that prefix is visible to anyone who has the app.** Never put secrets there.

Make sure `.env.local` is in the mobile project's `.gitignore` (the Expo starter ignores `.env*.local`). Check with `git status`: it must not appear. Add a **`.env.example`** with `EXPO_PUBLIC_API_URL=http://YOUR-MAC-IP:3000/api` that you do commit.

Restart Expo so it reads the file: `npx expo start --clear`.

### 16.3 Update `lib/api.ts`

Change only the Axios instance, from a hard-coded URL to the variable:

```ts
const baseURL = process.env.EXPO_PUBLIC_API_URL;

if (!baseURL) {
  throw new Error(
    "EXPO_PUBLIC_API_URL is not set. Create .env.local and restart Expo with --clear."
  );
}

export const api = axios.create({
  baseURL,
  timeout: 10000,
});
```

(The rest of the file, `ApiError`, the interceptors, stays the same.)

### 16.4 Update `lib/types.ts`

Add a type for the server's paged response and an optional date to posts:

```ts
export type ApiPost = {
  userId: number;
  id: number;
  title: string;
  body: string;
  createdAt?: string;
};

export type PostsPage = {
  data: ApiPost[];
  page: number;
  limit: number;
  total: number;
  hasMore: boolean;
};
```

(Keep `ApiComment` and `NewPostInput` as they are.)

### 16.5 Update `lib/postsApi.ts`

**Replace** `getPosts` and `createPost`. The other two functions stay the same.

```ts
import { PostsPage } from "./types";

export async function getPosts(page: number, signal?: AbortSignal) {
  const { data } = await api.get<PostsPage>("/posts", {
    params: { page, limit: PAGE_SIZE },
    signal,
  });
  return data.data;
}

export async function createPost(input: NewPostInput): Promise<ApiPost> {
  const { data } = await api.post<ApiPost>("/posts", input);
  return data;
}
```

**What changed**

- The query parameters are named `page` and `limit` (JSONPlaceholder used `_page` and `_limit`).
- Our server wraps the list in `{ data, page, ... }`, so `getPosts` returns `data.data`: the array. Everything downstream (the infinite query, `PostRow`) keeps receiving a plain array and doesn't change.
- `createPost` no longer invents an id (`Date.now()`). The server assigns a **real** one, and the post really exists.
- `getPost` and `getComments` work unchanged: same paths, and our server returns the same fields.

Because we put every server call in one file back in Module 5, **this was the only code that needed to change.** That's the payoff of that design.

---

## 17. Test script

1. **Server:** `npm run dev` in `practice/server`. See the startup line.
2. **curl tests** from Build 6: all success cases, then all failure cases with the expected status codes.
3. **Phone browser** reaches `http://YOUR-IP:3000/api/health`.
4. **App Home tab:** pull to refresh. Posts titled "Sample post 50", "Sample post 49", ... appear (newest first). Watch the server terminal log each request.
5. **Scroll** to load more. In the server log you'll see `page=2`, `page=3`. After 5 pages (50 posts) the end message shows.
6. **Open a post:** detail and comments load from your server.
7. **Search tab:** enter `9999`. Your server returns a 404 and the app shows "Post not found". Enter `abc`: the route is invalid so the app also shows "Post not found" (the app validates `abc` itself).
8. **Create a post** in the modal. It appears at the top. **Reload the app** (pull to refresh): it's **still there**, because it really exists on the server now. Tap it: opens fine.
9. **Restart the server** (Ctrl + C, `npm run dev`). Your created post is **gone**, because the store is only in memory. This is the exact problem MongoDB solves in Module 8.
10. **Stop the server** and pull to refresh in the app: you see "Network error. Check your connection." (the interceptor's message) with a "Try again" button. Start the server and press "Try again".

---

## 18. Challenges

1. **Custom logger:** write your own middleware that logs the method, URL, status and duration in milliseconds (hint: listen to `res.on("finish", ...)`).
2. **Search:** add `?search=word` to `GET /api/posts` that filters by title (add it to `listQuery`).
3. **Total header:** add an `X-Total-Count` response header to the list endpoint.
4. **Request id:** a middleware that gives every request a random id (`crypto.randomUUID()`), puts it in `res.locals` and in an `X-Request-Id` header, and includes it in error responses.
5. **Rate limit:** install `express-rate-limit` and limit `POST /api/posts` to 10 per minute per IP.
6. **Comments:** add `POST /api/posts/:id/comments` with validation.
7. **PUT:** add a `PUT /api/posts/:id` that requires **all** fields, and explain the difference from `PATCH`.
8. **Tests:** write tests with Node's built-in runner (`node --test`) that start the app on a random port and call it with `fetch`.
9. **TypeScript:** convert the server to TypeScript (look up how Node and `tsx` run `.ts` files). What do you gain?
10. **Pagination design:** change the list to **cursor** pagination (`?before=<id>`), and explain when it's better than page numbers.

---

## 19. Common errors

| Symptom | Cause and fix |
|---|---|
| `Cannot use import statement outside a module` | Missing `"type": "module"` in `package.json`. |
| `ERR_MODULE_NOT_FOUND` for a local file | You left off the extension. Import `"./x.js"`, not `"./x"`. |
| `EADDRINUSE: address already in use :::3000` | Another server is on port 3000. Stop it, or change `PORT`. |
| `node: .env: not found` | Create the `.env` file in `server/`, or run from that folder. |
| `req.body` is `undefined` | `express.json()` isn't registered before the routes, or the client didn't send `Content-Type: application/json`. |
| Request hangs forever | A handler or middleware never sends a response or calls `next()`. |
| `Cannot set headers after they are sent to the client` | You sent two responses. Add `return` before an early `res...` call. |
| `Missing parameter name` on startup | Express 5 wildcard syntax. Use `/*splat`, not `/*`. |
| Always 404 from the app | Wrong base URL. It must end in `/api`. Check `.env.local` and restart Expo with `--clear`. |
| "EXPO_PUBLIC_API_URL is not set" | `.env.local` missing or Expo not restarted with `--clear`. |
| Browser CORS error (web version) | `cors()` not registered, or registered after the routes. |
| Phone can't reach the server | Different Wi-Fi, wrong IP, `HOST` not `0.0.0.0`, or the Mac firewall blocked node. |
| It works in the phone browser but not in the app | The app's URL differs (missing `/api` or wrong IP), or `.env.local` wasn't reloaded. If it fails **only on iPhone**, tell me, because plain `http` rules differ between iOS and Android. |
| Validation passes with wrong types | The schema is missing for that part (`params`, `query` or `body`). |
| Posts disappear | The server restarted. The in-memory store resets. |
| `.env` appears in `git status` | `.gitignore` is missing or has a typo. Fix it before committing, or the secrets are in your history. |

---

## 20. Self-check questions and answers

**Questions**

1. What is the difference between `PUT` and `PATCH`?
2. What do the status code families 2xx, 4xx and 5xx mean?
3. Why are `req.params` and `req.query` values always strings, and what do we do about it?
4. What is middleware, and why does its order matter?
5. What makes a function an error-handling middleware?
6. What changed in Express 5 about async handlers?
7. Why do we validate input at the edge instead of trusting the app?
8. Why keep `app.js` and `server.js` separate?
9. What is the job of each layer: route, controller, service, data?
10. Why must `.env` never be committed, and what is `.env.example` for?
11. Why does the app use `0.0.0.0` as the host while testing from a phone?
12. Why did only `postsApi.ts` have to change when we switched servers?

**Answers**

1. `PUT` replaces the whole resource and needs every field. `PATCH` changes only the fields you send.
2. 2xx means success, 4xx means the client made a mistake (bad input, not found, not allowed), 5xx means the server failed.
3. They come from the URL, which is text. We validate and convert them with Zod (`z.coerce.number()`).
4. Middleware is a function that runs between the request arriving and the handler. It runs in the order registered, so a parser must come before the routes that need its result, and the error handler must come last.
5. It takes four parameters: `(err, req, res, next)`.
6. Errors thrown (or rejected promises) in `async` handlers are passed to the error handler automatically, so no `try/catch` or wrapper is needed.
7. Anyone can call your API directly with any data, not just your app, so every input must be checked.
8. `app.js` builds the app without listening on a port, so tests can use it. `server.js` only starts it.
9. Route: match URL and method and attach middleware. Controller: read the request, call the service, send the response. Service: the rules and logic. Data: read and write data.
10. It contains secrets and machine-specific values that would be exposed in your Git history. `.env.example` lists the variable names so others know what to set.
11. `localhost` only accepts connections from the same machine. `0.0.0.0` accepts them from other devices on the network, like your phone.
12. Every server call lives in that one file, and the screens only use its functions. So only the file that talks to the server needed to know about the new response shape.

---

## 21. Checklist and Git

- [ ] Module 6 committed before starting
- [ ] `server/` runs with `npm run dev` and restarts on changes
- [ ] All the success curl commands return the right status and data
- [ ] All the failure curl commands return the right status and the same error shape
- [ ] `.env` is **not** in `git status` (and `.gitignore` is in place)
- [ ] My phone's browser reaches the health endpoint
- [ ] The app's Home feed loads from my server with paging
- [ ] A created post survives a refresh but disappears when the server restarts
- [ ] Stopping the server shows the network error and "Try again" works
- [ ] I can explain REST, status codes, middleware and the four layers
- [ ] I can explain what changed in Express 5
- [ ] Committed and pushed to GitHub

### Git

From the repo root:

```bash
git status
```

Check that `.env` and `node_modules` are **not** listed. Then:

```bash
git add .
git commit -m "module-07: express api with validation, error handling and in-memory store"
git tag module-07-complete
git push
git push --tags
```

**Next:** Module 8, MongoDB (`module-08.md`): Mongoose schemas, relations, indexes, pagination, and file uploads, replacing the in-memory store so your data survives restarts.
# Module 8: MongoDB, Mongoose and File Uploads

**Save this file as:** `notes/module-08.md`
**Server work:** `practice/server/`
**App work:** `practice/mobile/` (this module changes several Module 5–7 files, because your data now has real database ids)

**Before you start:** finish Module 7 and commit it. This module replaces the in-memory store with MongoDB, so your posts finally survive a server restart.

**Versions (checked December 2026):**
- **Mongoose 9** is the current major version. It needs **Node 20.19 or higher** (you have Node 26) and no longer supports old callback-style middleware, so we use `async` everywhere.
- Mongoose connects with `mongodb://127.0.0.1` (not `localhost`) for local databases, as its own docs recommend.
- **Multer 2.x** for uploads. Older Multer versions (below 2.0.0) have two high-severity denial-of-service vulnerabilities. `npm install multer` gives you a safe version. If you ever see Multer 1.x in a tutorial, don't use it.
- MongoDB Atlas has a free `M0` tier, which is what we use by default.

**What you will learn:** what MongoDB is, documents and collections, MongoDB shell basics, Mongoose schemas and models, queries, relations with `populate`, indexes, cursor pagination, and file uploads.

**What you will build:** a MongoDB-backed API with users, posts and comments, a seed script, cursor pagination, search, a comment feature, and image uploads. Then you update the app to match.

## Contents

1. What MongoDB is
2. Setting up MongoDB
3. MongoDB shell basics
4. Mongoose
5. Relations
6. Indexes
7. Pagination
8. File uploads
9. The plan for the app
10. Build 1: install and set up
11. Build 2: environment and database connection
12. Build 3: models
13. Build 4: seed script
14. Build 5: schemas
15. Build 6: services
16. Build 7: controllers and routes
17. Build 8: error handler
18. Build 9: uploads
19. Build 10: test the API
20. Build 11: update the app
21. Test script
22. Challenges
23. Common errors
24. Self-check questions and answers
25. Checklist and Git

---

## 1. What MongoDB is

MongoDB is a **document database**. Instead of tables with rows and fixed columns, it stores **documents** (JSON-like objects) inside **collections**.

| SQL (you may know) | MongoDB |
|---|---|
| database | database |
| table | **collection** |
| row | **document** |
| column | **field** |
| primary key | `_id` (automatic) |
| JOIN | `$lookup`, or Mongoose `populate` |

A document:

```json
{
  "_id": "66f1c0a2e4b0a1b2c3d4e5f6",
  "title": "Hello",
  "body": "My first post",
  "author": "66f1c0a2e4b0a1b2c3d4e5aa",
  "commentsCount": 3,
  "createdAt": "2026-12-17T10:00:00.000Z"
}
```

- **`_id`** is the unique id. By default it's an **ObjectId**: a 12-byte value shown as 24 hex characters. It starts with a timestamp, so ObjectIds created later sort **after** earlier ones. We use that for pagination.
- Documents in one collection **don't have to have the same fields** (flexible schema). In real apps you still want rules, which is what **Mongoose** adds.
- Data is stored as **BSON** (binary JSON), which adds types such as dates and ObjectIds.

**When MongoDB fits:** data that's naturally nested or varies in shape, rapid development, feeds and content. **When SQL fits better:** lots of relationships between records, strict transactions across many tables (like money). That's why you learn PostgreSQL later.

---

## 2. Setting up MongoDB

You need a running MongoDB. Pick **one**.

### 2.1 Option A: MongoDB Atlas (recommended)

Atlas is MongoDB's hosted service, and it has a **free tier (M0)** with no credit card. It's the same kind of database you'd use in production.

1. Create a free account at mongodb.com/atlas and create a free cluster (M0).
2. **Create a database user** (username + password). This is separate from your Atlas login. Use a simple password with letters and digits only. If your password has special characters like `@` or `/`, they must be URL-encoded in the connection string.
3. **Allow network access.** Atlas blocks everything by default. Add your current IP address. While learning you can allow `0.0.0.0/0` (everywhere), but **never leave that in production**.
4. Click **Connect → Drivers** and copy the connection string.

It looks like:

```
mongodb+srv://myuser:mypassword@cluster0.abcde.mongodb.net/?retryWrites=true&w=majority&appName=Cluster0
```

**Add a database name** after the host: `...mongodb.net/miniSocial?retryWrites=...`. Without it, data goes into a database called `test`.

Anatomy: `mongodb+srv://` (protocol) `user:password@` (credentials) `host` `/databaseName` `?options`.

**If you change Wi-Fi networks,** your IP changes and Atlas may block you with a "server selection" error. Add the new IP in Atlas, Network Access.

### 2.2 Option B: MongoDB on your Mac

```bash
brew tap mongodb/brew
brew install mongodb-community
brew services start mongodb-community
```

(If the formula name has changed, check the MongoDB installation docs for macOS.) The connection string is:

```
mongodb://127.0.0.1:27017/miniSocial
```

Local works offline and needs no network settings. Atlas matches what you'll deploy with in Module 11.

### 2.3 Tools to look at your data

- **MongoDB Compass:** a free desktop app. Paste your connection string and browse collections visually.
- **mongosh:** the command-line shell: `mongosh "your-connection-string"`.
- Atlas also has a "Browse Collections" page in its website.

**Security rules that apply from now on:**

1. The connection string contains your password. It goes in `.env`, **never** in code or Git.
2. If you ever push it by accident, **change the database user's password immediately**. Deleting the commit isn't enough.

---

## 3. MongoDB shell basics

Open `mongosh "your-connection-string"`. You'll rarely type these, but you must understand them, because Mongoose is built on them.

```js
show dbs                       // list databases
use miniSocial                 // switch to a database
show collections

db.posts.insertOne({ title: "Hi", likes: 1 })
db.posts.find()                                  // all
db.posts.find({ likes: { $gt: 5 } })             // filter
db.posts.find({}, { title: 1, _id: 0 })          // projection: choose fields
db.posts.find().sort({ _id: -1 }).limit(5)       // newest 5
db.posts.findOne({ title: "Hi" })

db.posts.updateOne({ title: "Hi" }, { $set: { title: "Hello" } })
db.posts.updateOne({ title: "Hello" }, { $inc: { likes: 1 } })

db.posts.deleteOne({ title: "Hello" })
db.posts.countDocuments({ likes: { $gt: 5 } })
```

### Operators you'll meet

| Operator | Meaning |
|---|---|
| `$gt`, `$gte`, `$lt`, `$lte` | greater than, less than |
| `$in` | value is one of a list |
| `$or`, `$and` | combine conditions |
| `$set` | set fields |
| `$inc` | add to a number (atomic) |
| `$push`, `$pull` | add or remove from an array |
| `$exists` | field exists or not |

**Atomic** means it can't be interrupted by another request halfway. `$inc` is safe even when two people like a post at the same moment. Reading a number, adding 1 in your code and saving it is **not** safe.

---

## 4. Mongoose

```bash
npm install mongoose
```

Mongoose is an **ODM** (object-document mapper). It sits on top of the official MongoDB driver and adds **schemas** (rules), **models** (a class for a collection), validation, relations and nicer queries.

### 4.1 Connect

```js
import mongoose from "mongoose";

await mongoose.connect(process.env.MONGODB_URI);
```

Connect **once**, when the server starts, and **before** you start listening for requests.

### 4.2 Schema and model

```js
import mongoose from "mongoose";
const { Schema, model } = mongoose;

const postSchema = new Schema(
  {
    title: { type: String, required: true, trim: true, maxlength: 120 },
    commentsCount: { type: Number, default: 0, min: 0 },
  },
  { timestamps: true }
);

export const Post = model("Post", postSchema);
```

- A **schema** describes the fields: type, `required`, `default`, `trim`, `min`, `maxlength`, `enum`, `lowercase`, and more.
- `timestamps: true` adds `createdAt` and `updatedAt` automatically.
- `model("Post", schema)` creates the model. Mongoose uses the **plural lowercase** name for the collection: `posts`.
- Fields not in the schema are **ignored** when saving (strict mode).

### 4.3 Queries

```js
await Post.create({ title: "Hi" });                      // insert
await Post.find({ commentsCount: { $gt: 2 } });          // many
await Post.findById(id);                                 // one by id (null if missing)
await Post.findOne({ title: "Hi" });
await Post.findByIdAndUpdate(id, { $set: { title: "New" } }, { new: true, runValidators: true });
await Post.findByIdAndDelete(id);
await Post.countDocuments({});
await Post.exists({ _id: id });                          // truthy or null

await Post.find().sort({ _id: -1 }).limit(10).select("title");   // chain options
```

**Things that surprise people:**

1. **`findByIdAndUpdate` returns the OLD document** unless you pass `{ new: true }`.
2. **Validation doesn't run on updates** unless you pass `{ runValidators: true }`.
3. **`unique: true` is an index, not a validator.** It works only once the unique index exists in the database, and the error you get is a MongoDB duplicate-key error (code `11000`), not a Mongoose validation error.
4. Queries are lazy. They run when you `await` them.
5. A query returns **Mongoose documents** (heavy objects with methods). `.lean()` returns plain JavaScript objects (faster, but no `toJSON` transform and no virtuals). We use normal documents in this module for the transform.

### 4.4 Making JSON clean

By default a document turns into JSON with `_id` and `__v` (a version key). The app wants `id`. We set a `toJSON` option on every schema:

```js
export const jsonOptions = {
  virtuals: true,        // include the `id` virtual (the string form of _id)
  versionKey: false,     // drop __v
  transform(doc, ret) {
    delete ret._id;      // keep `id`, remove `_id`
    return ret;
  },
};
```

`res.json(doc)` calls `toJSON` automatically.

---

## 5. Relations

MongoDB has no joins by default. You choose between two designs.

### 5.1 Embed or reference

| | **Embed** (put it inside the document) | **Reference** (store the other document's id) |
|---|---|---|
| Example | address inside a user | comments pointing at a post |
| Read | one query | extra query or `populate` |
| Good when | data is small, owned by the parent, always read together | data is large, grows without limit, or is used on its own |
| Watch out for | the 16 MB document limit, duplicated data | more queries |

**Comments** can grow forever and are queried by themselves, so they are **separate documents that reference the post**. A user's **name** is shown on every post but belongs to the user, so posts **reference** the user too.

### 5.2 `ref` and `populate`

```js
author: { type: Schema.Types.ObjectId, ref: "User", required: true }
```

A post stores only the author's `_id`. To get the author's details:

```js
const posts = await Post.find().populate("author", "name avatarUrl");
// post.author is now { id, name, avatarUrl } instead of just an id
```

The second argument picks which fields to bring. **Always pick fields**, so you never leak things like an email or password hash.

`populate` runs **an extra query** behind the scenes, so don't use it carelessly in huge loops.

### 5.3 Denormalized counters

To show "12 comments" on every post, we could count comments per post each time (slow at scale). Instead we **store a counter on the post** (`commentsCount`) and update it with `$inc` when a comment is added. Faster to read, a little more work to keep right. You'll see this trade-off a lot.

The two writes (insert comment, increment counter) are not one atomic operation. A **transaction** makes them atomic (Atlas supports them). For a counter, small drift is acceptable and can be fixed by recounting.

### 5.4 Cascading deletes

MongoDB doesn't delete a post's comments when you delete the post. **You** do it: `Comment.deleteMany({ post: id })`.

---

## 6. Indexes

An **index** is a sorted lookup structure, like an index in a book. Without one, MongoDB scans every document ("collection scan") to answer a query. With one, it jumps straight there.

```js
commentSchema.index({ post: 1, _id: 1 });     // 1 = ascending, -1 = descending
```

**Rules of thumb:**

- Index the fields you **filter and sort by**. Comments are always fetched by `post`, so `post` is indexed.
- A **compound index** (several fields) serves queries that use its fields in order from the left.
- `_id` is always indexed.
- `unique` indexes also enforce "no duplicates" (like emails in Module 9).
- Every index **speeds reads but slows writes** and uses memory. Don't index everything.
- Check what a query does: `db.comments.find({ post: ObjectId("...") }).explain("executionStats")`. Look for `IXSCAN` (good, uses an index) versus `COLLSCAN` (bad, scans everything).

Mongoose builds the indexes you declare when the app starts (`autoIndex`, on by default). In big production databases teams often create indexes deliberately instead.

---

## 7. Pagination

In Module 7 you paged with numbers (`?page=2`), which is **offset pagination**: skip `(page-1) × limit` documents. It has two problems on a live feed:

1. **Shifting results:** if a new post is added while you read page 1, then page 2 shows one item you already saw (duplicates). If one is deleted, you skip an item.
2. **Slow deep pages:** `skip(10000)` still walks past 10,000 documents.

**Cursor pagination** asks "give me the 10 items **older than this one**":

```
GET /posts?limit=10                          → items 50..41, nextCursor = "<id of #41>"
GET /posts?limit=10&before=<id of #41>       → items 40..31
```

We use `_id` as the cursor, because ObjectIds increase over time. The query is `{ _id: { $lt: before } }` sorted by `_id` descending. It's stable (new posts don't shift older pages) and fast (uses the `_id` index).

**The "limit + 1" trick:** ask for `limit + 1` documents. If you got more than `limit`, there's another page (`hasMore`), and you drop the extra one.

Use **offset** when users jump to arbitrary page numbers (admin tables). Use **cursors** for feeds and infinite scroll.

---

## 8. File uploads

### 8.1 How an upload travels

A normal JSON body can't carry a file efficiently. Files are sent as **`multipart/form-data`**: the body is split into parts, one per field or file. In Express you need middleware that understands it. We use **Multer**.

```bash
npm install multer
```

### 8.2 Our design: two steps

1. The app uploads the image to `POST /api/uploads` and gets back a URL like `/uploads/3f2a....jpg`.
2. The app creates the post with `imageUrl: "/uploads/3f2a....jpg"`.

Why two steps: the post request stays plain JSON with normal validation, and uploads can be reused or retried on their own.

### 8.3 Multer setup rules

- **Never** register Multer for the whole app. Use it only on the routes that accept files.
- Always set **limits** (`fileSize`, `files`).
- Always use a **`fileFilter`** to accept only the types you expect.
- **Never use the client's file name.** A name like `../../etc/passwd` is dangerous, and names can collide. Generate your own (`crypto.randomUUID()`) and choose the extension from the **checked MIME type**.
- The MIME type from the client can be faked. For real products also check the file's actual content (the "magic bytes", for example with the `file-type` package). That's a challenge at the end.
- Serve uploaded files from a folder with `express.static`.

### 8.4 Where files live

Saving files on the server's disk is fine for development. On most hosting platforms the disk is **temporary** (files vanish when the server restarts or redeploys). In production you use **object storage** such as Amazon S3, Cloudflare R2 or Cloudinary. The usual pattern is that the server hands the app a short-lived signed upload URL, and the app uploads straight to the storage service. We note that in Module 11. Because our code stores only a **path string** in the database, switching storage later changes little.

### 8.5 Sending a file from React Native

```ts
const form = new FormData();
form.append("image", { uri, name: "photo.jpg", type: "image/jpeg" } as unknown as Blob);
await api.post("/uploads", form, { headers: { "Content-Type": "multipart/form-data" } });
```

React Native's `FormData` accepts an object with `uri`, `name` and `type` for files. TypeScript doesn't know that, hence the cast.

---

## 9. The plan for the app

Real databases give every document an ObjectId **string** instead of a number, and posts now have authors. So the app changes:

| Before | After |
|---|---|
| `id: number` | `id: string` (24 hex characters) |
| `userId: number` | `author: { id, name, avatarUrl }` |
| paging with `page` | cursor paging with `before` |
| comments with `name`, `email` | comments with `author` and `createdAt` |
| no images | `imageUrl`, `place` on posts |
| Search tab opens post by number | Search tab searches text |

Build 11 gives the full replacement for each affected file.

---

## 10. Build 1: install and set up

In `practice/server`:

```bash
npm install mongoose multer
mkdir -p src/models src/scripts
```

**Edit `package.json`:** add a seed script to `scripts`:

```json
"scripts": {
  "dev": "node --watch --env-file=.env src/server.js",
  "start": "node --env-file=.env src/server.js",
  "seed": "node --env-file=.env src/scripts/seed.js"
},
```

**Edit `.gitignore`:**

```
node_modules
.env
uploads
```

**Edit `.env`:** add your connection string (**with the database name**) and upload settings:

```
NODE_ENV=development
PORT=3000
HOST=0.0.0.0
MONGODB_URI=mongodb+srv://myuser:mypassword@cluster0.abcde.mongodb.net/miniSocial?retryWrites=true&w=majority
UPLOAD_DIR=uploads
MAX_UPLOAD_MB=5
```

(Or for local MongoDB: `MONGODB_URI=mongodb://127.0.0.1:27017/miniSocial`.)

**Edit `.env.example`** (committed, with no real secrets):

```
NODE_ENV=development
PORT=3000
HOST=0.0.0.0
MONGODB_URI=mongodb://127.0.0.1:27017/miniSocial
UPLOAD_DIR=uploads
MAX_UPLOAD_MB=5
```

Run `git status` and confirm `.env` is **not** listed.

---

## 11. Build 2: environment and database connection

**File:** `src/config/env.js` (replace the whole file)

```js
import { z } from "zod";

const schema = z.object({
  NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
  PORT: z.coerce.number().int().positive().default(3000),
  HOST: z.string().default("0.0.0.0"),
  MONGODB_URI: z
    .string()
    .regex(/^mongodb(\+srv)?:\/\//, "must start with mongodb:// or mongodb+srv://"),
  UPLOAD_DIR: z.string().default("uploads"),
  MAX_UPLOAD_MB: z.coerce.number().positive().default(5),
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

**Explanation:** two new required or defaulted settings. `MONGODB_URI` has no default, so a missing value stops the server at startup with a clear message. The regex only checks that it looks like a MongoDB URI.

**File:** `src/config/db.js`

```js
import mongoose from "mongoose";
import { env } from "./env.js";

export async function connectDb() {
  mongoose.connection.on("disconnected", () => {
    console.warn("MongoDB disconnected");
  });
  mongoose.connection.on("reconnected", () => {
    console.log("MongoDB reconnected");
  });

  await mongoose.connect(env.MONGODB_URI, {
    serverSelectionTimeoutMS: 8000,
  });

  console.log(`MongoDB connected (database: ${mongoose.connection.name})`);
}

export async function disconnectDb() {
  await mongoose.connection.close();
}
```

**Explanation**

- `mongoose.connect(uri, options)` opens the connection pool. It returns a Promise, so we `await` it, and the server doesn't start listening until it succeeds.
- `serverSelectionTimeoutMS: 8000` makes a bad address or blocked IP fail after 8 seconds with a clear error, instead of hanging for 30.
- The two event listeners log connection drops. Mongoose reconnects automatically.
- `disconnectDb` is for clean shutdown.

**File:** `src/server.js` (replace the whole file)

```js
import { createApp } from "./app.js";
import { env } from "./config/env.js";
import { connectDb, disconnectDb } from "./config/db.js";

try {
  await connectDb();
} catch (error) {
  console.error("Could not connect to MongoDB:", error.message);
  process.exit(1);
}

const app = createApp();

const server = app.listen(env.PORT, env.HOST, () => {
  console.log(`API running at http://${env.HOST}:${env.PORT} (${env.NODE_ENV})`);
});

function shutdown(signal) {
  console.log(`${signal} received, shutting down...`);
  server.close(async () => {
    await disconnectDb();
    process.exit(0);
  });
}

process.on("SIGINT", () => shutdown("SIGINT"));
process.on("SIGTERM", () => shutdown("SIGTERM"));
```

**Explanation**

- **Top-level `await`** works because the project uses ES modules. The server connects to the database first, and only then listens. Without a database, the server can't do its job, so it exits with code 1.
- On shutdown: stop accepting requests, let running ones finish, **then** close the database connection, then exit.

---

## 12. Build 3: models

**File:** `src/models/jsonOptions.js`

```js
export const jsonOptions = {
  virtuals: true,
  versionKey: false,
  transform(doc, ret) {
    delete ret._id;
    return ret;
  },
};
```

**File:** `src/models/User.js`

```js
import mongoose from "mongoose";
import { jsonOptions } from "./jsonOptions.js";

const { Schema, model } = mongoose;

const userSchema = new Schema(
  {
    name: { type: String, required: true, trim: true, maxlength: 60 },
    email: {
      type: String,
      required: true,
      unique: true,
      lowercase: true,
      trim: true,
    },
    avatarUrl: { type: String, default: "" },
  },
  { timestamps: true, toJSON: jsonOptions }
);

export const User = model("User", userSchema);
```

**Explanation**

- `lowercase: true` and `trim: true` clean the email before saving, so `Ali@Mail.com ` and `ali@mail.com` are the same.
- `unique: true` creates a unique **index** on `email` (remember: it's an index, not a validator). A second user with the same email gets a duplicate-key error (code `11000`) that we turn into a 409 in Build 8.
- In Module 9 this model gains a password hash and login.

**File:** `src/models/Post.js`

```js
import mongoose from "mongoose";
import { jsonOptions } from "./jsonOptions.js";

const { Schema, model } = mongoose;

const postSchema = new Schema(
  {
    author: { type: Schema.Types.ObjectId, ref: "User", required: true },
    title: { type: String, required: true, trim: true, maxlength: 120 },
    body: { type: String, required: true, trim: true, maxlength: 2000 },
    imageUrl: { type: String, default: "" },
    place: { type: String, default: "", trim: true, maxlength: 120 },
    commentsCount: { type: Number, default: 0, min: 0 },
  },
  { timestamps: true, toJSON: jsonOptions }
);

postSchema.index({ author: 1, _id: -1 });

export const Post = model("Post", postSchema);
```

**Explanation**

- `author` stores a **reference** (an ObjectId) to a `User`. `ref: "User"` tells `populate` which model to use.
- The compound index `{ author: 1, _id: -1 }` will serve "this user's posts, newest first" (profile pages later).
- Mongoose validation (`required`, `maxlength`) is a **second line of defense** behind Zod. Zod guards the API, the schema guards the database.

**File:** `src/models/Comment.js`

```js
import mongoose from "mongoose";
import { jsonOptions } from "./jsonOptions.js";

const { Schema, model } = mongoose;

const commentSchema = new Schema(
  {
    post: { type: Schema.Types.ObjectId, ref: "Post", required: true },
    author: { type: Schema.Types.ObjectId, ref: "User", required: true },
    body: { type: String, required: true, trim: true, maxlength: 500 },
  },
  { timestamps: true, toJSON: jsonOptions }
);

commentSchema.index({ post: 1, _id: 1 });

export const Comment = model("Comment", commentSchema);
```

**Explanation:** a comment references both its post and its author. The index `{ post: 1, _id: 1 }` makes "all comments of this post, oldest first" fast.

---

## 13. Build 4: seed script

A seed script fills the database with realistic test data, so you can start fresh any time.

**File:** `src/scripts/seed.js`

```js
import { env } from "../config/env.js";
import { connectDb, disconnectDb } from "../config/db.js";
import { User } from "../models/User.js";
import { Post } from "../models/Post.js";
import { Comment } from "../models/Comment.js";

if (env.NODE_ENV === "production") {
  console.error("Refusing to seed a production database.");
  process.exit(1);
}

await connectDb();

await Promise.all([
  User.deleteMany({}),
  Post.deleteMany({}),
  Comment.deleteMany({}),
]);

const users = await User.insertMany(
  Array.from({ length: 5 }, (_, i) => ({
    name: `Demo User ${i + 1}`,
    email: `user${i + 1}@example.com`,
    avatarUrl: `https://picsum.photos/seed/user${i + 1}/100`,
  }))
);

const posts = await Post.insertMany(
  Array.from({ length: 50 }, (_, i) => ({
    author: users[i % users.length]._id,
    title: `Sample post ${i + 1}`,
    body: `This is the body of sample post ${i + 1}. It was created by the seed script.`,
    commentsCount: 3,
  }))
);

const comments = posts.flatMap((post, i) =>
  Array.from({ length: 3 }, (_, c) => ({
    post: post._id,
    author: users[(i + c + 1) % users.length]._id,
    body: `Comment ${c + 1} on "${post.title}".`,
  }))
);
await Comment.insertMany(comments);

console.log(
  `Seeded ${users.length} users, ${posts.length} posts, ${comments.length} comments.`
);

await disconnectDb();
```

**Explanation**

- **It refuses to run in production**, because it deletes everything first. Scripts that destroy data need guard rails.
- `deleteMany({})` (empty filter) removes all documents in each collection. `Promise.all` runs the three deletes at the same time.
- `insertMany` inserts many documents in one request, and returns them with their new `_id`s.
- `i % users.length` spreads posts evenly across the five users.
- `commentsCount: 3` matches the three comments we create for each post, so the counters start correct.
- The script imports `connectDb`, so it uses the same `.env` and validation.

**Run it:**

```bash
npm run seed
```

You should see `Seeded 5 users, 50 posts, 150 comments.` Look in Compass or Atlas: three collections (`users`, `posts`, `comments`).

---

## 14. Build 5: schemas

**File:** `src/schemas/posts.schemas.js` (replace the whole file)

```js
import { z } from "zod";

const objectId = z.string().regex(/^[0-9a-fA-F]{24}$/, "Invalid id");

const uploadPath = z
  .string()
  .regex(/^\/uploads\/[\w-]+\.(jpg|png|webp|heic)$/, "Invalid image path");

export const idParams = z.object({
  id: objectId,
});

export const listQuery = z.object({
  limit: z.coerce.number().int().min(1).max(50).default(10),
  before: objectId.optional(),
  search: z.string().trim().min(1).max(60).optional(),
});

export const createPostBody = z.object({
  title: z.string().trim().min(1).max(120),
  body: z.string().trim().min(1).max(2000),
  imageUrl: uploadPath.optional(),
  place: z.string().trim().max(120).optional(),
});

export const updatePostBody = z
  .object({
    title: z.string().trim().min(1).max(120),
    body: z.string().trim().min(1).max(2000),
    place: z.string().trim().max(120),
  })
  .partial()
  .refine((value) => Object.keys(value).length > 0, {
    message: "Provide at least one field to update",
  });

export const createCommentBody = z.object({
  body: z.string().trim().min(1).max(500),
});
```

**Explanation**

- `objectId` checks a string has exactly 24 hex characters. Validating this **before** touching the database prevents Mongoose "CastError"s and ugly 500s for ids like `abc`.
- `uploadPath` only allows paths that look like **our own uploads** (`/uploads/<uuid>.jpg`). Without this, a client could set `imageUrl` to any address, including malicious ones.
- `listQuery` is now cursor-based: `limit`, optional `before` (an id), optional `search` text.
- `createPostBody` **no longer has `userId`**. The client must not choose who the author is. The server decides (for now a demo user, from Module 9 the signed-in user).
- `createCommentBody` has one field.

---

## 15. Build 6: services

**File:** `src/services/users.service.js`

```js
import { User } from "../models/User.js";
import { HttpError } from "../utils/HttpError.js";

// Placeholder until Module 9: everyone is "the first user".
export async function getCurrentUser() {
  const user = await User.findOne().sort({ _id: 1 });
  if (!user) {
    throw new HttpError(500, "No users found. Run: npm run seed");
  }
  return user;
}
```

**Explanation:** there's no login yet, so `getCurrentUser` returns the first user in the database. Module 9 replaces this one function with the real signed-in user, and nothing else has to change. That is why it's isolated in its own function.

**File:** `src/services/posts.service.js` (replace the whole file)

```js
import { Post } from "../models/Post.js";
import { Comment } from "../models/Comment.js";
import { HttpError } from "../utils/HttpError.js";
import { getCurrentUser } from "./users.service.js";

const AUTHOR_FIELDS = "name avatarUrl";

function escapeRegex(text) {
  return text.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
}

export async function listPosts({ limit, before, search }) {
  const filter = {};

  if (before) {
    filter._id = { $lt: before };
  }

  if (search) {
    const pattern = new RegExp(escapeRegex(search), "i");
    filter.$or = [{ title: pattern }, { body: pattern }];
  }

  const docs = await Post.find(filter)
    .sort({ _id: -1 })
    .limit(limit + 1)
    .populate("author", AUTHOR_FIELDS);

  const hasMore = docs.length > limit;
  const data = hasMore ? docs.slice(0, limit) : docs;

  return {
    data,
    nextCursor: hasMore ? data[data.length - 1].id : null,
    hasMore,
  };
}

export async function getPost(id) {
  const post = await Post.findById(id).populate("author", AUTHOR_FIELDS);
  if (!post) {
    throw new HttpError(404, "Post not found");
  }
  return post;
}

export async function createPost({ title, body, imageUrl, place }) {
  const author = await getCurrentUser();

  const post = await Post.create({
    author: author._id,
    title,
    body,
    imageUrl: imageUrl ?? "",
    place: place ?? "",
  });

  await post.populate("author", AUTHOR_FIELDS);
  return post;
}

export async function updatePost(id, changes) {
  const post = await Post.findByIdAndUpdate(
    id,
    { $set: changes },
    { new: true, runValidators: true }
  ).populate("author", AUTHOR_FIELDS);

  if (!post) {
    throw new HttpError(404, "Post not found");
  }
  return post;
}

export async function deletePost(id) {
  const post = await Post.findByIdAndDelete(id);
  if (!post) {
    throw new HttpError(404, "Post not found");
  }
  await Comment.deleteMany({ post: id });
}

export async function listComments(postId) {
  const exists = await Post.exists({ _id: postId });
  if (!exists) {
    throw new HttpError(404, "Post not found");
  }

  return Comment.find({ post: postId })
    .sort({ _id: 1 })
    .limit(200)
    .populate("author", AUTHOR_FIELDS);
}

export async function createComment(postId, { body }) {
  const exists = await Post.exists({ _id: postId });
  if (!exists) {
    throw new HttpError(404, "Post not found");
  }

  const author = await getCurrentUser();

  const comment = await Comment.create({
    post: postId,
    author: author._id,
    body,
  });
  await Post.updateOne({ _id: postId }, { $inc: { commentsCount: 1 } });

  await comment.populate("author", AUTHOR_FIELDS);
  return comment;
}
```

**Explanation**

*`listPosts` (cursor pagination)*

- `filter._id = { $lt: before }` means "older than the cursor". It's added only if the client sent `before`.
- `search`: `escapeRegex` neutralizes special regex characters in what the user typed. **Never put raw user input into a `RegExp`**, or someone can send a pattern that slows or breaks your server. `"i"` makes it case-insensitive. `$or` matches title **or** body.
- `.sort({ _id: -1 })` newest first. `.limit(limit + 1)` fetches one extra to detect `hasMore` (Part 7).
- `.populate("author", AUTHOR_FIELDS)` replaces the author id with `{ id, name, avatarUrl }`.
- `nextCursor` is the id of the **last item we return**. The client sends it back as `before`.
- Note this search uses a regex without a text index, so it scans documents. It's fine for learning. For real search use a **text index** or Atlas Search (challenge).

*`getPost`* uses `findById`. It returns `null` if missing, which we turn into a 404.

*`createPost`*

- The author comes from `getCurrentUser()`, not from the request.
- `Post.create` inserts. Mongoose applies schema validation and defaults here.
- `await post.populate(...)` fills in the author **on the document we just created**, so the response has the same shape as other posts.

*`updatePost`* uses `$set` to change only given fields, `{ new: true }` to return the **updated** document, and `{ runValidators: true }` so schema rules still apply.

*`deletePost`* deletes the post, then **manually cascades** to its comments.

*`listComments`* checks the post exists first (`Post.exists` returns a tiny object or `null`, and is cheaper than loading the whole post), then returns up to 200 comments, oldest first.

*`createComment`* inserts the comment, then atomically bumps the post's `commentsCount` with `$inc`.

---

## 16. Build 7: controllers and routes

**File:** `src/controllers/posts.controller.js` (replace the whole file)

```js
import * as postsService from "../services/posts.service.js";

export async function list(req, res) {
  const { query } = res.locals.validated;
  res.json(await postsService.listPosts(query));
}

export async function getOne(req, res) {
  const { params } = res.locals.validated;
  res.json(await postsService.getPost(params.id));
}

export async function create(req, res) {
  const { body } = res.locals.validated;
  const post = await postsService.createPost(body);
  res.status(201).location(`/api/posts/${post.id}`).json(post);
}

export async function update(req, res) {
  const { params, body } = res.locals.validated;
  res.json(await postsService.updatePost(params.id, body));
}

export async function remove(req, res) {
  const { params } = res.locals.validated;
  await postsService.deletePost(params.id);
  res.status(204).end();
}

export async function listComments(req, res) {
  const { params } = res.locals.validated;
  res.json(await postsService.listComments(params.id));
}

export async function createComment(req, res) {
  const { params, body } = res.locals.validated;
  const comment = await postsService.createComment(params.id, body);
  res.status(201).json(comment);
}
```

**Explanation:** the same thin controllers as Module 7, but now `async`, with `await` on each service call. **Don't forget `await`.** Without it you'd send a Promise object instead of data. In Express 5, if a service throws (for example the 404), the error goes straight to the error handler.

**File:** `src/routes/posts.routes.js` (replace the whole file)

```js
import { Router } from "express";
import { validate } from "../middleware/validate.js";
import * as controller from "../controllers/posts.controller.js";
import {
  createCommentBody,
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
router.post(
  "/:id/comments",
  validate({ params: idParams, body: createCommentBody }),
  controller.createComment
);

export default router;
```

Only one new route (`POST /:id/comments`). Everything else is the same as Module 7: **the route layer didn't have to change for the database switch**. That is the layered structure paying off.

---

## 17. Build 8: error handler

Database libraries produce their own error types. Translate them into clean API errors.

**File:** `src/middleware/errorHandler.js` (replace the whole file)

```js
import multer from "multer";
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

  if (err instanceof multer.MulterError) {
    const tooLarge = err.code === "LIMIT_FILE_SIZE";
    return res.status(tooLarge ? 413 : 400).json({
      error: {
        message: tooLarge
          ? `Image is too large (max ${env.MAX_UPLOAD_MB} MB)`
          : `Upload error: ${err.message}`,
      },
    });
  }

  if (err.name === "ValidationError" && err.errors) {
    return res.status(400).json({
      error: {
        message: "Validation failed",
        details: Object.values(err.errors).map((e) => ({
          path: e.path,
          message: e.message,
        })),
      },
    });
  }

  if (err.name === "CastError") {
    return res.status(400).json({
      error: { message: `Invalid value for ${err.path}` },
    });
  }

  if (err.code === 11000) {
    return res.status(409).json({
      error: { message: "That value is already in use" },
    });
  }

  if (typeof err.status === "number" && err.status < 500 && err.expose) {
    return res.status(err.status).json({
      error: {
        message:
          err.type === "entity.parse.failed" ? "Invalid JSON body" : err.message,
      },
    });
  }

  console.error(err);
  res.status(500).json({
    error: {
      message:
        env.NODE_ENV === "production" ? "Internal server error" : err.message,
    },
  });
}
```

**Explanation of the new cases**

- **Multer errors** (`MulterError`): `LIMIT_FILE_SIZE` becomes **413 Payload Too Large**, other upload problems (like a wrong field name) become 400.
- **Mongoose `ValidationError`**: the schema rejected the data. 400 with the failing paths.
- **`CastError`**: a value couldn't be converted (like a bad ObjectId that slipped past Zod). 400.
- **Code `11000`**: MongoDB's duplicate-key error, from a `unique` index. **409 Conflict.** We don't echo the message, because it can reveal internal details.
- The order matters: specific errors first, generic last.

---

## 18. Build 9: uploads

**File:** `src/middleware/upload.js`

```js
import crypto from "node:crypto";
import fs from "node:fs";
import path from "node:path";
import multer from "multer";
import { env } from "../config/env.js";
import { HttpError } from "../utils/HttpError.js";

export const uploadsDir = path.resolve(env.UPLOAD_DIR);
fs.mkdirSync(uploadsDir, { recursive: true });

const EXTENSIONS = {
  "image/jpeg": "jpg",
  "image/png": "png",
  "image/webp": "webp",
  "image/heic": "heic",
  "image/heif": "heic",
};

const storage = multer.diskStorage({
  destination: (req, file, cb) => cb(null, uploadsDir),
  filename: (req, file, cb) => {
    cb(null, `${crypto.randomUUID()}.${EXTENSIONS[file.mimetype]}`);
  },
});

export const uploadImage = multer({
  storage,
  limits: { fileSize: env.MAX_UPLOAD_MB * 1024 * 1024, files: 1 },
  fileFilter: (req, file, cb) => {
    if (EXTENSIONS[file.mimetype]) {
      cb(null, true);
    } else {
      cb(new HttpError(415, "Only JPEG, PNG, WebP or HEIC images are allowed"));
    }
  },
}).single("image");
```

**Explanation**

- `path.resolve(env.UPLOAD_DIR)` makes an absolute folder path. `fs.mkdirSync(..., { recursive: true })` creates it if missing.
- `EXTENSIONS` is an **allow-list** of accepted image types, mapping MIME type to file extension.
- **`filename`** ignores the client's name entirely: a random UUID plus the extension from the checked MIME type. No collisions, no path tricks.
- **`limits`**: maximum file size (from `MAX_UPLOAD_MB`) and only one file per request.
- **`fileFilter`**: accept only allow-listed types. `cb(null, true)` accepts, passing an error rejects. We reject with a **415 Unsupported Media Type**.
- `.single("image")` means: expect exactly one file in a form field named **`image`**. The app must use that name.
- We export the middleware **configured for one purpose** and attach it only to the upload route.

**File:** `src/routes/uploads.routes.js`

```js
import { Router } from "express";
import { uploadImage } from "../middleware/upload.js";
import { HttpError } from "../utils/HttpError.js";

const router = Router();

router.post("/", uploadImage, (req, res) => {
  if (!req.file) {
    throw new HttpError(400, "No image uploaded (use the form field name: image)");
  }
  res.status(201).json({ url: `/uploads/${req.file.filename}` });
});

export default router;
```

**Explanation:** `uploadImage` runs first and saves the file, setting `req.file`. If no file arrived, we answer 400. Otherwise we return the **relative URL** where the file can be fetched.

**Edit `src/routes/index.js`:** add the import and mount it.

```js
import uploadsRoutes from "./uploads.routes.js";

// after router.use("/posts", postsRoutes);
router.use("/uploads", uploadsRoutes);
```

**Edit `src/app.js`:** serve the files, and allow other origins to load images. Add these imports:

```js
import { uploadsDir } from "./middleware/upload.js";
```

Change the helmet line:

```js
app.use(helmet({ crossOriginResourcePolicy: { policy: "cross-origin" } }));
```

Add the static route **before** `app.use("/api", routes)`:

```js
app.use("/uploads", express.static(uploadsDir, { maxAge: "7d", immutable: true }));
```

**Explanation**

- `express.static(folder)` serves every file in the folder at `/uploads/<name>`. Because each file has a unique random name and never changes, `immutable` and a 7-day cache are safe.
- Helmet's default blocks other origins from embedding your resources. The relaxed `cross-origin` setting matters for the web version and browser tools. Native apps don't enforce it.
- **Two different things share a name:** `POST /api/uploads` (API, upload a file) and `GET /uploads/<file>` (static, download one).
- **Right now anyone can upload.** In Module 9 you protect this route with login.

---

## 19. Build 10: test the API

Start the server: `npm run dev`. You should see both `MongoDB connected (database: miniSocial)` and `API running at ...`.

```bash
# first page (newest first)
curl "http://localhost:3000/api/posts?limit=3"
```

The response now looks like this (ids are real ObjectIds):

```json
{
  "data": [
    { "id": "66f...", "title": "Sample post 50", "body": "...", "imageUrl": "", "place": "",
      "commentsCount": 3, "author": { "id": "66f...", "name": "Demo User 5", "avatarUrl": "..." },
      "createdAt": "...", "updatedAt": "..." }
  ],
  "nextCursor": "66f...",
  "hasMore": true
}
```

```bash
# next page: use the nextCursor from the previous response
curl "http://localhost:3000/api/posts?limit=3&before=PASTE_NEXT_CURSOR_HERE"

# search
curl "http://localhost:3000/api/posts?search=post%2012"

# one post (use a real id from the list)
curl http://localhost:3000/api/posts/PASTE_ID

# comments
curl http://localhost:3000/api/posts/PASTE_ID/comments

# add a comment
curl -X POST http://localhost:3000/api/posts/PASTE_ID/comments \
  -H "Content-Type: application/json" -d '{"body":"Nice post!"}'

# create a post
curl -X POST http://localhost:3000/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"Stored in MongoDB","body":"Survives restarts now"}'

# edit it
curl -X PATCH http://localhost:3000/api/posts/PASTE_NEW_ID \
  -H "Content-Type: application/json" -d '{"title":"Edited"}'

# delete it
curl -i -X DELETE http://localhost:3000/api/posts/PASTE_NEW_ID
```

**Upload test.** Put any photo at `~/Desktop/photo.jpg`:

```bash
curl -F "image=@$HOME/Desktop/photo.jpg" http://localhost:3000/api/uploads
```

Expected: `{"url":"/uploads/3f2a....jpg"}`. Open `http://localhost:3000/uploads/3f2a....jpg` in a browser: your photo. Look in `server/uploads/`.

**Failure tests (all should give clean errors):**

```bash
# invalid id -> 400
curl -i http://localhost:3000/api/posts/abc

# valid-looking id that doesn't exist -> 404
curl -i http://localhost:3000/api/posts/000000000000000000000000

# bad cursor -> 400
curl -i "http://localhost:3000/api/posts?before=nope"

# wrong file type -> 415
curl -i -F "image=@./package.json;type=text/plain" http://localhost:3000/api/uploads

# wrong field name -> 400
curl -i -F "file=@$HOME/Desktop/photo.jpg" http://localhost:3000/api/uploads

# imageUrl that isn't one of our uploads -> 400
curl -i -X POST http://localhost:3000/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"x","body":"y","imageUrl":"https://evil.example/x.jpg"}'
```

**The persistence test:** create a post, **stop the server (Ctrl + C), start it again**, list posts: your post is still there.

**Look at the data directly.** In Compass or mongosh, open the `posts` collection and find the post you created. Notice `author` is only an id there, and `__v` and `_id` exist in the database even though the API hides `__v` and renames `_id`.

**See an index at work** (in mongosh, using a real post `_id`):

```js
db.comments.find({ post: ObjectId("PASTE_POST_ID") }).explain("executionStats")
```

Find `winningPlan`. You should see `IXSCAN` (it used our `{ post, _id }` index) and `totalDocsExamined` close to the number of comments returned.

---

## 20. Build 11: update the app

Now the app. All in `practice/mobile` (your source root, see Module 6 Part 0).

### 20.1 Types

**File:** `lib/types.ts` (replace the whole file)

```ts
export type Author = {
  id: string;
  name: string;
  avatarUrl: string;
};

export type ApiPost = {
  id: string;
  title: string;
  body: string;
  imageUrl: string;
  place: string;
  commentsCount: number;
  author: Author;
  createdAt: string;
  updatedAt: string;
};

export type ApiComment = {
  id: string;
  post: string;
  body: string;
  author: Author;
  createdAt: string;
};

export type PostsPage = {
  data: ApiPost[];
  nextCursor: string | null;
  hasMore: boolean;
};

export type NewPostInput = {
  title: string;
  body: string;
  imageUrl?: string;
  place?: string;
};
```

### 20.2 Media helper

**File:** `lib/media.ts`

```ts
const apiUrl = process.env.EXPO_PUBLIC_API_URL ?? "";

export const API_ORIGIN = apiUrl.replace(/\/api\/?$/, "");

export function mediaUrl(path: string) {
  if (!path) return "";
  if (path.startsWith("http")) return path;
  return `${API_ORIGIN}${path}`;
}
```

**Explanation:** the server stores and returns **relative** paths like `/uploads/abc.jpg`. The app needs a full address. `API_ORIGIN` is the API URL without its trailing `/api` (`http://192.168.1.23:3000`). `mediaUrl` joins them, and passes through full URLs (like avatar images from picsum) unchanged.

### 20.3 API functions

**File:** `lib/postsApi.ts` (replace the whole file)

```ts
import { api } from "./api";
import {
  ApiComment,
  ApiPost,
  NewPostInput,
  PostsPage,
} from "./types";

export const PAGE_SIZE = 10;

type GetPostsOptions = {
  cursor?: string | null;
  search?: string;
  limit?: number;
};

export async function getPosts(
  { cursor, search, limit = PAGE_SIZE }: GetPostsOptions,
  signal?: AbortSignal
) {
  const { data } = await api.get<PostsPage>("/posts", {
    params: { limit, before: cursor ?? undefined, search },
    signal,
  });
  return data;
}

export async function getPost(id: string, signal?: AbortSignal) {
  const { data } = await api.get<ApiPost>(`/posts/${id}`, { signal });
  return data;
}

export async function getComments(postId: string, signal?: AbortSignal) {
  const { data } = await api.get<ApiComment[]>(`/posts/${postId}/comments`, {
    signal,
  });
  return data;
}

export async function createPost(input: NewPostInput) {
  const { data } = await api.post<ApiPost>("/posts", input);
  return data;
}

export async function createComment(postId: string, body: string) {
  const { data } = await api.post<ApiComment>(`/posts/${postId}/comments`, {
    body,
  });
  return data;
}

type UploadInput = {
  uri: string;
  mimeType?: string | null;
  fileName?: string | null;
};

export async function uploadImage({ uri, mimeType, fileName }: UploadInput) {
  const form = new FormData();
  form.append("image", {
    uri,
    name: fileName ?? "photo.jpg",
    type: mimeType ?? "image/jpeg",
  } as unknown as Blob);

  const { data } = await api.post<{ url: string }>("/uploads", form, {
    headers: { "Content-Type": "multipart/form-data" },
    timeout: 30000,
  });
  return data.url;
}
```

**Explanation**

- `getPosts` takes one **options object** (`{ cursor, search, limit }`), which reads better than three positional arguments. Axios drops `undefined` params, so unused ones don't appear in the URL.
- It returns the **whole page object** (`data`, `nextCursor`, `hasMore`), because the infinite query needs the cursor.
- `uploadImage` builds the `FormData` with the field name **`image`** (the server expects exactly that) and a file object `{ uri, name, type }`. A longer timeout (30 s) because uploads are slower than normal requests.
- If uploads fail with a bare "Network Error" even though the server is reachable, tell me, and I'll give you a `fetch`-based fallback for just this call.

### 20.4 Favorites store

Ids are strings now. **File:** `lib/favoritesStore.ts` (replace the whole file)

```ts
import { create } from "zustand";
import { createJSONStorage, persist } from "zustand/middleware";
import AsyncStorage from "@react-native-async-storage/async-storage";

type FavoritesState = {
  ids: string[];
  toggle: (id: string) => void;
  clear: () => void;
};

export const useFavoritesStore = create<FavoritesState>()(
  persist(
    (set) => ({
      ids: [],
      toggle: (id) =>
        set((state) => ({
          ids: state.ids.includes(id)
            ? state.ids.filter((existing) => existing !== id)
            : [...state.ids, id],
        })),
      clear: () => set({ ids: [] }),
    }),
    {
      name: "favorites-v2",
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

**Explanation:** `ids` and `toggle` use strings. The storage key changed from `"favorites"` to `"favorites-v2"`, so the **old saved list of numbers is ignored** instead of breaking things. Changing a persisted shape means bumping the key (or writing a migration).

### 20.5 Post row

**File:** `components/PostRow.tsx` (replace the whole file)

```tsx
import { memo } from "react";
import { Pressable, Text, View } from "react-native";
import { Link } from "expo-router";
import { Image } from "expo-image";
import AnimatedLikeButton from "./AnimatedLikeButton";
import { useFavoritesStore } from "../lib/favoritesStore";
import { mediaUrl } from "../lib/media";
import { ApiPost } from "../lib/types";

type PostRowProps = {
  post: ApiPost;
};

function PostRowBase({ post }: PostRowProps) {
  const isFavorite = useFavoritesStore((state) => state.ids.includes(post.id));
  const toggle = useFavoritesStore((state) => state.toggle);

  return (
    <Link href={{ pathname: "/post/[id]", params: { id: post.id } }} asChild>
      <Pressable className="gap-3 border-b border-gray-200 bg-white p-4 active:bg-gray-100 dark:border-neutral-800 dark:bg-neutral-900 dark:active:bg-neutral-800">
        <View className="flex-row items-center gap-3">
          <Image
            source={{ uri: mediaUrl(post.author.avatarUrl) }}
            style={{ width: 40, height: 40, borderRadius: 20 }}
            contentFit="cover"
          />
          <View className="flex-1">
            <Text
              numberOfLines={1}
              className="font-semibold text-black dark:text-white"
            >
              {post.author.name}
            </Text>
            {post.place ? (
              <Text className="text-xs text-gray-500 dark:text-gray-400">
                {post.place}
              </Text>
            ) : null}
          </View>
          <AnimatedLikeButton
            liked={isFavorite}
            onToggle={() => toggle(post.id)}
            size={24}
          />
        </View>

        <Text
          numberOfLines={1}
          className="text-base font-semibold text-black dark:text-white"
        >
          {post.title}
        </Text>
        <Text numberOfLines={2} className="text-gray-600 dark:text-gray-300">
          {post.body}
        </Text>

        {post.imageUrl ? (
          <Image
            source={{ uri: mediaUrl(post.imageUrl) }}
            style={{ width: "100%", aspectRatio: 4 / 3, borderRadius: 12 }}
            contentFit="cover"
          />
        ) : null}

        <Text className="text-sm text-gray-500 dark:text-gray-400">
          {post.commentsCount} comments
        </Text>
      </Pressable>
    </Link>
  );
}

export default memo(PostRowBase);
```

**Explanation:** the row now looks like a real post: the author's avatar and name, an optional place, title, body preview, an optional image, and the comment count. `post.id` is a string everywhere. Conditional parts use `cond ? <X /> : null` (the safe pattern from Module 2).

### 20.6 Home feed

**File:** `app/(tabs)/index.tsx` (replace the whole file)

```tsx
import { useCallback } from "react";
import {
  ActivityIndicator,
  FlatList,
  ListRenderItemInfo,
  Text,
  View,
} from "react-native";
import { useInfiniteQuery } from "@tanstack/react-query";
import AppButton from "../../components/AppButton";
import PostRow from "../../components/PostRow";
import { getPosts } from "../../lib/postsApi";
import { ApiPost } from "../../lib/types";

export default function HomeScreen() {
  const {
    data,
    isPending,
    isError,
    error,
    refetch,
    isRefetching,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    isFetchNextPageError,
  } = useInfiniteQuery({
    queryKey: ["posts"],
    queryFn: ({ pageParam, signal }) =>
      getPosts({ cursor: pageParam }, signal),
    initialPageParam: null as string | null,
    getNextPageParam: (lastPage) => lastPage.nextCursor,
  });

  const posts = data?.pages.flatMap((page) => page.data) ?? [];

  const renderItem = useCallback(
    ({ item }: ListRenderItemInfo<ApiPost>) => <PostRow post={item} />,
    []
  );

  if (isPending) {
    return (
      <View className="flex-1 items-center justify-center">
        <ActivityIndicator size="large" />
      </View>
    );
  }

  if (isError && posts.length === 0) {
    return (
      <View className="flex-1 items-center justify-center gap-4 p-6">
        <Text className="text-center text-red-500">{error.message}</Text>
        <AppButton title="Try again" onPress={() => refetch()} />
      </View>
    );
  }

  const footer = isFetchingNextPage ? (
    <View className="py-6">
      <ActivityIndicator />
    </View>
  ) : isFetchNextPageError ? (
    <View className="items-center gap-3 py-6">
      <Text className="text-gray-500 dark:text-gray-400">
        Couldn't load more.
      </Text>
      <AppButton
        title="Try again"
        variant="outline"
        onPress={() => fetchNextPage()}
      />
    </View>
  ) : !hasNextPage ? (
    <Text className="py-6 text-center text-gray-500 dark:text-gray-400">
      You are all caught up.
    </Text>
  ) : null;

  return (
    <FlatList
      data={posts}
      keyExtractor={(item) => item.id}
      renderItem={renderItem}
      ListFooterComponent={footer}
      refreshing={isRefetching && !isFetchingNextPage}
      onRefresh={() => refetch()}
      onEndReached={() => {
        if (hasNextPage && !isFetchingNextPage && !isFetchNextPageError) {
          fetchNextPage();
        }
      }}
      onEndReachedThreshold={0.5}
    />
  );
}
```

**What changed from Module 5:**

- `queryFn` passes `pageParam` as the **cursor**. The first page's cursor is `null`.
- `initialPageParam: null as string | null` tells TypeScript the cursor's type.
- `getNextPageParam: (lastPage) => lastPage.nextCursor` returns the server's cursor. When it's `null`, TanStack Query knows there are no more pages and `hasNextPage` becomes `false`. **No page-length guessing anymore.**
- Pages are now **objects** (`{ data, nextCursor, hasMore }`), so we join them with `flatMap((page) => page.data)`.
- `keyExtractor` returns `item.id` (already a string).

### 20.7 Post detail with comments

**File:** `app/post/[id].tsx` (replace the whole file)

```tsx
import { useState } from "react";
import {
  ActivityIndicator,
  Pressable,
  ScrollView,
  Text,
  TextInput,
  View,
  useColorScheme,
} from "react-native";
import { Stack, router, useLocalSearchParams } from "expo-router";
import { Image } from "expo-image";
import { Ionicons } from "@expo/vector-icons";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import AppButton from "../../components/AppButton";
import { ApiError } from "../../lib/api";
import { useFavoritesStore } from "../../lib/favoritesStore";
import { mediaUrl } from "../../lib/media";
import { createComment, getComments, getPost } from "../../lib/postsApi";
import { ApiComment } from "../../lib/types";

const OBJECT_ID = /^[0-9a-fA-F]{24}$/;

export default function PostDetail() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const isDark = useColorScheme() === "dark";
  const queryClient = useQueryClient();

  const validId = OBJECT_ID.test(id);
  const [draft, setDraft] = useState("");

  const postQuery = useQuery({
    queryKey: ["post", id],
    queryFn: ({ signal }) => getPost(id, signal),
    enabled: validId,
  });

  const commentsQuery = useQuery({
    queryKey: ["comments", id],
    queryFn: ({ signal }) => getComments(id, signal),
    enabled: postQuery.isSuccess,
  });

  const addComment = useMutation({
    mutationFn: (body: string) => createComment(id, body),
    onSuccess: (created) => {
      queryClient.setQueryData<ApiComment[]>(["comments", id], (old) => [
        ...(old ?? []),
        created,
      ]);
      setDraft("");
    },
  });

  const isFavorite = useFavoritesStore((state) => state.ids.includes(id));
  const toggleFavorite = useFavoritesStore((state) => state.toggle);

  const notFound =
    !validId ||
    (postQuery.error instanceof ApiError &&
      (postQuery.error.status === 404 || postQuery.error.status === 400));

  if (notFound) {
    return (
      <View className="flex-1 items-center justify-center gap-4 p-6">
        <Text className="text-xl font-bold text-black dark:text-white">
          Post not found
        </Text>
        <AppButton title="Go back" onPress={() => router.back()} />
      </View>
    );
  }

  if (postQuery.isPending) {
    return (
      <View className="flex-1 items-center justify-center">
        <ActivityIndicator size="large" />
      </View>
    );
  }

  if (postQuery.isError) {
    return (
      <View className="flex-1 items-center justify-center gap-4 p-6">
        <Text className="text-center text-red-500">
          {postQuery.error.message}
        </Text>
        <AppButton title="Try again" onPress={() => postQuery.refetch()} />
      </View>
    );
  }

  const post = postQuery.data;

  return (
    <ScrollView
      contentContainerClassName="gap-4 p-4"
      keyboardShouldPersistTaps="handled"
    >
      <Stack.Screen
        options={{
          title: post.author.name,
          headerRight: () => (
            <Pressable onPress={() => toggleFavorite(id)} hitSlop={8}>
              <Ionicons
                name={isFavorite ? "heart" : "heart-outline"}
                size={24}
                color={isFavorite ? "#ef4444" : isDark ? "#ffffff" : "#000000"}
              />
            </Pressable>
          ),
        }}
      />

      <View className="flex-row items-center gap-3">
        <Image
          source={{ uri: mediaUrl(post.author.avatarUrl) }}
          style={{ width: 48, height: 48, borderRadius: 24 }}
          contentFit="cover"
        />
        <View>
          <Text className="font-semibold text-black dark:text-white">
            {post.author.name}
          </Text>
          <Text className="text-xs text-gray-500 dark:text-gray-400">
            {new Date(post.createdAt).toLocaleString()}
            {post.place ? `  ·  ${post.place}` : ""}
          </Text>
        </View>
      </View>

      <Text className="text-2xl font-bold text-black dark:text-white">
        {post.title}
      </Text>
      <Text className="text-base text-black dark:text-white">{post.body}</Text>

      {post.imageUrl ? (
        <Image
          source={{ uri: mediaUrl(post.imageUrl) }}
          style={{ width: "100%", aspectRatio: 4 / 3, borderRadius: 12 }}
          contentFit="cover"
        />
      ) : null}

      <Text className="mt-4 text-xl font-bold text-black dark:text-white">
        Comments
      </Text>

      <View className="flex-row items-center gap-2">
        <TextInput
          className="flex-1 rounded-xl border border-gray-300 bg-white px-4 py-3 text-base text-black dark:border-neutral-700 dark:bg-neutral-900 dark:text-white"
          placeholder="Write a comment..."
          placeholderTextColor="#9ca3af"
          value={draft}
          onChangeText={setDraft}
          returnKeyType="send"
          onSubmitEditing={() => draft.trim() && addComment.mutate(draft.trim())}
        />
        <AppButton
          title={addComment.isPending ? "..." : "Send"}
          onPress={() => addComment.mutate(draft.trim())}
          disabled={!draft.trim() || addComment.isPending}
        />
      </View>
      {addComment.isError ? (
        <Text className="text-red-500">{addComment.error.message}</Text>
      ) : null}

      {commentsQuery.isPending ? (
        <ActivityIndicator />
      ) : commentsQuery.isError ? (
        <View className="items-start gap-2">
          <Text className="text-red-500">{commentsQuery.error.message}</Text>
          <AppButton
            title="Try again"
            variant="outline"
            onPress={() => commentsQuery.refetch()}
          />
        </View>
      ) : commentsQuery.data.length === 0 ? (
        <Text className="text-gray-500 dark:text-gray-400">
          No comments yet. Be the first.
        </Text>
      ) : (
        commentsQuery.data.map((comment) => (
          <View
            key={comment.id}
            className="gap-1 rounded-xl bg-white p-3 dark:bg-neutral-900"
          >
            <Text className="font-semibold text-black dark:text-white">
              {comment.author.name}
            </Text>
            <Text className="text-gray-600 dark:text-gray-300">
              {comment.body}
            </Text>
          </View>
        ))
      )}
    </ScrollView>
  );
}
```

**What changed**

- `id` is used as a string everywhere. `validId` checks it looks like an ObjectId before asking the server.
- The post shows the author, date, place and image. Comments show their author.
- **A comment box.** `useMutation` posts the comment. In `onSuccess` we **append** the server's returned comment to the cached list (`setQueryData`), so it appears immediately without refetching, and clear the draft.
- `notFound` treats both 404 and 400 as "not found", because a malformed id gets a 400 from the server's validation.

### 20.8 Search tab

**File:** `app/(tabs)/search.tsx` (replace the whole file)

```tsx
import { useState } from "react";
import {
  ActivityIndicator,
  FlatList,
  Text,
  TextInput,
  View,
} from "react-native";
import { useQuery } from "@tanstack/react-query";
import AppButton from "../../components/AppButton";
import PostRow from "../../components/PostRow";
import { getPosts } from "../../lib/postsApi";

export default function SearchScreen() {
  const [text, setText] = useState("");
  const [term, setTerm] = useState("");

  const query = useQuery({
    queryKey: ["posts", "search", term],
    queryFn: ({ signal }) => getPosts({ search: term, limit: 20 }, signal),
    enabled: term.length > 0,
  });

  function submit() {
    setTerm(text.trim());
  }

  return (
    <View className="flex-1">
      <View className="flex-row items-center gap-2 p-4">
        <TextInput
          className="flex-1 rounded-xl border border-gray-300 bg-white px-4 py-3 text-base text-black dark:border-neutral-700 dark:bg-neutral-900 dark:text-white"
          placeholder="Search posts..."
          placeholderTextColor="#9ca3af"
          value={text}
          onChangeText={setText}
          onSubmitEditing={submit}
          returnKeyType="search"
          autoCapitalize="none"
        />
        <AppButton title="Search" onPress={submit} disabled={!text.trim()} />
      </View>

      {term.length === 0 ? (
        <Text className="px-4 text-gray-500 dark:text-gray-400">
          Type something and press Search. Try "post 12".
        </Text>
      ) : query.isPending ? (
        <View className="items-center py-10">
          <ActivityIndicator size="large" />
        </View>
      ) : query.isError ? (
        <View className="items-center gap-3 p-6">
          <Text className="text-red-500">{query.error.message}</Text>
          <AppButton title="Try again" onPress={() => query.refetch()} />
        </View>
      ) : (
        <FlatList
          data={query.data.data}
          keyExtractor={(item) => item.id}
          renderItem={({ item }) => <PostRow post={item} />}
          ListEmptyComponent={
            <Text className="p-6 text-center text-gray-500 dark:text-gray-400">
              No posts match "{term}".
            </Text>
          }
        />
      )}
    </View>
  );
}
```

**Explanation**

- Two pieces of state: `text` (what's typed) and `term` (what was submitted). **The query depends on `term`, not `text`**, so it only runs when the user presses Search, not on every keystroke.
- `queryKey: ["posts", "search", term]`: each search term has its own cache entry. Repeating a search is instant.
- `enabled: term.length > 0` prevents a request on an empty search.
- We show only the first page (up to 20 results). Paging search results is a challenge.

### 20.9 New post with a real upload

**File:** `app/new-post.tsx` (replace the whole file)

```tsx
import { useState } from "react";
import { Pressable, ScrollView, Text, TextInput, View } from "react-native";
import { router } from "expo-router";
import { Image } from "expo-image";
import * as ImagePicker from "expo-image-picker";
import * as Location from "expo-location";
import { InfiniteData, useMutation, useQueryClient } from "@tanstack/react-query";
import AppButton from "../components/AppButton";
import { ensurePermission } from "../lib/permissions";
import { createPost, uploadImage } from "../lib/postsApi";
import { PostsPage } from "../lib/types";

type SubmitInput = {
  title: string;
  body: string;
  place?: string;
  photo?: { uri: string; mimeType?: string | null; fileName?: string | null };
};

export default function NewPost() {
  const queryClient = useQueryClient();
  const [title, setTitle] = useState("");
  const [body, setBody] = useState("");
  const [photo, setPhoto] = useState<SubmitInput["photo"] | null>(null);
  const [place, setPlace] = useState<string | null>(null);
  const [locating, setLocating] = useState(false);

  const mutation = useMutation({
    mutationFn: async ({ title, body, place, photo }: SubmitInput) => {
      const imageUrl = photo ? await uploadImage(photo) : undefined;
      return createPost({ title, body, place, imageUrl });
    },
    onSuccess: (created) => {
      queryClient.setQueryData<InfiniteData<PostsPage, string | null>>(
        ["posts"],
        (old) => {
          if (!old) return old;
          const [first, ...rest] = old.pages;
          return {
            ...old,
            pages: [{ ...first, data: [created, ...first.data] }, ...rest],
          };
        }
      );
      queryClient.setQueryData(["post", created.id], created);
      router.back();
    },
  });

  async function pickPhoto() {
    const result = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ["images"],
      allowsEditing: true,
      aspect: [4, 3],
      quality: 0.8,
    });
    if (!result.canceled) {
      const asset = result.assets[0];
      setPhoto({
        uri: asset.uri,
        mimeType: asset.mimeType,
        fileName: asset.fileName,
      });
    }
  }

  async function tagLocation() {
    setLocating(true);
    try {
      const current = await Location.getForegroundPermissionsAsync();
      const allowed = await ensurePermission(
        current,
        Location.requestForegroundPermissionsAsync,
        "Location"
      );
      if (!allowed) {
        return;
      }

      const position = await Location.getCurrentPositionAsync({
        accuracy: Location.Accuracy.Balanced,
      });
      const [address] = await Location.reverseGeocodeAsync(position.coords);
      const label = [address?.city, address?.country].filter(Boolean).join(", ");
      setPlace(label || "Unknown place");
    } catch {
      setPlace(null);
    } finally {
      setLocating(false);
    }
  }

  const canSubmit = title.trim().length > 0 && body.trim().length > 0;

  function submit() {
    mutation.mutate({
      title: title.trim(),
      body: body.trim(),
      place: place ?? undefined,
      photo: photo ?? undefined,
    });
  }

  return (
    <ScrollView
      contentContainerClassName="gap-4 p-4"
      keyboardShouldPersistTaps="handled"
    >
      <TextInput
        className="rounded-xl border border-gray-300 bg-white px-4 py-3 text-base text-black dark:border-neutral-700 dark:bg-neutral-900 dark:text-white"
        placeholder="Title"
        placeholderTextColor="#9ca3af"
        value={title}
        onChangeText={setTitle}
        returnKeyType="next"
      />
      <TextInput
        className="min-h-32 rounded-xl border border-gray-300 bg-white px-4 py-3 text-base text-black dark:border-neutral-700 dark:bg-neutral-900 dark:text-white"
        placeholder="Write something..."
        placeholderTextColor="#9ca3af"
        value={body}
        onChangeText={setBody}
        multiline
        textAlignVertical="top"
      />

      {photo ? (
        <View>
          <Image
            source={{ uri: photo.uri }}
            style={{ width: "100%", aspectRatio: 4 / 3, borderRadius: 12 }}
            contentFit="cover"
          />
          <Pressable
            onPress={() => setPhoto(null)}
            className="absolute right-2 top-2 rounded-full bg-black/60 px-3 py-1"
          >
            <Text className="text-white">Remove</Text>
          </Pressable>
        </View>
      ) : null}

      <View className="flex-row gap-3">
        <View className="flex-1">
          <AppButton
            title={photo ? "Change photo" : "Add photo"}
            variant="outline"
            onPress={pickPhoto}
          />
        </View>
        <View className="flex-1">
          <AppButton
            title={locating ? "Locating..." : place ? place : "Add location"}
            variant="outline"
            onPress={tagLocation}
            disabled={locating}
          />
        </View>
      </View>

      {mutation.isError ? (
        <Text className="text-red-500">{mutation.error.message}</Text>
      ) : null}

      <View className="flex-row gap-3">
        <View className="flex-1">
          <AppButton
            title="Cancel"
            variant="outline"
            onPress={() => router.back()}
            disabled={mutation.isPending}
          />
        </View>
        <View className="flex-1">
          <AppButton
            title={mutation.isPending ? "Posting..." : "Post"}
            onPress={submit}
            disabled={!canSubmit || mutation.isPending}
          />
        </View>
      </View>
    </ScrollView>
  );
}
```

**What changed**

- The mutation function is now **two steps**: if there's a photo, `await uploadImage(photo)` first and use the returned `url`, then `createPost`. If the upload fails, the whole mutation fails, and the user sees the error with their draft still on screen.
- The cache update matches the **new page shape**: pages are `{ data, nextCursor, hasMore }` objects, so we prepend the new post to `first.data`.
- The photo and place are now **really saved** with the post.
- `asset.mimeType` and `asset.fileName` come from the image picker result and are passed along so the server sees the right type.

---

## 21. Test script

1. **Seed fresh data:** `npm run seed` on the server. Start the server and the app (with `--clear`).
2. **Home:** posts with author avatars and names, comment counts. Scroll through all 50: the end message appears. Pull to refresh.
3. **Pagination stability:** open the server in two places. While the app shows page 1, create a post with `curl`. Scroll to load page 2: **no duplicates** (cursor pagination at work). Pull to refresh to see the new post.
4. **Detail:** open a post. Author, date, comments. **Write a comment.** It appears at the bottom at once. Go back: the comment count in the list still says 3 (we didn't update it; **challenge 4** fixes it). Pull to refresh: the count says 4, because the server's counter really changed.
5. **Search:** search "post 12". Results appear. Search "zzzz": "No posts match".
6. **Create with a photo:** Profile → New post → add a photo and a location → Post. It appears at the top **with the image**. Open it: the image and place show.
7. **Look in `server/uploads/`:** your file, with a random UUID name.
8. **Persistence:** stop and restart the server. Everything is still there. Compare with Module 7.
9. **Errors:** upload a very large image, or stop the server and try to post. Check the error messages.
10. **Open Compass or Atlas:** find your new post. See `author` as an id and `imageUrl` as a path.

---

## 22. Challenges

1. **Text index search:** add `postSchema.index({ title: "text", body: "text" })` and switch the search to `{ $text: { $search: term } }`. Compare with the regex version using `.explain()`.
2. **Delete the image file:** when a post with an `imageUrl` is deleted, also delete the file from `uploads/` (`fs.promises.unlink`).
3. **Lean queries:** write a read-only list using `.lean()` and compare the output. What's missing (`id`?). How would you add it?
4. **Keep counts fresh:** in the app, after adding a comment, update `commentsCount` in the cached post and in the cached list.
5. **Transaction:** wrap "create comment + increment counter" in a Mongoose transaction (`session.withTransaction`). It needs Atlas or a replica set.
6. **Aggregation:** write an endpoint `GET /api/stats` that uses `Post.aggregate([...])` with `$group` to count posts per author, joined with the users' names using `$lookup`.
7. **Magic bytes:** install `file-type` and check the **real** content of each upload instead of trusting the MIME type the client claimed.
8. **Resize:** install `sharp` and make the server create a 1080-pixel-wide version of every upload.
9. **TTL index:** add an index with `expireAfterSeconds` to auto-delete something (like old password reset tokens, in a later module).
10. **Cloud storage:** read about presigned uploads to S3, Cloudflare R2 or Cloudinary. Sketch how `POST /api/uploads` would change.
11. **Infinite scroll for search:** make the Search tab use `useInfiniteQuery` with the same cursor.
12. **Soft delete:** add a `deletedAt` field instead of removing posts, and filter it out of every query. What are the trade-offs?

---

## 23. Common errors

| Symptom | Cause and fix |
|---|---|
| `MongooseServerSelectionError` | Atlas: your IP isn't in Network Access (it changes when you switch Wi-Fi). Local: MongoDB isn't running (`brew services list`). |
| `bad auth : Authentication failed` | Wrong database user or password. Remember this is the *database user*, not your Atlas login. |
| Password with `@`, `/` or `:` fails | URL-encode special characters in the password, or choose a simpler one. |
| Data lands in a database called `test` | No database name in the connection string (`.../miniSocial?...`). |
| `E11000 duplicate key error` | A unique index conflict. For example the same email twice. We map it to 409. |
| `CastError: Cast to ObjectId failed` | An invalid id reached Mongoose. Validate ids with Zod first. |
| `populate` returns `null` or just an id | The `ref` name doesn't match a registered model, the referenced document was deleted, or you forgot to import that model somewhere. |
| `res.json` shows `{}` or a Promise | You forgot `await` on a service call. |
| `findByIdAndUpdate` returns the old document | Missing `{ new: true }`. |
| Update ignores your schema rules | Missing `{ runValidators: true }`. |
| `LIMIT_UNEXPECTED_FILE` | The file field name isn't `image`. |
| 415 on upload | The image type isn't JPEG, PNG, WebP or HEIC, or the app sent the wrong MIME type. |
| Upload from the app fails with "Network Error" | Check the server log. If nothing arrives, it's a connectivity or header issue. Tell me and I'll give you the `fetch` fallback. |
| Images don't show in the app | `mediaUrl` isn't applied, `EXPO_PUBLIC_API_URL` is wrong, or the server's address isn't reachable from the phone. |
| App shows old data or crashes after the update | Old cached data. Fully close and reopen Expo Go, and run `npx expo start --clear`. |
| Favorites vanished | Expected: the key changed to `favorites-v2`. |
| `npm run seed` says "Refusing to seed" | `NODE_ENV=production` in `.env`. The guard is working. |
| `uploads` appears in `git status` | `.gitignore` is missing the `uploads` line. |

---

## 24. Self-check questions and answers

**Questions**

1. What is a document, and how does a collection differ from a SQL table?
2. What is an ObjectId, and why can we use it as a pagination cursor?
3. Why does `findByIdAndUpdate` need `{ new: true }` and `{ runValidators: true }`?
4. Is `unique: true` a validator? What actually happens?
5. When do you embed a document and when do you reference?
6. What does `populate` do, and why select specific fields?
7. What is an index, and what is the cost of adding one?
8. What are the two problems with offset pagination, and how does a cursor fix them?
9. What is the "limit + 1" trick?
10. Why don't we let the client choose `author`?
11. Why generate our own filename for uploads?
12. Why isn't disk storage enough for production uploads?

**Answers**

1. A document is a JSON-like object with fields. A collection holds many documents, but unlike a table's rows, they aren't forced to share the same columns.
2. A 12-byte unique id (24 hex characters) that begins with a timestamp, so later ids are larger. That makes `_id` ordering match creation order, so "older than this id" works as a cursor.
3. By default it returns the document as it was **before** the update, and skips schema validation on update. `new: true` returns the updated document, and `runValidators: true` applies the schema rules.
4. No. It creates a unique index. Duplicates are rejected by the database with error code 11000, and only once the index exists.
5. Embed small data that belongs to the parent and is always read with it. Reference data that is large, grows without limit, or is used on its own.
6. It replaces a stored id with the referenced document by running another query. Selecting fields avoids exposing private data like emails or password hashes and keeps responses small.
7. A sorted structure that lets the database find documents without scanning the collection. It uses memory and makes writes slower, so index only what you filter and sort by.
8. Items shift when data changes between requests (duplicates or skips), and deep `skip` values get slow. A cursor asks for items older than a specific one, so new items don't move older pages, and the query uses the `_id` index.
9. Fetch one more item than the page size. If you get the extra one, there is another page. Then drop the extra before returning.
10. A client could claim to be anyone. The server must decide identity (the signed-in user), never the request body.
11. The client's name might collide with another file or contain path tricks. A random name plus an extension from the checked MIME type is safe.
12. Many hosts wipe the disk on restart or deploy, and several servers can't share one disk. Object storage like S3 is durable and shared.

---

## 25. Checklist and Git

- [ ] Module 7 committed before starting
- [ ] MongoDB runs (Atlas or local) and the server connects
- [ ] `.env` is not in `git status`, and my connection string is not in any committed file
- [ ] `npm run seed` creates users, posts and comments, and I looked at them in Compass or Atlas
- [ ] All curl tests give the right data, and all failure tests give the right error and status
- [ ] I checked an index with `explain()` and saw `IXSCAN`
- [ ] Cursor pagination works, with no duplicates
- [ ] Image upload works and the file appears in `uploads/`
- [ ] The app shows authors, images, places and comments
- [ ] Adding a comment and creating a post with a photo work from the app
- [ ] Data survives a server restart
- [ ] I can explain embed vs reference, `populate`, indexes and cursor pagination
- [ ] Committed and pushed to GitHub

### Git

From the repo root:

```bash
git status
```

Make sure `.env`, `node_modules` and `uploads` are **not** listed. Then:

```bash
git add .
git commit -m "module-08: mongodb, mongoose, cursor pagination, comments, image uploads"
git tag module-08-complete
git push
git push --tags
```

**Next:** Module 9 (`module-09.md`): authentication and the full-stack connection: password hashing, JWT, refresh tokens, protected API routes, and real sign-up and login in the app.
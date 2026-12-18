# Module 10: Capstone Projects

**Save this file as:** `notes/module-10.md`
**Your projects go in:** `projects/` (this is what recruiters will look at)

Module 10 has **four capstones**. You build each one as a **brand-new project**, from an empty folder, reusing what you learned instead of editing your practice code.

| Capstone | What you build | New skills |
|---|---|---|
| **1. Shop** (this file) | product catalog, cart, checkout, orders | money handling, stock safety, optimistic updates, order state machine, offset pagination |
| 2. Chat (next file) | real-time messaging | WebSockets with Socket.IO, presence, unread counts |
| 3. Social app (after that) | profiles, follows, feed, likes | many-to-many relations, aggregation, feed design |
| 4. Your own idea | anything | planning from a blank page |

**This file contains:** how to plan a full-stack project (Parts 1–3), then **Capstone 1 in full** (Parts 4 to the end).

**Before you start:** finish Module 9, with all the checklists done and everything committed.

## Contents

1. How to plan a project
2. Professional Git habits
3. Your project README
4. Capstone 1: the Shop. What we build
5. The new ideas in this capstone
6. Server setup: start from your practice code
7. Server build 1: models
8. Server build 2: helpers and schemas
9. Server build 3: services
10. Server build 4: controllers and routes
11. Server build 5: app wiring and seed
12. Server build 6: test the API
13. App setup: start from your practice code
14. App build 1: types, money and API functions
15. App build 2: the cart hook
16. App build 3: root layout and tabs
17. App build 4: catalog
18. App build 5: product detail
19. App build 6: cart screen
20. App build 7: checkout
21. App build 8: orders
22. App build 9: profile
23. Test script
24. Challenges
25. Common errors
26. Self-check questions and answers
27. Checklist and Git

---

## 1. How to plan a project

Beginners open the editor and start coding screens. Professionals spend the first hour on paper. The plan below is short, and it prevents most of the pain.

### 1.1 The seven planning steps

1. **One-sentence pitch.** "A shopping app where people browse products, fill a cart and place orders." If you can't say it in one sentence, it's too big.
2. **User stories.** "As a shopper, I can ..." Each story becomes work you can finish and test.
3. **Scope: must, should, could.** Decide what's **must have** for a working version (v1), what you'd **like** next, and what is **later**. Cut hard. A finished small app beats an unfinished big one.
4. **Screens and navigation.** Draw boxes on paper: each screen, what's on it, and how you move between them.
5. **Data model.** List the **things** (users, products, orders) and their fields, and how they relate (an order *has many* items; an order *belongs to* a user).
6. **API list.** For each screen action, which request does it make? Method, URL, who may call it, success and error responses.
7. **Milestones.** Break the work into **vertical slices**.

### 1.2 Vertical slices

Don't build "all the models, then all the routes, then all the screens". Build **one feature end to end** and make it work before the next:

```
Slice 1: sign in            (server auth + sign-in screen)
Slice 2: browse products    (Product model + API + catalog screen)
Slice 3: product detail
Slice 4: cart               (cart model + API + cart screen)
Slice 5: checkout and orders
Slice 6: polish
```

After each slice the app **runs and does something real**. You see progress, you find integration bugs early, and you can stop at any point with something to show.

### 1.3 Definition of done

A feature is done only when:

- [ ] it works on a real phone
- [ ] loading, empty and error states exist
- [ ] it looks right in dark mode
- [ ] inputs are validated **on the server** (and nicely in the app)
- [ ] the keyboard doesn't hide anything
- [ ] there are no secrets in the code
- [ ] it's committed with a clear message

---

## 2. Professional Git habits

For each project, work like a team, even alone.

- **One repo for the whole learning journey** (what you have), with each project in its own folder, **or** a separate repo per capstone. Separate repos are easier for recruiters to open. Both are fine. If you split, create an empty GitHub repo for the project and copy its folder in.
- **Branches:** do each slice on its own branch (`feature/cart`), then merge to `main`.
- **Small commits** with clear messages in the same style: `feat(cart): optimistic quantity updates`, `fix(orders): restore stock on cancel`.
- **Pull requests** even for yourself: open a PR on GitHub, read your own diff, then merge. You'll catch mistakes and build the habit.
- **Tags** for releases: `v0.1.0`.

Basic branch flow:

```bash
git switch -c feature/cart
# work, commit, commit
git push -u origin feature/cart
# open a pull request on GitHub, review, merge
git switch main
git pull
```

---

## 3. Your project README

A recruiter spends 30 seconds on your README. Make it count. Template:

```markdown
# Shop

One-sentence pitch.

![screenshots](./docs/screens.png)

## Features
- Browse, search, filter and sort products
- Server-side cart that syncs across devices
- Checkout with stock checks and a payment step
- Order history with cancel and pay-now

## Tech stack
Expo (React Native) · TypeScript · NativeWind · TanStack Query · Zustand
Node.js · Express 5 · MongoDB (Mongoose) · JWT auth with refresh rotation

## Architecture
(short diagram or paragraph)

## Run it locally
1. Server: `cd server && cp .env.example .env && npm install && npm run seed && npm run dev`
2. App: `cd mobile && cp .env.example .env.local && npm install && npx expo start`

## What I learned / design decisions
- Money stored as integer cents
- Atomic stock updates instead of read-then-write
- Optimistic cart updates with rollback

## Future work
- Real payments, push notifications, product reviews
```

Add **screenshots or a short screen recording**. Seeing the app is worth more than any description.

---

## 4. Capstone 1: the Shop. What we build

**Pitch:** *A mobile shop where signed-in users browse products, manage a cart, check out, and track their orders.*

### 4.1 Features (v1 scope)

**Must:**
- Sign up, sign in, sign out (from Module 9)
- Catalog: grid, search by name, filter by category, sort (newest, price low to high, price high to low), pull to refresh, load more
- Product detail with quantity and "Add to cart"
- Cart: change quantity, remove, totals, free-shipping hint
- Checkout with a shipping address
- Orders: list, detail, pay now, cancel

**Admin (through API files, no admin screens):** create, edit and delete products.

**Not in v1:** real payments, reviews, wishlists, coupons, images upload.

### 4.2 Screens

```
(tabs)
├── Shop        catalog grid + search + chips
├── Cart        lines, steppers, totals, Checkout button      (badge shows item count)
├── Orders      list of my orders
└── Profile     me, sign out

product/[id]    detail + Add to cart
checkout        address form + Place order
order/[id]      detail, status, Pay now / Cancel
sign-in, sign-up
```

### 4.3 Data model

```
User ──< Order >── items (snapshots of products)
User ── Cart ──< items >── Product
Product
```

| Collection | Fields |
|---|---|
| **products** | name, description, `priceCents`, imageUrl, category, `stock` |
| **carts** | user (unique), items: `[{ product, quantity }]` |
| **orders** | user, items: `[{ product, name, imageUrl, unitPriceCents, quantity }]`, subtotalCents, shippingCents, totalCents, status, shippingAddress, paidAt |
| **users**, **refreshtokens** | from Module 9 |

### 4.4 API

| Method | URL | Who | What |
|---|---|---|---|
| `GET` | `/api/products?page&limit&q&category&sort` | signed in | list (offset pagination) |
| `GET` | `/api/products/categories` | signed in | category names |
| `GET` | `/api/products/:id` | signed in | one product |
| `POST` `PATCH` `DELETE` | `/api/products[/:id]` | **admin** | manage products |
| `GET` | `/api/cart` | signed in | my cart |
| `PUT` | `/api/cart/items/:productId` | signed in | set a quantity (0 removes) |
| `DELETE` | `/api/cart` | signed in | empty my cart |
| `POST` | `/api/orders` | signed in | checkout |
| `GET` | `/api/orders` | signed in | my orders |
| `GET` | `/api/orders/:id` | owner or admin | one order |
| `POST` | `/api/orders/:id/pay` | owner | pay (simulated) |
| `POST` | `/api/orders/:id/cancel` | owner | cancel a pending order |

---

## 5. The new ideas in this capstone

### 5.1 Money is stored as integer cents

**Never store money as a floating-point number.** `0.1 + 0.2` is `0.30000000000000004`. Store **cents as integers** (`1999` for $19.99) and format only when showing. Validate that prices are integers.

### 5.2 The server calculates prices, not the app

The cart request carries only a product id and a quantity. The server looks up the price. **A client that sends its own price can cheat.** The same rule applies to totals and shipping.

### 5.3 Snapshots

When an order is placed, we **copy** each product's name, image and price into the order. If the product later changes price or is deleted, **old orders must still show what the customer actually bought and paid**. Orders store snapshots, not references alone.

### 5.4 Atomic stock updates

The naive way to reserve stock:

```js
const product = await Product.findById(id);
if (product.stock >= qty) { product.stock -= qty; await product.save(); }   // WRONG
```

If two customers buy the last item at the same moment, both can pass the `if` before either saves, and you oversell. The safe way is **one atomic database operation** that checks and changes together:

```js
const result = await Product.updateOne(
  { _id: id, stock: { $gte: qty } },   // only match if enough stock
  { $inc: { stock: -qty } }            // and subtract in the same step
);
if (result.modifiedCount !== 1) { /* not enough stock */ }
```

The database applies one of these at a time, so only one buyer wins the last unit. This is a core real-world skill.

If reserving stock for item 2 fails after item 1 succeeded, we **put item 1 back** (a compensating action). On Atlas or any replica set you can use a **transaction** instead (a challenge).

### 5.5 An order is a small state machine

```
pending ──pay──▶ paid ──(shipping, later)──▶ shipped
   │
   └──cancel──▶ cancelled        (stock is restored)
```

Only certain moves are allowed. Each move is a **conditional atomic update** (`status: "pending"` in the filter), so double-taps and race conditions can't push an order into a wrong state.

### 5.6 Payments, honestly

Our "payment" is **simulated**. Real card payments use a provider such as Stripe. The usual flow:

1. Your server creates a **payment intent** with the amount, and sends the app a client secret.
2. The app shows the provider's secure card form and confirms the payment. **Card numbers never touch your server.**
3. The provider tells your server the result through a **webhook**, and **only then** does your server mark the order paid.

You never trust the app saying "I paid". Check the provider's current React Native and Expo documentation before building this, because it needs a development build. We simulate the result so you can practice the order states.

### 5.7 Offset pagination (and why it's right here)

In Module 8 we used cursors for a feed ordered by time. A catalog **sorted by price** with page numbers is a case where **offset pagination** is fine: the data changes slowly, and users sort by different fields. We return `total` and `hasMore` with `page` and `limit`.

### 5.8 Optimistic updates

When you tap "+" in the cart, waiting for the server makes the UI feel slow. **Optimistic update:** change the screen immediately, send the request, and if it fails, **roll back**. In TanStack Query it takes `onMutate` (change the cache and save the old value), `onError` (restore it) and `onSettled` (refetch the truth).

---

## 6. Server setup: start from your practice code

Don't retype your auth. **Copy it**, as professionals do with their own templates.

From the repo root:

```bash
mkdir -p projects/shop/server
cd projects/shop/server
P=../../../practice/server

cp $P/package.json $P/.gitignore $P/.env.example .

mkdir -p src/config src/utils src/middleware src/models src/schemas src/services src/controllers src/routes src/scripts

cp $P/src/config/env.js $P/src/config/db.js src/config/
cp $P/src/utils/HttpError.js $P/src/utils/password.js $P/src/utils/tokens.js src/utils/
cp $P/src/middleware/validate.js $P/src/middleware/notFound.js $P/src/middleware/errorHandler.js $P/src/middleware/auth.js src/middleware/
cp $P/src/models/jsonOptions.js $P/src/models/User.js $P/src/models/RefreshToken.js src/models/
cp $P/src/schemas/auth.schemas.js src/schemas/
cp $P/src/services/auth.service.js src/services/
cp $P/src/controllers/auth.controller.js src/controllers/
cp $P/src/routes/auth.routes.js src/routes/
cp $P/src/server.js $P/src/app.js src/
```

Then:

1. **`package.json`:** change `"name"` to `"shop-server"`. Run `npm install`.
2. **Create `.env`** (this project's own settings. **Use a new JWT secret**, never reuse another project's):

```
NODE_ENV=development
PORT=3001
HOST=0.0.0.0
MONGODB_URI=mongodb://127.0.0.1:27017/shopApp
JWT_ACCESS_SECRET=GENERATE_A_NEW_ONE
ACCESS_TOKEN_TTL=15m
REFRESH_TOKEN_DAYS=30
```

   (Atlas users: same cluster, a **different database name**, `.../shopApp?...`.) Generate a secret with `node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"`. We use **port 3001** so this server can run next to your practice server.
3. **`src/middleware/errorHandler.js`:** this project has no uploads. Delete the line `import multer from "multer";` and the whole `if (err instanceof multer.MulterError) { ... }` block.
4. **`src/app.js`** (replace the whole file, removing the uploads parts):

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

5. **`src/models/User.js`:** no change. The leftover `UPLOAD_DIR` and `MAX_UPLOAD_MB` variables in `env.js` are harmless defaults.

Add one helper file used by search:

**File:** `src/utils/regex.js`

```js
export function escapeRegex(text) {
  return text.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
}
```

---

## 7. Server build 1: models

**File:** `src/models/Product.js`

```js
import mongoose from "mongoose";
import { jsonOptions } from "./jsonOptions.js";

const { Schema, model } = mongoose;

const wholeNumber = {
  validator: Number.isInteger,
  message: "{PATH} must be a whole number",
};

const productSchema = new Schema(
  {
    name: { type: String, required: true, trim: true, maxlength: 120 },
    description: { type: String, default: "", trim: true, maxlength: 2000 },
    priceCents: { type: Number, required: true, min: 0, validate: wholeNumber },
    imageUrl: { type: String, default: "" },
    category: {
      type: String,
      required: true,
      trim: true,
      lowercase: true,
      maxlength: 40,
    },
    stock: { type: Number, required: true, min: 0, default: 0, validate: wholeNumber },
  },
  { timestamps: true, toJSON: jsonOptions }
);

productSchema.index({ category: 1, priceCents: 1 });
productSchema.index({ priceCents: 1, _id: 1 });

export const Product = model("Product", productSchema);
```

**Explanation**

- `priceCents` and `stock` must be **whole numbers** (the `wholeNumber` validator). A price of `19.99` is rejected, on purpose.
- `{PATH}` in the message becomes the field name.
- Two indexes support the queries we run: filter by category and sort by price, and sort by price alone.

**File:** `src/models/Cart.js`

```js
import mongoose from "mongoose";

const { Schema, model } = mongoose;

const cartItemSchema = new Schema(
  {
    product: { type: Schema.Types.ObjectId, ref: "Product", required: true },
    quantity: { type: Number, required: true, min: 1, max: 20 },
  },
  { _id: false }
);

const cartSchema = new Schema(
  {
    user: {
      type: Schema.Types.ObjectId,
      ref: "User",
      required: true,
      unique: true,
    },
    items: { type: [cartItemSchema], default: [] },
  },
  { timestamps: true }
);

export const Cart = model("Cart", cartSchema);
```

**Explanation**

- **One cart per user:** `user` has a `unique` index.
- Items are **embedded** (they belong to the cart and are always read with it, the "embed" case from Module 8) and only hold a **reference** and a quantity. The price always comes from the product, never from the cart.
- `_id: false` stops Mongoose from giving each little item its own id.
- `max: 20` caps a line's quantity.

**File:** `src/models/Order.js`

```js
import mongoose from "mongoose";
import { jsonOptions } from "./jsonOptions.js";

const { Schema, model } = mongoose;

export const ORDER_STATUSES = ["pending", "paid", "shipped", "cancelled"];

const orderItemSchema = new Schema(
  {
    product: { type: Schema.Types.ObjectId, ref: "Product", required: true },
    name: { type: String, required: true },
    imageUrl: { type: String, default: "" },
    unitPriceCents: { type: Number, required: true, min: 0 },
    quantity: { type: Number, required: true, min: 1 },
  },
  { _id: false }
);

const addressSchema = new Schema(
  {
    fullName: { type: String, required: true, trim: true, maxlength: 80 },
    line1: { type: String, required: true, trim: true, maxlength: 120 },
    city: { type: String, required: true, trim: true, maxlength: 60 },
    postalCode: { type: String, required: true, trim: true, maxlength: 20 },
    country: { type: String, required: true, trim: true, maxlength: 60 },
  },
  { _id: false }
);

const orderSchema = new Schema(
  {
    user: { type: Schema.Types.ObjectId, ref: "User", required: true },
    items: { type: [orderItemSchema], required: true },
    subtotalCents: { type: Number, required: true, min: 0 },
    shippingCents: { type: Number, required: true, min: 0 },
    totalCents: { type: Number, required: true, min: 0 },
    status: { type: String, enum: ORDER_STATUSES, default: "pending" },
    shippingAddress: { type: addressSchema, required: true },
    paidAt: { type: Date, default: null },
  },
  { timestamps: true, toJSON: jsonOptions }
);

orderSchema.index({ user: 1, _id: -1 });

export const Order = model("Order", orderSchema);
```

**Explanation**

- **Order items are snapshots**: `name`, `imageUrl` and `unitPriceCents` are copied from the product at purchase time (Part 5.3). `product` stays as a reference for convenience.
- The address is an embedded sub-document.
- `status` is limited to the four allowed values.
- The index `{ user, _id: -1 }` serves "my orders, newest first".

---

## 8. Server build 2: helpers and schemas

**File:** `src/utils/money.js`

```js
export const FREE_SHIPPING_THRESHOLD_CENTS = 5000;
export const FLAT_SHIPPING_CENTS = 500;

export function calcShipping(subtotalCents) {
  if (subtotalCents === 0) return 0;
  return subtotalCents >= FREE_SHIPPING_THRESHOLD_CENTS ? 0 : FLAT_SHIPPING_CENTS;
}
```

**Explanation:** the shipping rule in **one place**: free at $50 or more, otherwise $5, nothing for an empty cart. Cart and order code both call it, so they can never disagree.

**File:** `src/schemas/shop.schemas.js`

```js
import { z } from "zod";

const objectId = z.string().regex(/^[0-9a-fA-F]{24}$/, "Invalid id");

export const idParams = z.object({ id: objectId });
export const productIdParams = z.object({ productId: objectId });

export const listProductsQuery = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(50).default(12),
  q: z.string().trim().min(1).max(60).optional(),
  category: z.string().trim().toLowerCase().min(1).max(40).optional(),
  sort: z.enum(["newest", "price_asc", "price_desc"]).default("newest"),
});

export const createProductBody = z.object({
  name: z.string().trim().min(1).max(120),
  description: z.string().trim().max(2000).default(""),
  priceCents: z.number().int().min(0).max(10_000_000),
  imageUrl: z.string().trim().url().max(500).or(z.literal("")).default(""),
  category: z.string().trim().toLowerCase().min(1).max(40),
  stock: z.number().int().min(0).max(100_000).default(0),
});

export const updateProductBody = createProductBody
  .partial()
  .refine((value) => Object.keys(value).length > 0, {
    message: "Provide at least one field to update",
  });

export const cartItemBody = z.object({
  quantity: z.number().int().min(0).max(20),
});

export const checkoutBody = z.object({
  shippingAddress: z.object({
    fullName: z.string().trim().min(1).max(80),
    line1: z.string().trim().min(1).max(120),
    city: z.string().trim().min(1).max(60),
    postalCode: z.string().trim().min(1).max(20),
    country: z.string().trim().min(1).max(60),
  }),
});

export const payBody = z.object({
  simulateDecline: z.boolean().default(false),
});
```

**Explanation**

- Product writes use `z.number().int()` (not `coerce`): JSON bodies already carry real numbers, and `int()` rejects `19.99` for `priceCents`.
- `payBody.simulateDecline` lets the app test a **declined card** path without a real provider.
- Body schemas with `default` fill missing values, so `payBody` accepts `{}` as long as a JSON body is sent. (The app sends `{ simulateDecline: false }`.)

---

## 9. Server build 3: services

**File:** `src/services/products.service.js`

```js
import { Product } from "../models/Product.js";
import { HttpError } from "../utils/HttpError.js";
import { escapeRegex } from "../utils/regex.js";

const SORTS = {
  newest: { _id: -1 },
  price_asc: { priceCents: 1, _id: 1 },
  price_desc: { priceCents: -1, _id: -1 },
};

export async function listProducts({ page, limit, q, category, sort }) {
  const filter = {};
  if (category) filter.category = category;
  if (q) filter.name = new RegExp(escapeRegex(q), "i");

  const [data, total] = await Promise.all([
    Product.find(filter)
      .sort(SORTS[sort])
      .skip((page - 1) * limit)
      .limit(limit),
    Product.countDocuments(filter),
  ]);

  return { data, page, limit, total, hasMore: page * limit < total };
}

export async function listCategories() {
  const categories = await Product.distinct("category");
  return categories.sort();
}

export async function getProduct(id) {
  const product = await Product.findById(id);
  if (!product) {
    throw new HttpError(404, "Product not found");
  }
  return product;
}

export function createProduct(data) {
  return Product.create(data);
}

export async function updateProduct(id, changes) {
  const product = await Product.findByIdAndUpdate(
    id,
    { $set: changes },
    { new: true, runValidators: true }
  );
  if (!product) {
    throw new HttpError(404, "Product not found");
  }
  return product;
}

export async function deleteProduct(id) {
  const product = await Product.findByIdAndDelete(id);
  if (!product) {
    throw new HttpError(404, "Product not found");
  }
}
```

**Explanation**

- `SORTS` maps a sort name to a MongoDB sort. **Every sort ends with `_id`** as a tie-breaker. Without a unique last key, two products with the same price could swap places between pages, causing duplicates or gaps. This matters for offset pagination too.
- `listProducts` runs the page query and the count **at the same time** with `Promise.all`.
- `skip((page-1)*limit).limit(limit)` is offset pagination. `hasMore` is true when more items exist after this page.
- `Product.distinct("category")` returns the unique category names for the chips.
- Deleting a product doesn't touch carts or orders. Carts will skip missing products, and orders have snapshots.

**File:** `src/services/cart.service.js`

```js
import { Cart } from "../models/Cart.js";
import { Product } from "../models/Product.js";
import { HttpError } from "../utils/HttpError.js";
import { calcShipping } from "../utils/money.js";

async function ensureCart(userId) {
  return Cart.findOneAndUpdate(
    { user: userId },
    { $setOnInsert: { items: [] } },
    { upsert: true, new: true }
  );
}

async function viewOf(cart) {
  await cart.populate("items.product");

  const items = cart.items
    .filter((item) => item.product)
    .map((item) => ({
      productId: item.product.id,
      name: item.product.name,
      imageUrl: item.product.imageUrl,
      unitPriceCents: item.product.priceCents,
      quantity: item.quantity,
      lineTotalCents: item.product.priceCents * item.quantity,
      stock: item.product.stock,
    }));

  const subtotalCents = items.reduce((sum, line) => sum + line.lineTotalCents, 0);
  const shippingCents = calcShipping(subtotalCents);

  return {
    items,
    itemCount: items.reduce((sum, line) => sum + line.quantity, 0),
    subtotalCents,
    shippingCents,
    totalCents: subtotalCents + shippingCents,
  };
}

export async function getCart(userId) {
  return viewOf(await ensureCart(userId));
}

export async function setItem(userId, productId, quantity) {
  const product = await Product.findById(productId);
  if (!product) {
    throw new HttpError(404, "Product not found");
  }

  if (quantity > product.stock) {
    throw new HttpError(
      409,
      product.stock === 0 ? "Out of stock" : `Only ${product.stock} left in stock`
    );
  }

  const cart = await ensureCart(userId);
  const index = cart.items.findIndex((item) => item.product.toString() === productId);

  if (quantity === 0) {
    if (index !== -1) cart.items.splice(index, 1);
  } else if (index === -1) {
    cart.items.push({ product: product._id, quantity });
  } else {
    cart.items[index].quantity = quantity;
  }

  await cart.save();
  return viewOf(cart);
}

export async function clearCart(userId) {
  await Cart.updateOne({ user: userId }, { $set: { items: [] } });
  return getCart(userId);
}
```

**Explanation**

- `ensureCart`: find the user's cart, or **create** it (`upsert: true`). `$setOnInsert` sets `items: []` only when inserting. The `user` field comes from the filter itself. `new: true` returns the cart after the operation.
- **`viewOf(cart)` is the cart the app sees.** It populates the products and **builds each line from the current product data**: name, image, **current price**, stock. Lines whose product was deleted (`item.product` is `null`) are skipped. It then computes subtotal, shipping and total **on the server**.
- `setItem` sets a **quantity** (not "add one"), which makes the operation **idempotent**: sending it twice gives the same result. That's safer on flaky networks.
  - It rejects a quantity above stock with **409 Conflict**, with a useful message.
  - `quantity === 0` removes the line.
  - `item.product.toString()` compares the ObjectId to the string id from the URL.
- Two requests changing the **same cart** at the exact same time could conflict. For a single user's cart that's rare, and Mongoose would report a version error. Mention in challenges.

**File:** `src/services/orders.service.js`

```js
import { Cart } from "../models/Cart.js";
import { Order } from "../models/Order.js";
import { Product } from "../models/Product.js";
import { HttpError } from "../utils/HttpError.js";
import { calcShipping } from "../utils/money.js";

const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

function assertAccess(order, user) {
  const isOwner = order.user.toString() === user.id;
  if (!isOwner && user.role !== "admin") {
    throw new HttpError(404, "Order not found");
  }
}

async function loadOrder(id, user) {
  const order = await Order.findById(id);
  if (!order) {
    throw new HttpError(404, "Order not found");
  }
  assertAccess(order, user);
  return order;
}

async function releaseStock(items) {
  await Promise.all(
    items.map((item) =>
      Product.updateOne({ _id: item.product }, { $inc: { stock: item.quantity } })
    )
  );
}

export async function createOrder(userId, { shippingAddress }) {
  const cart = await Cart.findOne({ user: userId }).populate("items.product");
  const lines = (cart?.items ?? []).filter((item) => item.product);

  if (lines.length === 0) {
    throw new HttpError(400, "Your cart is empty");
  }

  const reserved = [];
  let order;

  try {
    for (const line of lines) {
      const result = await Product.updateOne(
        { _id: line.product._id, stock: { $gte: line.quantity } },
        { $inc: { stock: -line.quantity } }
      );

      if (result.modifiedCount !== 1) {
        throw new HttpError(409, `Not enough stock for "${line.product.name}"`);
      }
      reserved.push({ product: line.product._id, quantity: line.quantity });
    }

    const items = lines.map((line) => ({
      product: line.product._id,
      name: line.product.name,
      imageUrl: line.product.imageUrl,
      unitPriceCents: line.product.priceCents,
      quantity: line.quantity,
    }));

    const subtotalCents = items.reduce(
      (sum, item) => sum + item.unitPriceCents * item.quantity,
      0
    );
    const shippingCents = calcShipping(subtotalCents);

    order = await Order.create({
      user: userId,
      items,
      subtotalCents,
      shippingCents,
      totalCents: subtotalCents + shippingCents,
      shippingAddress,
    });
  } catch (error) {
    await releaseStock(reserved);
    throw error;
  }

  await Cart.updateOne({ user: userId }, { $set: { items: [] } });
  return order;
}

export function listOrders(userId) {
  return Order.find({ user: userId }).sort({ _id: -1 }).limit(50);
}

export function getOrder(id, user) {
  return loadOrder(id, user);
}

export async function payOrder(id, user, { simulateDecline }) {
  await loadOrder(id, user);

  await sleep(1000);

  if (simulateDecline) {
    throw new HttpError(402, "Your card was declined");
  }

  const order = await Order.findOneAndUpdate(
    { _id: id, status: "pending" },
    { $set: { status: "paid", paidAt: new Date() } },
    { new: true }
  );

  if (!order) {
    throw new HttpError(409, "This order can no longer be paid");
  }
  return order;
}

export async function cancelOrder(id, user) {
  await loadOrder(id, user);

  const order = await Order.findOneAndUpdate(
    { _id: id, status: "pending" },
    { $set: { status: "cancelled" } },
    { new: true }
  );

  if (!order) {
    throw new HttpError(409, "Only pending orders can be cancelled");
  }

  await releaseStock(order.items);
  return order;
}
```

**Explanation**

*Access.* `assertAccess` lets the **owner or an admin** see an order. Everyone else gets **404 (not 403)**, so the API doesn't even confirm that someone else's order id exists.

*`createOrder` (the most important function)*

1. Load the cart with products. An empty cart → 400.
2. **Reserve stock line by line** using the atomic conditional update from Part 5.4. `modifiedCount !== 1` means "not enough stock": throw a 409. Each success is pushed to `reserved`.
3. Build **snapshot items** from the **current** product data, and calculate the totals **on the server**.
4. Create the order. Its status defaults to `pending`.
5. **If anything fails in steps 2 to 4**, the `catch` calls `releaseStock(reserved)` to give back what was already reserved, then rethrows. That's the compensating action.
6. Only after the order exists do we **empty the cart**. If clearing the cart failed, the customer would just see leftover items, a mild problem. Failing the other way (empty cart but no order) would be much worse, which is why this step is last and outside the `try`.

*`payOrder`*

- Checks access, then `sleep(1000)` to **imitate a payment provider's delay**.
- `simulateDecline` throws **402 Payment Required**, like a declined card.
- The status change is `findOneAndUpdate` with `status: "pending"` **in the filter**. If the order isn't pending (already paid, or cancelled), nothing matches and we answer **409**. Double-tapping Pay can't pay twice. Real payment APIs use **idempotency keys** for the same reason.

*`cancelOrder`*

- Same pattern: only `pending` orders can be cancelled (a paid order would need a refund, which we don't build).
- After the status change, **stock is returned** with `releaseStock`.

---

## 10. Server build 4: controllers and routes

**File:** `src/controllers/products.controller.js`

```js
import * as productsService from "../services/products.service.js";

export async function list(req, res) {
  res.json(await productsService.listProducts(res.locals.validated.query));
}

export async function categories(req, res) {
  res.json(await productsService.listCategories());
}

export async function getOne(req, res) {
  res.json(await productsService.getProduct(res.locals.validated.params.id));
}

export async function create(req, res) {
  const product = await productsService.createProduct(res.locals.validated.body);
  res.status(201).json(product);
}

export async function update(req, res) {
  const { params, body } = res.locals.validated;
  res.json(await productsService.updateProduct(params.id, body));
}

export async function remove(req, res) {
  await productsService.deleteProduct(res.locals.validated.params.id);
  res.status(204).end();
}
```

**File:** `src/controllers/cart.controller.js`

```js
import * as cartService from "../services/cart.service.js";

export async function get(req, res) {
  res.json(await cartService.getCart(req.user.id));
}

export async function setItem(req, res) {
  const { params, body } = res.locals.validated;
  res.json(await cartService.setItem(req.user.id, params.productId, body.quantity));
}

export async function clear(req, res) {
  res.json(await cartService.clearCart(req.user.id));
}
```

**File:** `src/controllers/orders.controller.js`

```js
import * as ordersService from "../services/orders.service.js";

export async function create(req, res) {
  const { body } = res.locals.validated;
  const order = await ordersService.createOrder(req.user.id, body);
  res.status(201).location(`/api/orders/${order.id}`).json(order);
}

export async function list(req, res) {
  res.json(await ordersService.listOrders(req.user.id));
}

export async function getOne(req, res) {
  const { params } = res.locals.validated;
  res.json(await ordersService.getOrder(params.id, req.user));
}

export async function pay(req, res) {
  const { params, body } = res.locals.validated;
  res.json(await ordersService.payOrder(params.id, req.user, body));
}

export async function cancel(req, res) {
  const { params } = res.locals.validated;
  res.json(await ordersService.cancelOrder(params.id, req.user));
}
```

**File:** `src/routes/products.routes.js`

```js
import { Router } from "express";
import { requireRole } from "../middleware/auth.js";
import { validate } from "../middleware/validate.js";
import * as controller from "../controllers/products.controller.js";
import {
  createProductBody,
  idParams,
  listProductsQuery,
  updateProductBody,
} from "../schemas/shop.schemas.js";

const router = Router();

router.get("/", validate({ query: listProductsQuery }), controller.list);
router.get("/categories", controller.categories);
router.get("/:id", validate({ params: idParams }), controller.getOne);

router.post(
  "/",
  requireRole("admin"),
  validate({ body: createProductBody }),
  controller.create
);
router.patch(
  "/:id",
  requireRole("admin"),
  validate({ params: idParams, body: updateProductBody }),
  controller.update
);
router.delete(
  "/:id",
  requireRole("admin"),
  validate({ params: idParams }),
  controller.remove
);

export default router;
```

**Explanation:** `/categories` is registered **before** `/:id`. Express uses the first match, so otherwise `/categories` would be treated as a product id. `requireRole("admin")` (written in Module 9) finally gets used. The `requireAuth` guard is applied to the whole router in `routes/index.js`, so `requireRole` can rely on `req.user`.

**File:** `src/routes/cart.routes.js`

```js
import { Router } from "express";
import { validate } from "../middleware/validate.js";
import * as controller from "../controllers/cart.controller.js";
import { cartItemBody, productIdParams } from "../schemas/shop.schemas.js";

const router = Router();

router.get("/", controller.get);
router.put(
  "/items/:productId",
  validate({ params: productIdParams, body: cartItemBody }),
  controller.setItem
);
router.delete("/", controller.clear);

export default router;
```

**File:** `src/routes/orders.routes.js`

```js
import { Router } from "express";
import { validate } from "../middleware/validate.js";
import * as controller from "../controllers/orders.controller.js";
import { checkoutBody, idParams, payBody } from "../schemas/shop.schemas.js";

const router = Router();

router.get("/", controller.list);
router.post("/", validate({ body: checkoutBody }), controller.create);
router.get("/:id", validate({ params: idParams }), controller.getOne);
router.post(
  "/:id/pay",
  validate({ params: idParams, body: payBody }),
  controller.pay
);
router.post("/:id/cancel", validate({ params: idParams }), controller.cancel);

export default router;
```

---

## 11. Server build 5: app wiring and seed

**File:** `src/routes/index.js` (replace the whole file)

```js
import { Router } from "express";
import { requireAuth } from "../middleware/auth.js";
import authRoutes from "./auth.routes.js";
import cartRoutes from "./cart.routes.js";
import ordersRoutes from "./orders.routes.js";
import productsRoutes from "./products.routes.js";

const router = Router();

router.get("/health", (req, res) => {
  res.json({ status: "ok", time: new Date().toISOString() });
});

router.use("/auth", authRoutes);

router.use(requireAuth);

router.use("/products", productsRoutes);
router.use("/cart", cartRoutes);
router.use("/orders", ordersRoutes);

export default router;
```

**File:** `src/scripts/seed.js`

```js
import { env } from "../config/env.js";
import { connectDb, disconnectDb } from "../config/db.js";
import { Cart } from "../models/Cart.js";
import { Order } from "../models/Order.js";
import { Product } from "../models/Product.js";
import { RefreshToken } from "../models/RefreshToken.js";
import { User } from "../models/User.js";
import { hashPassword } from "../utils/password.js";

if (env.NODE_ENV === "production") {
  console.error("Refusing to seed a production database.");
  process.exit(1);
}

await connectDb();

await Promise.all([
  Product.deleteMany({}),
  Cart.deleteMany({}),
  Order.deleteMany({}),
  User.deleteMany({}),
  RefreshToken.deleteMany({}),
]);

const passwordHash = await hashPassword("Password123!");

await User.insertMany([
  { name: "Admin", email: "admin@example.com", role: "admin", passwordHash },
  { name: "Demo Shopper", email: "user1@example.com", passwordHash },
  { name: "Second Shopper", email: "user2@example.com", passwordHash },
]);

const categories = ["electronics", "books", "clothing", "home", "sports", "toys"];

const products = Array.from({ length: 36 }, (_, i) => {
  const n = i + 1;
  const category = categories[i % categories.length];
  return {
    name: `${category[0].toUpperCase()}${category.slice(1)} item ${n}`,
    description: `A great ${category} product (number ${n}). Lorem ipsum dolor sit amet, consectetur adipiscing elit.`,
    priceCents: ((n * 137) % 9000) + 499,
    imageUrl: `https://picsum.photos/seed/shop${n}/600/600`,
    category,
    stock: n % 9 === 0 ? 0 : (n * 7) % 15 + 3,
  };
});

await Product.insertMany(products);

console.log(`Seeded ${products.length} products and 3 users.`);
console.log("Logins: user1@example.com or admin@example.com / Password123!");

await disconnectDb();
```

**Explanation:** products spread across six categories with varied prices (from about $5 to $95) and stock. Every 9th product has **stock 0**, so you can see "Sold out" states. The seed only runs outside production and deletes everything first.

Run:

```bash
npm run seed
npm run dev
```

---

## 12. Server build 6: test the API

Create `requests.http` in `projects/shop/server`:

```
@host = http://localhost:3001/api

### login as shopper
# @name login
POST {{host}}/auth/login
Content-Type: application/json

{ "email": "user1@example.com", "password": "Password123!" }

###
@token = {{login.response.body.accessToken}}

### categories
GET {{host}}/products/categories
Authorization: Bearer {{token}}

### list products (page 1, newest)
GET {{host}}/products?limit=5
Authorization: Bearer {{token}}

### search + category + sort
GET {{host}}/products?q=item&category=books&sort=price_asc
Authorization: Bearer {{token}}

### my cart (empty at first)
GET {{host}}/cart
Authorization: Bearer {{token}}

### add a product to the cart (paste a real product id)
PUT {{host}}/cart/items/PASTE_PRODUCT_ID
Authorization: Bearer {{token}}
Content-Type: application/json

{ "quantity": 2 }

### too many (should be 409)
PUT {{host}}/cart/items/PASTE_PRODUCT_ID
Authorization: Bearer {{token}}
Content-Type: application/json

{ "quantity": 20 }

### checkout
# @name order
POST {{host}}/orders
Authorization: Bearer {{token}}
Content-Type: application/json

{ "shippingAddress": { "fullName": "Demo Shopper", "line1": "1 Main St", "city": "Dhaka", "postalCode": "1200", "country": "Bangladesh" } }

###
@orderId = {{order.response.body.id}}

### pay
POST {{host}}/orders/{{orderId}}/pay
Authorization: Bearer {{token}}
Content-Type: application/json

{ "simulateDecline": false }

### my orders
GET {{host}}/orders
Authorization: Bearer {{token}}

### cancel (only works while pending)
POST {{host}}/orders/{{orderId}}/cancel
Authorization: Bearer {{token}}
```

**What to check**

| Test | Expected |
|---|---|
| List products | `{ data, page, limit, total: 36, hasMore }`, prices in cents |
| Category filter + sort | only that category, ascending prices |
| Add 2 of a product | cart view with `lineTotalCents`, `shippingCents`, `totalCents` |
| Quantity above stock | `409 Only N left in stock` |
| Sold-out product (stock 0) | `409 Out of stock` |
| Checkout with an empty cart | `400 Your cart is empty` |
| Checkout | `201`, status `pending`, cart is empty afterwards, and the product's stock dropped |
| Pay with `simulateDecline: true` | `402`, and the order stays `pending` |
| Pay normally | status `paid`, `paidAt` set |
| Pay again | `409 This order can no longer be paid` |
| Cancel a pending order | status `cancelled`, **stock restored** (check the product) |
| Cancel a paid order | `409` |
| Read another user's order id | `404` |
| `POST /products` as a normal user | `403` |
| `POST /products` as admin (login as `admin@example.com`) | `201` |

**Look at the database.** After a checkout, open `orders` in Compass: the items contain **name and price copies**. Change a product's price and check that old orders keep the old price.

---

## 13. App setup: start from your practice code

From the repo root:

```bash
mkdir -p projects/shop
cd projects/shop
npx create-expo-app@latest mobile
cd mobile
```

### 13.1 NativeWind

Repeat the setup you did in Module 1 (Part 5). The short version, from inside `mobile`:

```bash
npm install --save-exact nativewind@5.0.0-rc.0 react-native-css@3.1.0-rc.0
npx expo install react-native-reanimated react-native-worklets react-native-safe-area-context expo-system-ui
npm install --save-dev --save-exact tailwindcss@4.1.12 @tailwindcss/postcss@4.1.12 postcss lightningcss@1.30.1
```

Then **copy** the config files from your practice app, so you don't retype them:

```bash
P=../../../practice/mobile
cp $P/postcss.config.mjs $P/global.css $P/metro.config.js .
```

And repeat the remaining small steps from Module 1: the `"overrides"` block for `lightningcss` in `package.json`, `"userInterfaceStyle": "automatic"` in `app.json`, `import "../global.css"` at the top of the root layout (we do that below), and the `nativewind-env.d.ts` file.

### 13.2 Libraries

```bash
npm install axios @tanstack/react-query zustand
npx expo install expo-secure-store expo-image
```

### 13.3 Copy what you can reuse

Remember the **source root** rule from Module 6 Part 0 (`src/` or project root). Run these from the source root. Adjust the `P=` path if your practice code is in `src/`.

```bash
mkdir -p lib components
P=../../../practice/mobile

cp $P/lib/api.ts $P/lib/authStore.ts $P/lib/authApi.ts $P/lib/useMe.ts $P/lib/queryClient.ts lib/
cp $P/components/AppButton.tsx components/
cp $P/app/sign-in.tsx $P/app/sign-up.tsx app/
```

(If your practice code lives under `src/`, use `$P/src/lib/...` and so on.)

Then:

1. **`sign-in.tsx`:** in the line `Dev accounts: user1@example.com / Password123!`, keep it (same dev accounts), and change the title text from "Mini Social" to "Shop".
2. **`.env.local`** (in `mobile`):

```
EXPO_PUBLIC_API_URL=http://YOUR_MAC_IP:3001/api
```

   (Your Mac's address from `ipconfig getifaddr en0`, port **3001**.) Also create `.env.example` with a placeholder.
3. **Delete** the Expo starter's example files in `app/` that you won't use (the sample `explore` tab, `modal`, etc.). We replace the layout and tabs below.

Check `git status` shows no `.env.local`.

---

## 14. App build 1: types, money and API functions

**File:** `lib/types.ts`

```ts
export type Product = {
  id: string;
  name: string;
  description: string;
  priceCents: number;
  imageUrl: string;
  category: string;
  stock: number;
  createdAt: string;
};

export type ProductsPage = {
  data: Product[];
  page: number;
  limit: number;
  total: number;
  hasMore: boolean;
};

export type CartLine = {
  productId: string;
  name: string;
  imageUrl: string;
  unitPriceCents: number;
  quantity: number;
  lineTotalCents: number;
  stock: number;
};

export type Cart = {
  items: CartLine[];
  itemCount: number;
  subtotalCents: number;
  shippingCents: number;
  totalCents: number;
};

export type OrderStatus = "pending" | "paid" | "shipped" | "cancelled";

export type OrderItem = {
  product: string;
  name: string;
  imageUrl: string;
  unitPriceCents: number;
  quantity: number;
};

export type ShippingAddress = {
  fullName: string;
  line1: string;
  city: string;
  postalCode: string;
  country: string;
};

export type Order = {
  id: string;
  items: OrderItem[];
  subtotalCents: number;
  shippingCents: number;
  totalCents: number;
  status: OrderStatus;
  shippingAddress: ShippingAddress;
  paidAt: string | null;
  createdAt: string;
};

export type SortKey = "newest" | "price_asc" | "price_desc";
```

**File:** `lib/money.ts`

```ts
export const FREE_SHIPPING_THRESHOLD_CENTS = 5000;
export const FLAT_SHIPPING_CENTS = 500;

export function formatMoney(cents: number) {
  return `$${(cents / 100).toFixed(2)}`;
}

export function calcShipping(subtotalCents: number) {
  if (subtotalCents === 0) return 0;
  return subtotalCents >= FREE_SHIPPING_THRESHOLD_CENTS ? 0 : FLAT_SHIPPING_CENTS;
}
```

**Explanation:** `formatMoney` is the **only** place cents become dollars. `calcShipping` mirrors the server's rule so optimistic updates can predict totals. **The server is the source of truth**: the real value always replaces the prediction when the server answers.

**File:** `lib/shopApi.ts`

```ts
import { api } from "./api";
import {
  Cart,
  Order,
  Product,
  ProductsPage,
  ShippingAddress,
  SortKey,
} from "./types";

type GetProductsOptions = {
  page: number;
  q?: string;
  category?: string | null;
  sort?: SortKey;
};

export async function getProducts(
  { page, q, category, sort }: GetProductsOptions,
  signal?: AbortSignal
) {
  const { data } = await api.get<ProductsPage>("/products", {
    params: { page, limit: 12, q: q || undefined, category: category || undefined, sort },
    signal,
  });
  return data;
}

export async function getCategories(signal?: AbortSignal) {
  const { data } = await api.get<string[]>("/products/categories", { signal });
  return data;
}

export async function getProduct(id: string, signal?: AbortSignal) {
  const { data } = await api.get<Product>(`/products/${id}`, { signal });
  return data;
}

export async function getCart(signal?: AbortSignal) {
  const { data } = await api.get<Cart>("/cart", { signal });
  return data;
}

export async function putCartItem(productId: string, quantity: number) {
  const { data } = await api.put<Cart>(`/cart/items/${productId}`, { quantity });
  return data;
}

export async function createOrder(shippingAddress: ShippingAddress) {
  const { data } = await api.post<Order>("/orders", { shippingAddress });
  return data;
}

export async function payOrder(id: string, simulateDecline = false) {
  const { data } = await api.post<Order>(`/orders/${id}/pay`, { simulateDecline });
  return data;
}

export async function cancelOrder(id: string) {
  const { data } = await api.post<Order>(`/orders/${id}/cancel`);
  return data;
}

export async function getOrders(signal?: AbortSignal) {
  const { data } = await api.get<Order[]>("/orders", { signal });
  return data;
}

export async function getOrder(id: string, signal?: AbortSignal) {
  const { data } = await api.get<Order>(`/orders/${id}`, { signal });
  return data;
}
```

**Explanation:** every server call in one file, exactly the structure from Module 5. `q: q || undefined` turns an empty string into `undefined`, so Axios leaves it out of the URL.

---

## 15. App build 2: the cart hook

**File:** `lib/useCart.ts`

```ts
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { calcShipping } from "./money";
import { getCart, putCartItem } from "./shopApi";
import { useAuthStore } from "./authStore";
import { Cart } from "./types";

type SetQuantityVariables = { productId: string; quantity: number };

function applyQuantity(cart: Cart, productId: string, quantity: number): Cart {
  const items = cart.items
    .map((line) =>
      line.productId === productId
        ? { ...line, quantity, lineTotalCents: line.unitPriceCents * quantity }
        : line
    )
    .filter((line) => line.quantity > 0);

  const subtotalCents = items.reduce((sum, line) => sum + line.lineTotalCents, 0);
  const shippingCents = calcShipping(subtotalCents);

  return {
    items,
    itemCount: items.reduce((sum, line) => sum + line.quantity, 0),
    subtotalCents,
    shippingCents,
    totalCents: subtotalCents + shippingCents,
  };
}

export function useCart() {
  const queryClient = useQueryClient();
  const signedIn = useAuthStore((state) => state.refreshToken !== null);

  const query = useQuery({
    queryKey: ["cart"],
    queryFn: ({ signal }) => getCart(signal),
    enabled: signedIn,
  });

  const setQuantity = useMutation<
    Cart,
    Error,
    SetQuantityVariables,
    { previous?: Cart }
  >({
    mutationKey: ["cart"],
    mutationFn: ({ productId, quantity }) => putCartItem(productId, quantity),

    onMutate: async ({ productId, quantity }) => {
      await queryClient.cancelQueries({ queryKey: ["cart"] });
      const previous = queryClient.getQueryData<Cart>(["cart"]);

      const hasLine = previous?.items.some((line) => line.productId === productId);
      if (previous && hasLine) {
        queryClient.setQueryData<Cart>(
          ["cart"],
          applyQuantity(previous, productId, quantity)
        );
      }
      return { previous };
    },

    onError: (_error, _variables, context) => {
      if (context?.previous) {
        queryClient.setQueryData(["cart"], context.previous);
      }
    },

    onSettled: () => {
      if (queryClient.isMutating({ mutationKey: ["cart"] }) === 1) {
        queryClient.invalidateQueries({ queryKey: ["cart"] });
      }
    },
  });

  return { query, setQuantity };
}
```

**Explanation**

*`applyQuantity`* is a **pure function**: given the cart, a product and a new quantity, it returns a **new** cart with recalculated line total, subtotal, shipping and count. Lines with quantity 0 are removed.

*The mutation's four generic types* tell TypeScript: what the server returns (`Cart`), the error type, the variables we pass, and the **context** we return from `onMutate`.

*The optimistic update, step by step:*

1. **`onMutate`** runs **before** the request.
   - `cancelQueries` stops any in-flight cart refetch from overwriting our optimistic value.
   - Save the current cache as `previous` (for rollback).
   - If the product is **already in the cart**, update the cache immediately with `applyQuantity`. The screen changes **instantly**. (Adding a **new** product from the detail screen isn't predicted, since we don't have the product's data here. The button just shows a spinner.)
   - Return `{ previous }`. It becomes the `context` in the next callbacks.
2. **`onError`:** the request failed (for example "Only 3 left in stock"), so **restore `previous`**. The user sees the quantity jump back, and we can show the error message.
3. **`onSettled`** runs after success **or** failure: refetch the real cart from the server to make sure the screen matches the truth. The condition `isMutating(...) === 1` means "only refetch when this is the **last** pending cart change". If the user taps "+" five times quickly, five mutations are in flight, and refetching after each would make the numbers flicker.
- `mutationKey: ["cart"]` is what `isMutating` counts.

`useCart()` returns the query (the cart) and the mutation (to change quantities). Any screen can call it. The cart is cached once, shared by all.

---

## 16. App build 3: root layout and tabs

**File:** `app/_layout.tsx` (replace the whole file)

```tsx
import "../global.css";
import { useEffect } from "react";
import {
  AppState,
  AppStateStatus,
  Platform,
  useColorScheme,
} from "react-native";
import { SplashScreen, Stack } from "expo-router";
import { StatusBar } from "expo-status-bar";
import { QueryClientProvider, focusManager } from "@tanstack/react-query";
import { queryClient } from "../lib/queryClient";
import { useAuthStore } from "../lib/authStore";

SplashScreen.preventAutoHideAsync();

function onAppStateChange(status: AppStateStatus) {
  if (Platform.OS !== "web") {
    focusManager.setFocused(status === "active");
  }
}

function RootNavigator() {
  const refreshToken = useAuthStore((state) => state.refreshToken);
  const ready = useAuthStore((state) => state.ready);
  const restore = useAuthStore((state) => state.restore);
  const isDark = useColorScheme() === "dark";

  const signedIn = refreshToken !== null;

  useEffect(() => {
    restore();
  }, [restore]);

  useEffect(() => {
    if (ready) {
      SplashScreen.hideAsync();
    }
  }, [ready]);

  useEffect(() => {
    if (ready && !signedIn) {
      queryClient.clear();
    }
  }, [ready, signedIn]);

  if (!ready) {
    return null;
  }

  return (
    <Stack
      screenOptions={{
        headerStyle: { backgroundColor: isDark ? "#000000" : "#ffffff" },
        headerTintColor: isDark ? "#ffffff" : "#000000",
        contentStyle: { backgroundColor: isDark ? "#000000" : "#f3f4f6" },
      }}
    >
      <Stack.Protected guard={signedIn}>
        <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
        <Stack.Screen name="product/[id]" options={{ title: "Product" }} />
        <Stack.Screen name="checkout" options={{ title: "Checkout" }} />
        <Stack.Screen name="order/[id]" options={{ title: "Order" }} />
      </Stack.Protected>

      <Stack.Protected guard={!signedIn}>
        <Stack.Screen name="sign-in" options={{ headerShown: false }} />
        <Stack.Screen name="sign-up" options={{ headerShown: false }} />
      </Stack.Protected>
    </Stack>
  );
}

export default function RootLayout() {
  useEffect(() => {
    const subscription = AppState.addEventListener("change", onAppStateChange);
    return () => subscription.remove();
  }, []);

  return (
    <QueryClientProvider client={queryClient}>
      <StatusBar style="auto" />
      <RootNavigator />
    </QueryClientProvider>
  );
}
```

**Explanation:** the Module 9 layout, trimmed: no gesture root and no notifications (this app doesn't use them). Same guards, same splash handling, same cache clearing on sign-out. The private screens are `(tabs)`, `product/[id]`, `checkout` and `order/[id]`.

**File:** `app/(tabs)/_layout.tsx`

```tsx
import { Tabs } from "expo-router";
import { Ionicons } from "@expo/vector-icons";
import { useColorScheme } from "react-native";
import { useCart } from "../../lib/useCart";

export default function TabsLayout() {
  const isDark = useColorScheme() === "dark";
  const { query } = useCart();
  const itemCount = query.data?.itemCount ?? 0;

  return (
    <Tabs
      screenOptions={{
        tabBarActiveTintColor: "#2563eb",
        headerStyle: { backgroundColor: isDark ? "#000000" : "#ffffff" },
        headerTintColor: isDark ? "#ffffff" : "#000000",
        tabBarStyle: { backgroundColor: isDark ? "#000000" : "#ffffff" },
      }}
    >
      <Tabs.Screen
        name="index"
        options={{
          title: "Shop",
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="storefront-outline" size={size} color={color} />
          ),
        }}
      />
      <Tabs.Screen
        name="cart"
        options={{
          title: "Cart",
          tabBarBadge: itemCount > 0 ? itemCount : undefined,
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="cart-outline" size={size} color={color} />
          ),
        }}
      />
      <Tabs.Screen
        name="orders"
        options={{
          title: "Orders",
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="receipt-outline" size={size} color={color} />
          ),
        }}
      />
      <Tabs.Screen
        name="profile"
        options={{
          title: "Profile",
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="person-outline" size={size} color={color} />
          ),
        }}
      />
    </Tabs>
  );
}
```

**Explanation:** the **Cart tab badge** shows the item count from the shared cart query. When you add something anywhere in the app, the badge updates by itself, because every screen reads the same cached `["cart"]` data. That is the benefit of putting server data in TanStack Query.

---

## 17. App build 4: catalog

**File:** `components/Chip.tsx`

```tsx
import { Pressable, Text } from "react-native";

type ChipProps = {
  label: string;
  active: boolean;
  onPress: () => void;
};

export default function Chip({ label, active, onPress }: ChipProps) {
  return (
    <Pressable
      onPress={onPress}
      className={`rounded-full px-4 py-2 ${
        active ? "bg-blue-600" : "bg-gray-200 dark:bg-neutral-800"
      }`}
    >
      <Text className={active ? "text-white" : "text-black dark:text-white"}>
        {label}
      </Text>
    </Pressable>
  );
}
```

**File:** `components/ProductCard.tsx`

```tsx
import { memo } from "react";
import { Pressable, Text, View } from "react-native";
import { Link } from "expo-router";
import { Image } from "expo-image";
import { formatMoney } from "../lib/money";
import { Product } from "../lib/types";

type ProductCardProps = {
  product: Product;
  width: number;
};

function ProductCardBase({ product, width }: ProductCardProps) {
  const soldOut = product.stock === 0;

  return (
    <Link
      href={{ pathname: "/product/[id]", params: { id: product.id } }}
      asChild
    >
      <Pressable
        style={{ width }}
        className="overflow-hidden rounded-2xl bg-white active:opacity-80 dark:bg-neutral-900"
      >
        <Image
          source={{ uri: product.imageUrl }}
          style={{ width, height: width }}
          contentFit="cover"
        />
        {soldOut ? (
          <View className="absolute left-2 top-2 rounded-full bg-black/70 px-2 py-1">
            <Text className="text-xs text-white">Sold out</Text>
          </View>
        ) : null}
        <View className="gap-1 p-3">
          <Text
            numberOfLines={2}
            className="text-sm font-medium text-black dark:text-white"
          >
            {product.name}
          </Text>
          <Text className="text-base font-bold text-black dark:text-white">
            {formatMoney(product.priceCents)}
          </Text>
        </View>
      </Pressable>
    </Link>
  );
}

export default memo(ProductCardBase);
```

**File:** `app/(tabs)/index.tsx` (replace the whole file)

```tsx
import { useState } from "react";
import {
  ActivityIndicator,
  FlatList,
  ScrollView,
  Text,
  TextInput,
  View,
  useWindowDimensions,
} from "react-native";
import { useInfiniteQuery, useQuery } from "@tanstack/react-query";
import AppButton from "../../components/AppButton";
import Chip from "../../components/Chip";
import ProductCard from "../../components/ProductCard";
import { getCategories, getProducts } from "../../lib/shopApi";
import { SortKey } from "../../lib/types";

const GAP = 12;

const SORTS: { key: SortKey; label: string }[] = [
  { key: "newest", label: "Newest" },
  { key: "price_asc", label: "Price: low to high" },
  { key: "price_desc", label: "Price: high to low" },
];

export default function CatalogScreen() {
  const { width } = useWindowDimensions();
  const cardWidth = (width - GAP * 3) / 2;

  const [text, setText] = useState("");
  const [q, setQ] = useState("");
  const [category, setCategory] = useState<string | null>(null);
  const [sort, setSort] = useState<SortKey>("newest");

  const categories = useQuery({
    queryKey: ["categories"],
    queryFn: ({ signal }) => getCategories(signal),
    staleTime: 30 * 60 * 1000,
  });

  const products = useInfiniteQuery({
    queryKey: ["products", { q, category, sort }],
    queryFn: ({ pageParam, signal }) =>
      getProducts({ page: pageParam, q, category, sort }, signal),
    initialPageParam: 1,
    getNextPageParam: (lastPage) => (lastPage.hasMore ? lastPage.page + 1 : undefined),
  });

  const items = products.data?.pages.flatMap((page) => page.data) ?? [];

  const footer = products.isFetchingNextPage ? (
    <View className="py-6">
      <ActivityIndicator />
    </View>
  ) : products.isFetchNextPageError ? (
    <View className="items-center gap-3 py-6">
      <Text className="text-gray-500 dark:text-gray-400">Couldn't load more.</Text>
      <AppButton
        title="Try again"
        variant="outline"
        onPress={() => products.fetchNextPage()}
      />
    </View>
  ) : null;

  return (
    <View className="flex-1">
      <View className="gap-3 p-3">
        <View className="flex-row items-center gap-2">
          <TextInput
            className="flex-1 rounded-xl border border-gray-300 bg-white px-4 py-3 text-base text-black dark:border-neutral-700 dark:bg-neutral-900 dark:text-white"
            placeholder="Search products..."
            placeholderTextColor="#9ca3af"
            value={text}
            onChangeText={setText}
            onSubmitEditing={() => setQ(text.trim())}
            returnKeyType="search"
            autoCapitalize="none"
          />
          <AppButton title="Go" onPress={() => setQ(text.trim())} />
        </View>

        <ScrollView horizontal showsHorizontalScrollIndicator={false}>
          <View className="flex-row gap-2">
            <Chip
              label="All"
              active={category === null}
              onPress={() => setCategory(null)}
            />
            {categories.data?.map((name) => (
              <Chip
                key={name}
                label={name[0].toUpperCase() + name.slice(1)}
                active={category === name}
                onPress={() => setCategory(name)}
              />
            ))}
          </View>
        </ScrollView>

        <ScrollView horizontal showsHorizontalScrollIndicator={false}>
          <View className="flex-row gap-2">
            {SORTS.map((option) => (
              <Chip
                key={option.key}
                label={option.label}
                active={sort === option.key}
                onPress={() => setSort(option.key)}
              />
            ))}
          </View>
        </ScrollView>
      </View>

      {products.isPending ? (
        <View className="flex-1 items-center justify-center">
          <ActivityIndicator size="large" />
        </View>
      ) : products.isError && items.length === 0 ? (
        <View className="flex-1 items-center justify-center gap-4 p-6">
          <Text className="text-center text-red-500">{products.error.message}</Text>
          <AppButton title="Try again" onPress={() => products.refetch()} />
        </View>
      ) : (
        <FlatList
          data={items}
          keyExtractor={(item) => item.id}
          numColumns={2}
          columnWrapperStyle={{ gap: GAP, paddingHorizontal: GAP }}
          contentContainerStyle={{ gap: GAP, paddingBottom: 24 }}
          renderItem={({ item }) => <ProductCard product={item} width={cardWidth} />}
          ListEmptyComponent={
            <Text className="p-6 text-center text-gray-500 dark:text-gray-400">
              No products found.
            </Text>
          }
          ListFooterComponent={footer}
          refreshing={products.isRefetching && !products.isFetchingNextPage}
          onRefresh={() => products.refetch()}
          onEndReached={() => {
            if (
              products.hasNextPage &&
              !products.isFetchingNextPage &&
              !products.isFetchNextPageError
            ) {
              products.fetchNextPage();
            }
          }}
          onEndReachedThreshold={0.5}
        />
      )}
    </View>
  );
}
```

**Explanation**

- **Filter state** is four separate pieces: `text` (what's typed), `q` (what was submitted), `category`, `sort`.
- The **query key includes the filters**: `["products", { q, category, sort }]`. Each combination has its own cache entry and its own pages. Change a filter and the list switches to that entry, and going back to a previous filter is **instant** (cached).
- **Offset infinite query:** pages are numbered. `initialPageParam: 1`, and `getNextPageParam` returns `page + 1` while the server says `hasMore`.
- `cardWidth = (screen width - 3 gaps) / 2` gives exactly two cards per row, with spacing (the same arithmetic as Module 3's photo grid). A fixed width also stops a last odd card from stretching.
- `numColumns={2}` makes the grid. Its value is constant, so there's no live-change problem.
- The two filter rows are **horizontal scroll views of chips**. The `Chip` component's look depends on `active`.
- Categories come from the server, so adding a product with a new category appears in the chips automatically.
- States: first load spinner, first-load error with retry, empty result message, footer for loading more / load-more error.

---

## 18. App build 5: product detail

**File:** `components/QuantityStepper.tsx`

```tsx
import { Pressable, Text, View } from "react-native";

type QuantityStepperProps = {
  value: number;
  min?: number;
  max: number;
  onChange: (value: number) => void;
  disabled?: boolean;
};

export default function QuantityStepper({
  value,
  min = 0,
  max,
  onChange,
  disabled = false,
}: QuantityStepperProps) {
  const canDecrease = !disabled && value > min;
  const canIncrease = !disabled && value < max;

  return (
    <View className="flex-row items-center gap-3">
      <Pressable
        onPress={() => onChange(value - 1)}
        disabled={!canDecrease}
        hitSlop={8}
        className={`h-9 w-9 items-center justify-center rounded-full bg-gray-200 dark:bg-neutral-800 ${
          canDecrease ? "" : "opacity-40"
        }`}
      >
        <Text className="text-xl text-black dark:text-white">-</Text>
      </Pressable>

      <Text className="min-w-6 text-center text-base font-semibold text-black dark:text-white">
        {value}
      </Text>

      <Pressable
        onPress={() => onChange(value + 1)}
        disabled={!canIncrease}
        hitSlop={8}
        className={`h-9 w-9 items-center justify-center rounded-full bg-gray-200 dark:bg-neutral-800 ${
          canIncrease ? "" : "opacity-40"
        }`}
      >
        <Text className="text-xl text-black dark:text-white">+</Text>
      </Pressable>
    </View>
  );
}
```

**Explanation:** a **controlled** component (Module 2): it shows `value` and asks the parent to change it. `canDecrease` and `canIncrease` are derived, and dim and disable the buttons at the limits.

**File:** `app/product/[id].tsx`

```tsx
import { useState } from "react";
import { ActivityIndicator, ScrollView, Text, View } from "react-native";
import { router, useLocalSearchParams } from "expo-router";
import { Image } from "expo-image";
import { useQuery } from "@tanstack/react-query";
import AppButton from "../../components/AppButton";
import QuantityStepper from "../../components/QuantityStepper";
import { ApiError } from "../../lib/api";
import { formatMoney } from "../../lib/money";
import { getProduct } from "../../lib/shopApi";
import { useCart } from "../../lib/useCart";

const OBJECT_ID = /^[0-9a-fA-F]{24}$/;

export default function ProductScreen() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const validId = OBJECT_ID.test(id);

  const { query: cart, setQuantity } = useCart();
  const [quantity, setQty] = useState(1);

  const product = useQuery({
    queryKey: ["product", id],
    queryFn: ({ signal }) => getProduct(id, signal),
    enabled: validId,
  });

  const notFound =
    !validId ||
    (product.error instanceof ApiError &&
      (product.error.status === 404 || product.error.status === 400));

  if (notFound) {
    return (
      <View className="flex-1 items-center justify-center gap-4 p-6">
        <Text className="text-xl font-bold text-black dark:text-white">
          Product not found
        </Text>
        <AppButton title="Go back" onPress={() => router.back()} />
      </View>
    );
  }

  if (product.isPending) {
    return (
      <View className="flex-1 items-center justify-center">
        <ActivityIndicator size="large" />
      </View>
    );
  }

  if (product.isError) {
    return (
      <View className="flex-1 items-center justify-center gap-4 p-6">
        <Text className="text-center text-red-500">{product.error.message}</Text>
        <AppButton title="Try again" onPress={() => product.refetch()} />
      </View>
    );
  }

  const item = product.data;
  const inCart = cart.data?.items.find((line) => line.productId === id)?.quantity ?? 0;
  const room = Math.max(0, item.stock - inCart);
  const soldOut = item.stock === 0;

  function addToCart() {
    setQuantity.mutate({ productId: id, quantity: inCart + quantity });
  }

  return (
    <ScrollView contentContainerClassName="gap-4 pb-8">
      <Image
        source={{ uri: item.imageUrl }}
        style={{ width: "100%", aspectRatio: 1 }}
        contentFit="cover"
      />

      <View className="gap-3 px-4">
        <Text className="text-2xl font-bold text-black dark:text-white">
          {item.name}
        </Text>
        <Text className="text-2xl font-bold text-blue-600">
          {formatMoney(item.priceCents)}
        </Text>
        <Text className="text-sm text-gray-500 dark:text-gray-400">
          {soldOut
            ? "Sold out"
            : item.stock <= 5
              ? `Only ${item.stock} left`
              : "In stock"}
          {inCart > 0 ? `  ·  ${inCart} in your cart` : ""}
        </Text>
        <Text className="text-base text-black dark:text-white">
          {item.description}
        </Text>

        {!soldOut ? (
          <View className="flex-row items-center justify-between">
            <Text className="text-base text-black dark:text-white">Quantity</Text>
            <QuantityStepper
              value={Math.min(quantity, Math.max(room, 1))}
              min={1}
              max={Math.max(room, 1)}
              onChange={setQty}
              disabled={room === 0}
            />
          </View>
        ) : null}

        {setQuantity.isError ? (
          <Text className="text-red-500">{setQuantity.error.message}</Text>
        ) : null}

        <AppButton
          title={
            soldOut
              ? "Sold out"
              : room === 0
                ? "All available units are in your cart"
                : setQuantity.isPending
                  ? "Adding..."
                  : `Add ${quantity} to cart`
          }
          onPress={addToCart}
          disabled={soldOut || room === 0 || setQuantity.isPending}
        />
      </View>
    </ScrollView>
  );
}
```

**Explanation**

- The not-found / loading / error ordering is the pattern from Module 8's post detail.
- `inCart` reads the quantity already in the cart, from the shared cart query. **`room`** = stock minus what's already in the cart. The stepper's maximum is `room`, so a user can't pick more than exist.
- `addToCart` sets the **new total** (`inCart + quantity`), matching the server's "set a quantity" design.
- The stock line gives honest messaging: "Only 3 left" below 5.
- `setQuantity.isError` shows the server's reason (for example someone else bought the last ones meanwhile).
- The button text changes across five states (sold out, no room, adding, ready).

---

## 19. App build 6: cart screen

**File:** `app/(tabs)/cart.tsx`

```tsx
import { ActivityIndicator, FlatList, Text, View } from "react-native";
import { router } from "expo-router";
import { Image } from "expo-image";
import AppButton from "../../components/AppButton";
import QuantityStepper from "../../components/QuantityStepper";
import {
  FREE_SHIPPING_THRESHOLD_CENTS,
  formatMoney,
} from "../../lib/money";
import { useCart } from "../../lib/useCart";

export default function CartScreen() {
  const { query, setQuantity } = useCart();

  if (query.isPending) {
    return (
      <View className="flex-1 items-center justify-center">
        <ActivityIndicator size="large" />
      </View>
    );
  }

  if (query.isError) {
    return (
      <View className="flex-1 items-center justify-center gap-4 p-6">
        <Text className="text-center text-red-500">{query.error.message}</Text>
        <AppButton title="Try again" onPress={() => query.refetch()} />
      </View>
    );
  }

  const cart = query.data;
  const hasProblem = cart.items.some((line) => line.quantity > line.stock);
  const remainingForFree = FREE_SHIPPING_THRESHOLD_CENTS - cart.subtotalCents;

  return (
    <View className="flex-1">
      <FlatList
        data={cart.items}
        keyExtractor={(line) => line.productId}
        contentContainerClassName="gap-2 p-3"
        refreshing={query.isRefetching}
        onRefresh={() => query.refetch()}
        ListEmptyComponent={
          <View className="items-center gap-4 py-20">
            <Text className="text-lg text-gray-500 dark:text-gray-400">
              Your cart is empty.
            </Text>
            <AppButton title="Browse products" onPress={() => router.navigate("/")} />
          </View>
        }
        renderItem={({ item: line }) => (
          <View className="flex-row items-center gap-3 rounded-2xl bg-white p-3 dark:bg-neutral-900">
            <Image
              source={{ uri: line.imageUrl }}
              style={{ width: 72, height: 72, borderRadius: 12 }}
              contentFit="cover"
            />
            <View className="flex-1 gap-1">
              <Text
                numberOfLines={2}
                className="text-sm font-medium text-black dark:text-white"
              >
                {line.name}
              </Text>
              <Text className="text-sm text-gray-500 dark:text-gray-400">
                {formatMoney(line.unitPriceCents)} each
              </Text>
              {line.quantity > line.stock ? (
                <Text className="text-xs text-red-500">
                  {line.stock === 0 ? "Out of stock" : `Only ${line.stock} left`}
                </Text>
              ) : null}
              <QuantityStepper
                value={line.quantity}
                min={0}
                max={Math.min(line.stock, 20)}
                onChange={(next) =>
                  setQuantity.mutate({ productId: line.productId, quantity: next })
                }
              />
            </View>
            <Text className="font-bold text-black dark:text-white">
              {formatMoney(line.lineTotalCents)}
            </Text>
          </View>
        )}
      />

      {cart.items.length > 0 ? (
        <View className="gap-2 border-t border-gray-200 bg-white p-4 dark:border-neutral-800 dark:bg-neutral-900">
          {setQuantity.isError ? (
            <Text className="text-red-500">{setQuantity.error.message}</Text>
          ) : null}

          {cart.shippingCents > 0 ? (
            <Text className="text-sm text-gray-500 dark:text-gray-400">
              Add {formatMoney(remainingForFree)} more for free shipping
            </Text>
          ) : null}

          <View className="flex-row justify-between">
            <Text className="text-gray-600 dark:text-gray-300">Subtotal</Text>
            <Text className="text-black dark:text-white">
              {formatMoney(cart.subtotalCents)}
            </Text>
          </View>
          <View className="flex-row justify-between">
            <Text className="text-gray-600 dark:text-gray-300">Shipping</Text>
            <Text className="text-black dark:text-white">
              {cart.shippingCents === 0 ? "Free" : formatMoney(cart.shippingCents)}
            </Text>
          </View>
          <View className="flex-row justify-between">
            <Text className="text-lg font-bold text-black dark:text-white">Total</Text>
            <Text className="text-lg font-bold text-black dark:text-white">
              {formatMoney(cart.totalCents)}
            </Text>
          </View>

          <AppButton
            title="Checkout"
            onPress={() => router.push("/checkout")}
            disabled={hasProblem}
          />
          {hasProblem ? (
            <Text className="text-center text-xs text-red-500">
              Fix the items marked above to continue.
            </Text>
          ) : null}
        </View>
      ) : null}
    </View>
  );
}
```

**Explanation**

- **Tap "+" or "-": the number and totals change at once** (optimistic update from Build 2). Watch your server terminal: the request follows a moment later. Press "-" at 1 to remove the line (quantity 0).
- `max={Math.min(line.stock, 20)}` respects both stock and the server's per-line cap.
- If a line's quantity exceeds current stock (someone bought items after you added yours), we show the problem and **disable Checkout** until you fix it.
- The "Add $X more for free shipping" hint uses the same threshold constant as the server.
- The summary bar sits **outside** the list, pinned at the bottom.
- `router.navigate("/")` from the empty state jumps to the Shop tab.
- Pull-to-refresh refetches the cart from the server.

**Try:** turn on airplane mode and tap "+". The number jumps up and then **snaps back** with an error message. That is rollback working.

---

## 20. App build 7: checkout

**File:** `app/checkout.tsx`

```tsx
import { useRef, useState } from "react";
import {
  Alert,
  Keyboard,
  KeyboardAvoidingView,
  Platform,
  ScrollView,
  Switch,
  Text,
  TextInput,
  View,
} from "react-native";
import { router } from "expo-router";
import { useQueryClient } from "@tanstack/react-query";
import AppButton from "../components/AppButton";
import { formatMoney } from "../lib/money";
import { createOrder, payOrder } from "../lib/shopApi";
import { useCart } from "../lib/useCart";
import { ShippingAddress } from "../lib/types";

type Field = keyof ShippingAddress;

const FIELDS: { key: Field; label: string; autoComplete?: "name" | "street-address" | "postal-code" }[] = [
  { key: "fullName", label: "Full name", autoComplete: "name" },
  { key: "line1", label: "Address", autoComplete: "street-address" },
  { key: "city", label: "City" },
  { key: "postalCode", label: "Postal code", autoComplete: "postal-code" },
  { key: "country", label: "Country" },
];

export default function CheckoutScreen() {
  const queryClient = useQueryClient();
  const { query: cart } = useCart();

  const [address, setAddress] = useState<ShippingAddress>({
    fullName: "",
    line1: "",
    city: "",
    postalCode: "",
    country: "",
  });
  const [submitted, setSubmitted] = useState(false);
  const [busy, setBusy] = useState(false);
  const [formError, setFormError] = useState("");
  const [simulateDecline, setSimulateDecline] = useState(false);

  const refs = useRef<Record<string, TextInput | null>>({});

  const missing = FIELDS.filter((field) => !address[field.key].trim());

  async function placeOrder() {
    Keyboard.dismiss();
    setSubmitted(true);
    setFormError("");
    if (missing.length > 0) return;

    setBusy(true);
    let orderId: string;

    try {
      const trimmed = Object.fromEntries(
        FIELDS.map((field) => [field.key, address[field.key].trim()])
      ) as ShippingAddress;

      const order = await createOrder(trimmed);
      orderId = order.id;
    } catch (error) {
      setBusy(false);
      setFormError(error instanceof Error ? error.message : "Could not place the order.");
      queryClient.invalidateQueries({ queryKey: ["cart"] });
      return;
    }

    queryClient.invalidateQueries({ queryKey: ["cart"] });
    queryClient.invalidateQueries({ queryKey: ["orders"] });
    queryClient.invalidateQueries({ queryKey: ["products"] });

    try {
      await payOrder(orderId, simulateDecline);
    } catch (error) {
      const message = error instanceof Error ? error.message : "Payment failed.";
      Alert.alert(
        "Payment failed",
        `${message}\n\nYour order is saved as pending. You can pay or cancel it from your orders.`
      );
    }

    queryClient.invalidateQueries({ queryKey: ["orders"] });
    setBusy(false);
    router.replace({ pathname: "/order/[id]", params: { id: orderId } });
  }

  const totals = cart.data;

  return (
    <KeyboardAvoidingView
      className="flex-1"
      behavior={Platform.OS === "ios" ? "padding" : "height"}
    >
      <ScrollView
        contentContainerClassName="gap-3 p-4"
        keyboardShouldPersistTaps="handled"
      >
        <Text className="text-xl font-bold text-black dark:text-white">
          Shipping address
        </Text>

        {FIELDS.map((field, index) => {
          const isLast = index === FIELDS.length - 1;
          const error = submitted && !address[field.key].trim();
          return (
            <View key={field.key} className="gap-1">
              <TextInput
                ref={(node) => {
                  refs.current[field.key] = node;
                }}
                className="rounded-xl border border-gray-300 bg-white px-4 py-3 text-base text-black dark:border-neutral-700 dark:bg-neutral-900 dark:text-white"
                placeholder={field.label}
                placeholderTextColor="#9ca3af"
                value={address[field.key]}
                onChangeText={(value) =>
                  setAddress((prev) => ({ ...prev, [field.key]: value }))
                }
                autoComplete={field.autoComplete}
                returnKeyType={isLast ? "done" : "next"}
                onSubmitEditing={() => {
                  if (isLast) {
                    placeOrder();
                  } else {
                    refs.current[FIELDS[index + 1].key]?.focus();
                  }
                }}
              />
              {error ? (
                <Text className="text-sm text-red-500">{field.label} is required</Text>
              ) : null}
            </View>
          );
        })}

        {totals ? (
          <View className="mt-2 gap-1 rounded-2xl bg-white p-4 dark:bg-neutral-900">
            <View className="flex-row justify-between">
              <Text className="text-gray-600 dark:text-gray-300">
                {totals.itemCount} items
              </Text>
              <Text className="text-black dark:text-white">
                {formatMoney(totals.subtotalCents)}
              </Text>
            </View>
            <View className="flex-row justify-between">
              <Text className="text-gray-600 dark:text-gray-300">Shipping</Text>
              <Text className="text-black dark:text-white">
                {totals.shippingCents === 0 ? "Free" : formatMoney(totals.shippingCents)}
              </Text>
            </View>
            <View className="flex-row justify-between">
              <Text className="text-lg font-bold text-black dark:text-white">Total</Text>
              <Text className="text-lg font-bold text-black dark:text-white">
                {formatMoney(totals.totalCents)}
              </Text>
            </View>
          </View>
        ) : null}

        <View className="flex-row items-center justify-between">
          <Text className="flex-1 text-gray-600 dark:text-gray-300">
            Developer option: simulate a declined card
          </Text>
          <Switch value={simulateDecline} onValueChange={setSimulateDecline} />
        </View>

        {formError ? <Text className="text-red-500">{formError}</Text> : null}

        <AppButton
          title={busy ? "Placing order..." : "Place order and pay"}
          onPress={placeOrder}
          disabled={busy || !totals || totals.itemCount === 0}
        />
      </ScrollView>
    </KeyboardAvoidingView>
  );
}
```

**Explanation**

- The form uses the **data-driven field list** `FIELDS`, so five inputs share one block of code. Refs are kept in an object (`refs.current[field.key]`), and "next" jumps to the following field.
- `Object.fromEntries(FIELDS.map(...))` builds a trimmed copy of the address.
- **The checkout is two server steps**, so we run them in sequence with plain `try/catch` (a multi-step workflow is easier to read this way than chaining mutations):
  1. **Create the order.** If this fails (empty cart, **not enough stock**), we show the message. We also refetch the cart so the screen shows the truth.
  2. **Pay.** If payment fails, **the order already exists as `pending`**. We tell the user clearly, and **still go to the order screen**, where they can retry payment or cancel. This is the state machine from Part 5.5 in action.
- After both steps we invalidate the carts, orders and products (stock changed, so catalog data is stale) and `router.replace` to the order detail, so Back doesn't return to the checkout form.
- The developer switch sends `simulateDecline: true` to test the failure path.
- `busy` prevents double submission.

---

## 21. App build 8: orders

**File:** `components/StatusBadge.tsx`

```tsx
import { Text, View } from "react-native";
import { OrderStatus } from "../lib/types";

const STYLES: Record<OrderStatus, { box: string; text: string; label: string }> = {
  pending: { box: "bg-amber-100", text: "text-amber-800", label: "Pending" },
  paid: { box: "bg-green-100", text: "text-green-800", label: "Paid" },
  shipped: { box: "bg-blue-100", text: "text-blue-800", label: "Shipped" },
  cancelled: { box: "bg-gray-200", text: "text-gray-700", label: "Cancelled" },
};

export default function StatusBadge({ status }: { status: OrderStatus }) {
  const style = STYLES[status];
  return (
    <View className={`self-start rounded-full px-3 py-1 ${style.box}`}>
      <Text className={`text-xs font-semibold ${style.text}`}>{style.label}</Text>
    </View>
  );
}
```

**Explanation:** a lookup table maps each status to complete class strings (never built from pieces).

**File:** `app/(tabs)/orders.tsx`

```tsx
import { ActivityIndicator, FlatList, Pressable, Text, View } from "react-native";
import { Link } from "expo-router";
import { useQuery } from "@tanstack/react-query";
import AppButton from "../../components/AppButton";
import StatusBadge from "../../components/StatusBadge";
import { formatMoney } from "../../lib/money";
import { getOrders } from "../../lib/shopApi";

export default function OrdersScreen() {
  const orders = useQuery({
    queryKey: ["orders"],
    queryFn: ({ signal }) => getOrders(signal),
  });

  if (orders.isPending) {
    return (
      <View className="flex-1 items-center justify-center">
        <ActivityIndicator size="large" />
      </View>
    );
  }

  if (orders.isError) {
    return (
      <View className="flex-1 items-center justify-center gap-4 p-6">
        <Text className="text-center text-red-500">{orders.error.message}</Text>
        <AppButton title="Try again" onPress={() => orders.refetch()} />
      </View>
    );
  }

  return (
    <FlatList
      data={orders.data}
      keyExtractor={(order) => order.id}
      contentContainerClassName="gap-2 p-3"
      refreshing={orders.isRefetching}
      onRefresh={() => orders.refetch()}
      ListEmptyComponent={
        <Text className="p-10 text-center text-gray-500 dark:text-gray-400">
          No orders yet.
        </Text>
      }
      renderItem={({ item: order }) => (
        <Link href={{ pathname: "/order/[id]", params: { id: order.id } }} asChild>
          <Pressable className="gap-2 rounded-2xl bg-white p-4 active:opacity-80 dark:bg-neutral-900">
            <View className="flex-row items-center justify-between">
              <Text className="text-sm text-gray-500 dark:text-gray-400">
                {new Date(order.createdAt).toLocaleDateString()}
              </Text>
              <StatusBadge status={order.status} />
            </View>
            <Text className="text-base text-black dark:text-white">
              {order.items.reduce((n, item) => n + item.quantity, 0)} items
            </Text>
            <Text className="text-lg font-bold text-black dark:text-white">
              {formatMoney(order.totalCents)}
            </Text>
          </Pressable>
        </Link>
      )}
    />
  );
}
```

**File:** `app/order/[id].tsx`

```tsx
import { ActivityIndicator, Alert, ScrollView, Text, View } from "react-native";
import { router, useLocalSearchParams } from "expo-router";
import { Image } from "expo-image";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import AppButton from "../../components/AppButton";
import StatusBadge from "../../components/StatusBadge";
import { formatMoney } from "../../lib/money";
import { cancelOrder, getOrder, payOrder } from "../../lib/shopApi";

export default function OrderScreen() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const queryClient = useQueryClient();

  const order = useQuery({
    queryKey: ["order", id],
    queryFn: ({ signal }) => getOrder(id, signal),
  });

  function refreshEverything() {
    queryClient.invalidateQueries({ queryKey: ["order", id] });
    queryClient.invalidateQueries({ queryKey: ["orders"] });
    queryClient.invalidateQueries({ queryKey: ["products"] });
  }

  const pay = useMutation({
    mutationFn: () => payOrder(id),
    onSuccess: refreshEverything,
  });

  const cancel = useMutation({
    mutationFn: () => cancelOrder(id),
    onSuccess: refreshEverything,
  });

  function confirmCancel() {
    Alert.alert("Cancel order?", "Items go back into stock.", [
      { text: "Keep order", style: "cancel" },
      { text: "Cancel order", style: "destructive", onPress: () => cancel.mutate() },
    ]);
  }

  if (order.isPending) {
    return (
      <View className="flex-1 items-center justify-center">
        <ActivityIndicator size="large" />
      </View>
    );
  }

  if (order.isError) {
    return (
      <View className="flex-1 items-center justify-center gap-4 p-6">
        <Text className="text-center text-red-500">{order.error.message}</Text>
        <AppButton title="Go back" onPress={() => router.back()} />
      </View>
    );
  }

  const data = order.data;
  const busy = pay.isPending || cancel.isPending;

  return (
    <ScrollView contentContainerClassName="gap-4 p-4">
      <View className="flex-row items-center justify-between">
        <Text className="text-sm text-gray-500 dark:text-gray-400">
          Placed {new Date(data.createdAt).toLocaleString()}
        </Text>
        <StatusBadge status={data.status} />
      </View>

      <View className="gap-3 rounded-2xl bg-white p-4 dark:bg-neutral-900">
        {data.items.map((item) => (
          <View key={item.product} className="flex-row items-center gap-3">
            <Image
              source={{ uri: item.imageUrl }}
              style={{ width: 56, height: 56, borderRadius: 10 }}
              contentFit="cover"
            />
            <View className="flex-1">
              <Text numberOfLines={2} className="text-black dark:text-white">
                {item.name}
              </Text>
              <Text className="text-sm text-gray-500 dark:text-gray-400">
                {item.quantity} x {formatMoney(item.unitPriceCents)}
              </Text>
            </View>
            <Text className="font-semibold text-black dark:text-white">
              {formatMoney(item.unitPriceCents * item.quantity)}
            </Text>
          </View>
        ))}
      </View>

      <View className="gap-1 rounded-2xl bg-white p-4 dark:bg-neutral-900">
        <View className="flex-row justify-between">
          <Text className="text-gray-600 dark:text-gray-300">Subtotal</Text>
          <Text className="text-black dark:text-white">
            {formatMoney(data.subtotalCents)}
          </Text>
        </View>
        <View className="flex-row justify-between">
          <Text className="text-gray-600 dark:text-gray-300">Shipping</Text>
          <Text className="text-black dark:text-white">
            {data.shippingCents === 0 ? "Free" : formatMoney(data.shippingCents)}
          </Text>
        </View>
        <View className="flex-row justify-between">
          <Text className="text-lg font-bold text-black dark:text-white">Total</Text>
          <Text className="text-lg font-bold text-black dark:text-white">
            {formatMoney(data.totalCents)}
          </Text>
        </View>
      </View>

      <View className="gap-1 rounded-2xl bg-white p-4 dark:bg-neutral-900">
        <Text className="font-semibold text-black dark:text-white">Ships to</Text>
        <Text className="text-gray-600 dark:text-gray-300">
          {data.shippingAddress.fullName}
        </Text>
        <Text className="text-gray-600 dark:text-gray-300">
          {data.shippingAddress.line1}
        </Text>
        <Text className="text-gray-600 dark:text-gray-300">
          {data.shippingAddress.city}, {data.shippingAddress.postalCode}
        </Text>
        <Text className="text-gray-600 dark:text-gray-300">
          {data.shippingAddress.country}
        </Text>
      </View>

      {pay.isError ? <Text className="text-red-500">{pay.error.message}</Text> : null}
      {cancel.isError ? (
        <Text className="text-red-500">{cancel.error.message}</Text>
      ) : null}

      {data.status === "pending" ? (
        <View className="gap-3">
          <AppButton
            title={pay.isPending ? "Paying..." : `Pay ${formatMoney(data.totalCents)}`}
            onPress={() => pay.mutate()}
            disabled={busy}
          />
          <AppButton
            title="Cancel order"
            variant="outline"
            onPress={confirmCancel}
            disabled={busy}
          />
        </View>
      ) : null}
    </ScrollView>
  );
}
```

**Explanation**

- The order detail loads one order. Buttons appear **only for `pending`** orders. The server enforces the same rule, so the screen and server agree.
- After pay or cancel, `refreshEverything` invalidates the order, the orders list, **and the products** (a cancel puts stock back, a catalog view should update).
- Item rows use `item.product` as the key. It's unique within an order, because one cart line exists per product.
- The prices shown come from the **order's snapshot**, not from the current product, so history stays truthful.

---

## 22. App build 9: profile

**File:** `app/(tabs)/profile.tsx`

```tsx
import { ActivityIndicator, Text, View } from "react-native";
import AppButton from "../../components/AppButton";
import { logout } from "../../lib/authApi";
import { useAuthStore } from "../../lib/authStore";
import { useMe } from "../../lib/useMe";

export default function ProfileScreen() {
  const me = useMe();

  async function handleSignOut() {
    const { refreshToken, clearSession } = useAuthStore.getState();
    try {
      if (refreshToken) {
        await logout(refreshToken);
      }
    } catch {
      // Sign out on this device even if the server can't be reached.
    } finally {
      await clearSession();
    }
  }

  return (
    <View className="flex-1 gap-4 p-4">
      {me.isPending ? (
        <ActivityIndicator />
      ) : me.isError ? (
        <Text className="text-red-500">{me.error.message}</Text>
      ) : (
        <View className="gap-1">
          <Text className="text-2xl font-bold text-black dark:text-white">
            {me.data.name}
          </Text>
          <Text className="text-gray-500 dark:text-gray-400">{me.data.email}</Text>
          {me.data.role === "admin" ? (
            <Text className="text-xs font-semibold text-blue-600">ADMIN</Text>
          ) : null}
        </View>
      )}

      <AppButton title="Sign out" variant="outline" onPress={handleSignOut} />
    </View>
  );
}
```

**Explanation:** the Module 9 profile without the practice-only buttons. Signing out clears the session, and the layout's effect empties the cache. The next person to sign in on this phone sees none of your cart or orders.

---

## 23. Test script

Server: `npm run seed`, `npm run dev` (port **3001**). App: `npx expo start --clear`.

1. **Sign in** as `user1@example.com`. You see the catalog: 12 products, two columns, images load.
2. **Scroll** to the bottom: more products load, up to 36. Pull to refresh.
3. **Search** "item 1": Go. Only matching products. Clear the search text and press Go: all products again.
4. **Category chips:** tap "Books". Switch back to "All" (instant, cached). **Sort** by price low to high: check the first card is the cheapest, and scroll to confirm order across pages.
5. **Sold out:** find a "Sold out" badge (every 9th product). Open it: the button says "Sold out".
6. **Add to cart:** open a product, choose quantity 2, add. The **Cart tab badge** shows 2. Add another product: badge updates.
7. **Cart screen:** tap "+" and "-": numbers change instantly. Remove a line with "-" at 1. The free-shipping hint appears while the subtotal is under $50, and "Shipping: Free" at $50 or more.
8. **Optimistic rollback:** in the cart, turn on airplane mode, tap "+": the number jumps then snaps back with an error. Turn it off.
9. **Stock limit:** try to raise a quantity above the stock ("Only N left" or the "+" disabling).
10. **Checkout:** tap Checkout, leave fields empty and press "Place order": errors on each field. Fill in, place the order. You land on the order screen, status **Paid**. The cart is empty and the badge is gone.
11. **Declined card:** add something again, checkout with the developer switch ON: an alert says "Your card was declined" and you land on an order with status **Pending**. Tap **Pay** now: it succeeds.
12. **Cancel:** create another order with the declined switch, then tap "Cancel order". Status becomes **Cancelled**. In the catalog, the product's stock is back (open it: "Only N left" returns to the old number).
13. **Orders tab:** all orders, newest first, with status badges.
14. **Snapshot proof:** in the server, as admin, `PATCH` a product's price (REST file). Open an old order that contains it: the **old price** is still shown.
15. **Two users, one last item:** use the admin to set a product's stock to `1`. Add it to **both** `user1`'s and `user2`'s carts (two devices, or sign out and in). Check out as the first: success. Check out as the second: **"Not enough stock"** and the second user's cart shows the problem. The atomic update did its job.
16. **Dark mode** and keyboard behavior on the checkout form.
17. **Sign out** and sign in as `user2`: no trace of `user1`'s cart.

---

## 24. Challenges

1. **Admin screen:** an admin-only tab to create, edit and delete products from the app (hide it unless `me.role === "admin"`).
2. **Real stock race test:** write a Node script that fires 10 parallel checkout requests for a product with stock 3, and verify exactly 3 succeed.
3. **Transactions:** rewrite `createOrder` using a MongoDB **transaction** (`session.withTransaction`) instead of the compensating action. It needs Atlas or a replica set.
4. **Favorites:** add a wishlist (server collection) with a heart on products, using an optimistic update.
5. **Reviews:** a `reviews` collection, average rating on products (denormalized counter), and a review form.
6. **Coupons:** a coupon code with a percentage discount, validated and applied on the server.
7. **Order numbers:** a friendly sequential order number ("#1042") using a counters collection and `$inc`.
8. **Payment webhook:** build the server side of a real flow with a fake provider: `POST /payments/webhook` with a signature check, and mark the order paid **only** from there.
9. **Product images upload:** reuse Module 8's upload code for admin-created products.
10. **Text search:** replace the regex search with a MongoDB text index and compare results.
11. **Skeleton loading:** replace spinners on the catalog with pulsing placeholder cards (Reanimated).
12. **README, screenshots and a demo video** (Part 3). This one is not optional.

---

## 25. Common errors

| Symptom | Cause and fix |
|---|---|
| App shows "Network error" | Wrong IP or port in `.env.local` (this project uses **3001**), or Expo wasn't restarted with `--clear`. |
| 401 right after sign-in | A different `JWT_ACCESS_SECRET` between runs, or the app talks to the **practice** server (port 3000). |
| `/products/categories` returns "Invalid id" | The `/categories` route is registered after `/:id`. |
| Prices show `NaN` | `priceCents` missing in the response (check the model field names), or formatting a string. |
| Totals off by a cent | Floating-point math on dollars. Always do arithmetic in integer cents. |
| Cart "+" works but reverts after a moment | The server rejected it (stock limit). Check the error message and the server log. |
| Cart badge doesn't update | The tab layout isn't using `useCart()`, or the query key differs (`["cart"]` everywhere). |
| Duplicate products across pages | The sort has no unique tie-breaker. Keep `_id` as the last sort key. |
| Stock never returns after cancelling | `releaseStock` wasn't called, or the order wasn't `pending`. |
| "Cart is empty" right after adding | The cart request failed silently or is still in flight. Check the server log. |
| Two products show as one in a list | Duplicate `key`. Use `productId` / product `id`. |
| `E11000` on `carts.user` | Two carts for one user. The upsert pattern prevents it, check you used `ensureCart`. |
| After a `seed`, the app is signed in but fails | The tokens belong to users that no longer exist. Sign out and in again. |
| Images don't load | Seed image URLs come from the internet (picsum). Check the phone has internet access. |

---

## 26. Self-check questions and answers

**Questions**

1. Why store money as integer cents?
2. Why does the server, not the app, decide prices and totals?
3. Why do orders store snapshots of product data?
4. Why is "read the stock, check it, then save" unsafe, and what's the safe pattern?
5. What does `modifiedCount !== 1` tell you in `createOrder`?
6. What is a compensating action, and where do we use one?
7. Why do status changes use a filter like `status: "pending"` in the update itself?
8. Why do we return 404 (not 403) for someone else's order?
9. Why is `PUT /cart/items/:id` with a quantity better than "add one"?
10. Walk through `onMutate`, `onError` and `onSettled` in the cart hook.
11. Why do we only refetch in `onSettled` when `isMutating` is `1`?
12. Why is offset pagination acceptable for the catalog but not for a feed?

**Answers**

1. Floating-point numbers can't represent most decimals exactly (0.1 + 0.2 isn't 0.3). Integers are exact.
2. A client could send any price. The server looks up prices itself, so they can't be forged.
3. Products change price or get deleted. The order must show what the customer actually bought and paid.
4. Two requests can both pass the check before either saves, so you oversell. The safe pattern is one atomic update that checks and changes together (`updateOne({ stock: { $gte: qty } }, { $inc: { stock: -qty } })`).
5. No document matched, which means there wasn't enough stock for that item, so we abort and give back what was already reserved.
6. An action that undoes earlier steps when a later step fails. We release already-reserved stock if reserving another item, or creating the order, fails.
7. The database applies the check and the change together, so double-taps and races can't move an order into a wrong state.
8. A 403 would confirm that the order exists. 404 reveals nothing.
9. It's idempotent: sending it twice leaves the same result. "Add one" twice would add two.
10. `onMutate` cancels refetches, saves the old cart, and updates the cache immediately. `onError` restores the saved cart. `onSettled` refetches the real cart from the server.
11. With several quick taps there are several requests in flight. Refetching after each would make numbers flicker, so we refetch once, when the last one finishes.
12. The catalog changes slowly and users jump around and sort by different fields, so page numbers work. A feed changes constantly, so offsets would show duplicates or skip items, and cursors stay stable.

---

## 27. Checklist and Git

- [ ] Module 9 committed before starting
- [ ] `projects/shop/server` runs on port 3001 with its **own** database and a **new** JWT secret
- [ ] The REST file tests all pass (including the failure cases)
- [ ] I checked in Compass that orders hold **snapshots**
- [ ] The app shows the catalog, search, category and sort
- [ ] Add to cart, cart badge, optimistic quantity changes with rollback
- [ ] Checkout works, including the declined-card path leaving a pending order
- [ ] Cancel restores stock
- [ ] The two-users-one-item test shows only one buyer wins
- [ ] `.env`, `.env.local` are not in `git status`
- [ ] I wrote the README with screenshots (Part 3)
- [ ] I worked on a feature branch and merged it with a pull request
- [ ] Committed and pushed

### Git

```bash
git status
git add .
git commit -m "feat(shop): catalog, cart with optimistic updates, checkout and orders"
git tag capstone-1-shop
git push
git push --tags
```

**Next:** Capstone 2 (`module-10b.md`): a real-time chat app with Socket.IO, presence and unread counts. Then Capstone 3 (social app), Capstone 4 (your own idea), and finally Module 11 (shipping).
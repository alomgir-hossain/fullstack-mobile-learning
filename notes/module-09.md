# Module 9: Authentication and the Full-Stack Connection

**Save this file as:** `notes/module-09.md`
**Server work:** `practice/server/`
**App work:** `practice/mobile/` (this module replaces the fake sign-in from Modules 4–5 with real accounts)

**Before you start:** finish Module 8 and commit it. This module touches many files, so a clean commit gives you a safe point to return to.

**Versions and facts (checked December 2026):**
- **Password hashing:** OWASP ranks **Argon2id** first, scrypt second, and bcrypt only for legacy systems. Their minimum Argon2id setting is 19 MiB of memory, 2 passes, 1 thread. Node.js has had a **built-in `crypto.argon2()`** since v24.7.0, and you have Node 26, so you need **no extra package** for hashing.
- **JWT:** we use the `jose` library (modern, ESM, maintained).
- **Rate limiting:** `express-rate-limit`.
- Security advice changes. For anything you ship to real users, re-read the OWASP cheat sheets for Authentication and Password Storage first.

**What you will learn:** authentication vs authorization, password hashing, JWTs, access and refresh tokens with rotation and reuse detection, roles and ownership checks, rate limiting, secure token storage on the phone, Axios interceptors that refresh tokens automatically, and protected screens.

**What you will build:** register, login, refresh, logout and "me" endpoints, protected API routes with ownership rules, real sign-in and sign-up screens, silent token refresh, and a delete-post feature that only the owner (or an admin) can use.

## Contents

1. Authentication vs authorization
2. Passwords and hashing
3. JWT
4. Access tokens and refresh tokens
5. Roles and ownership
6. Other protections
7. The client side
8. Other ways to do authentication
9. How all the pieces fit
10. Build 1: install and environment
11. Build 2: password utility
12. Build 3: token utility
13. Build 4: models
14. Build 5: schemas
15. Build 6: auth service
16. Build 7: auth controller and routes
17. Build 8: auth middleware
18. Build 9: protect the API, add ownership rules and update the seed script
19. Build 10: error handling (no changes needed)
20. Build 11: test the server
21. Build 12: auth store
22. Build 13: Axios with automatic refresh
23. Build 14: auth API and `useMe`
24. Build 15: root layout
25. Build 16: sign-in and sign-up screens
26. Build 17: profile and sign-out
27. Build 18: delete a post
28. Test script
29. Challenges
30. Common errors
31. Self-check questions and answers
32. Checklist and Git

---

## 1. Authentication vs authorization

| | Question it answers | Example | Failure status |
|---|---|---|---|
| **Authentication** | **Who are you?** | email and password, a valid token | `401 Unauthorized` |
| **Authorization** | **What are you allowed to do?** | only the author can delete their post | `403 Forbidden` |

Everything in this module falls into one of the two. If you can't tell which one a rule is, ask: "do I not know who this is, or do I know and they aren't allowed?"

---

## 2. Passwords and hashing

### 2.1 The rules

1. **Never store a password.** Store a **hash**: the result of a one-way function. You can check a guess against a hash, but you can't turn the hash back into the password.
2. Use a **slow, purpose-built password hash**: Argon2id. **Not** SHA-256 or MD5. Those are made to be fast, so an attacker who steals your database can try billions of guesses per second.
3. Every password gets its own random **salt**, so two users with the same password get different hashes and precomputed tables are useless.
4. Never write passwords to logs, error messages, or responses.

### 2.2 Argon2id

Argon2id is deliberately **slow and memory-hungry**, which makes a stolen database expensive to crack. Its settings:

| Setting | Meaning | Our value |
|---|---|---|
| `memory` | how much RAM one hash needs (in KiB) | `19456` (19 MiB, OWASP's minimum) |
| `passes` | how many times it works through that memory | `2` |
| `parallelism` | threads | `1` |
| `tagLength` | length of the output hash in bytes | `32` |
| `nonce` | the salt, at least 8 bytes (16 recommended) | 16 random bytes |

A hash takes roughly a tenth of a second. That's invisible for one login and painful for a billion guesses. For production, raise the memory until one hash takes about 100 to 500 ms on your server.

We store the result as one text string that contains everything needed to verify it later (a format modeled on the standard "PHC string"):

```
$argon2id$v=19$m=19456,t=2,p=1$<salt>$<hash>
```

Because the parameters are **inside** the string, you can raise the settings later and old hashes still verify.

### 2.3 Timing attacks

Two small but important details:

- **Compare hashes with `timingSafeEqual`**, not `===`. A normal comparison stops at the first difference, which can leak information through timing.
- **When a login email doesn't exist, still do the hashing work** (against a dummy hash). Otherwise "unknown email" answers in 1 ms and "wrong password" in 100 ms, which lets an attacker discover which emails have accounts.

### 2.4 Password rules

Current guidance (NIST) favors **length over complexity**:

- Minimum 8 characters, allow up to at least 64 (we allow 128).
- Allow any characters, including spaces and emoji.
- **Don't** force "one uppercase, one number, one symbol" rules and **don't** silently trim passwords.
- In real products, also reject passwords that are in lists of known leaked passwords. (A challenge.)

---

## 3. JWT

A **JSON Web Token** is a signed string the server hands out to say "this person is user 123". It has three parts, separated by dots:

```
header.payload.signature
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI2NmYxIiwicm9sZSI6InVzZXIifQ.x8f3...
```

| Part | Contains |
|---|---|
| **Header** | the algorithm, for example `{"alg":"HS256"}` |
| **Payload** | the **claims**: facts about the token |
| **Signature** | a hash of header + payload made with a **secret** only the server knows |

### 3.1 Claims we use

| Claim | Meaning |
|---|---|
| `sub` | subject: the user's id |
| `role` | our own claim: `user` or `admin` |
| `iat` | issued at |
| `exp` | expiry time |
| `iss` | issuer: who made it |
| `aud` | audience: who it's for |

### 3.2 How it works

1. After login the server creates the payload and **signs** it with the secret.
2. The app sends the token with every request: `Authorization: Bearer <token>`.
3. The server **verifies the signature** and the expiry. If both are fine, it trusts the claims, **without asking the database**.

### 3.3 Things to understand clearly

- **A JWT is signed, not encrypted.** Anyone can read the payload (it's just base64). **Never put secrets, passwords or private data in it.** The signature only guarantees it wasn't **changed**.
- **Always pin the algorithm** when verifying (`algorithms: ["HS256"]`). There's a classic attack where a token claims `alg: none`. Good libraries refuse it, but pinning makes it certain.
- **The secret must be long and random** (at least 32 characters) and kept only in environment variables. If it leaks, anyone can forge tokens for any user.
- **You can't "cancel" a JWT** before it expires, because the server doesn't remember issuing it. That's why access tokens are **short-lived** (we use 15 minutes), and why we add refresh tokens.
- A role stored in the token stays the same until it expires. If you demote an admin, they keep admin powers for up to 15 minutes. That is an accepted trade-off for short-lived tokens.

Try reading a token yourself (Build 11). You'll see the payload in plain text.

---

## 4. Access tokens and refresh tokens

If an access token lasted 30 days, a stolen one would work for 30 days, and you couldn't revoke it. If it lasted 15 minutes, users would need to log in constantly. The solution is **two tokens**:

| | **Access token** | **Refresh token** |
|---|---|---|
| Looks like | a JWT | a random opaque string |
| Lifetime | **short** (15 minutes) | **long** (30 days) |
| Sent with | every API request | only to the refresh and logout endpoints |
| Server stores it? | no (stateless) | **yes**, as a hash, in the database |
| Can be revoked? | no (just expires) | **yes** |

### 4.1 The flow

```
login ─────────────▶ { accessToken (15 min), refreshToken (30 days) }

every request ─────▶ Authorization: Bearer <accessToken>
                      │
              401 "expired" ◀──┘
                      │
app sends refreshToken to /auth/refresh
                      │
              ◀───── { new accessToken, new refreshToken }   (the old refresh token is now dead)
                      │
app repeats the failed request with the new access token
```

The user sees none of this. They stay signed in for 30 days.

### 4.2 Rotation

Every time a refresh token is used, the server **revokes it and issues a new one**. So each refresh token works **exactly once**.

### 4.3 Reuse detection

Tokens issued in one login belong to one **family** (a shared id). If an old, already-used refresh token shows up again, someone has a copy they shouldn't have (a thief, or the real user after a thief used it first). The server can't tell which, so it **revokes the entire family**. Everyone on that login is signed out, and must log in again with the password.

### 4.4 Why the refresh token is stored hashed

If someone reads your database, you don't want them to walk off with working refresh tokens. We store a **SHA-256 hash** of each one and look it up by hashing what the app sends. (A fast hash is fine here, unlike for passwords, because the token is 256 bits of pure randomness. It can't be guessed.)

The database also has a **TTL index** that deletes each record automatically once it expires.

---

## 5. Roles and ownership

Authorization usually has two kinds of rule:

1. **Role-based:** "only admins can do this." Roles live on the user (`user` or `admin`).
2. **Ownership-based:** "you can only change **your own** posts." The server compares the post's `author` with the id from the token.

Our rules:

| Action | Who can do it |
|---|---|
| Read posts, comments | any signed-in user |
| Create posts, comments, upload images | any signed-in user |
| Edit or delete a post | its **author**, or an **admin** |

**Rule of thumb:** check authorization **on the server, in the service layer**. Hiding a button in the app is only for convenience. Anyone can send requests directly.

---

## 6. Other protections

- **Rate limiting.** Limits how many requests one IP can make in a time window. On login and register it slows password guessing and bots. `express-rate-limit` does it in a few lines.
- **Generic login errors.** Always say "Invalid email or password". Never say "no such email" or "wrong password".
- **Validate everything** (Zod, as before). Cap lengths. Password max length also protects the server from huge hashing jobs.
- **HTTPS in production.** Over plain `http`, anyone on the same Wi-Fi can read your tokens. Plain http is only acceptable on your own network while developing. Module 11 covers HTTPS.
- **Never log tokens or passwords.**
- **Don't commit secrets.** The JWT secret goes in `.env`.
- **Security headers** (Helmet) and a **request body size limit** are already in place.

---

## 7. The client side

### 7.1 Where tokens live on the phone

| Where | Safe for tokens? |
|---|---|
| **SecureStore** (Keychain / Keystore) | **yes**, we use this |
| AsyncStorage | no, it's plain text |
| React state or Zustand memory only | safe from disk, but lost when the app closes |

We keep both tokens in SecureStore, and copies in the Zustand store while the app runs.

### 7.2 What the app has to do

1. Send the access token on every request (a **request interceptor**).
2. When the server answers `401`, get a new access token with the refresh token, and **repeat the failed request** (a **response interceptor**).
3. If several requests fail at the same moment, refresh **only once** and let them all wait for the result. Otherwise parallel refreshes would use the same one-time refresh token, and reuse detection would sign the user out. This is called **single-flight** refresh.
4. If refreshing fails, the session is over: clear the tokens, clear the cache, and let the guards send the user to the sign-in screen.
5. Keep the sign-in state in one place (the auth store), so the protected-route guards from Module 4 react automatically.

### 7.3 Don't retry forever

The interceptor retries a request **at most once**, using a flag on the request. And it never tries to refresh for the `/auth/*` endpoints themselves (a failed login is a real 401, not an expired token).

---

## 8. Other ways to do authentication

- **Managed providers** such as Clerk, Auth0, Firebase Auth or Supabase Auth handle accounts, passwords, email verification, social login and security updates for you. **Many production apps use one.** We build it ourselves once so you understand what those services do.
- **Cookie sessions.** The classic web approach: the server remembers a session id in a cookie. Works well in browsers, less natural in mobile apps.
- **Social login (OAuth / OpenID Connect)** with Google or Apple. If your iOS app offers third-party sign-in, check Apple's current App Store rules about also offering Sign in with Apple.
- **Passkeys** (WebAuthn): passwordless login with biometrics. The future of login, and increasingly supported.
- **Email verification and password reset** are needed in a real product. They require sending email. We list them as challenges.

---

## 9. How all the pieces fit

```
App (Expo)                                   Server (Express)                       MongoDB
──────────                                   ────────────────                       ───────
SecureStore ── tokens                         helmet → cors → morgan → json
Zustand authStore                             /api/health
Axios interceptor ── Bearer token ──────────▶ /api/auth/*  (rate limited)  ───────▶ users
   ▲   on 401: refresh once, retry                         refresh tokens  ───────▶ refreshtokens
TanStack Query cache                          requireAuth  (verifies JWT)
Protected routes (Stack.Protected)            /api/posts, /api/uploads
                                               ownership checks in services ─────▶ posts, comments
```

---

## 10. Build 1: install and environment

In `practice/server`:

```bash
npm install jose express-rate-limit
mkdir -p src/utils
```

### Generate a secret

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"
```

Copy the long random string it prints.

**Edit `.env`:** add these lines (use **your** generated secret):

```
JWT_ACCESS_SECRET=PASTE_YOUR_LONG_RANDOM_STRING_HERE
ACCESS_TOKEN_TTL=15m
REFRESH_TOKEN_DAYS=30
```

**Edit `.env.example`** (committed, **without** a real secret):

```
JWT_ACCESS_SECRET=replace-with-a-long-random-string-at-least-32-characters
ACCESS_TOKEN_TTL=15m
REFRESH_TOKEN_DAYS=30
```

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
  JWT_ACCESS_SECRET: z.string().min(32, "must be at least 32 characters"),
  ACCESS_TOKEN_TTL: z.string().default("15m"),
  REFRESH_TOKEN_DAYS: z.coerce.number().int().positive().default(30),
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

**Explanation:** the server now **refuses to start** without a secret that is at least 32 characters. A weak or missing secret is a security hole, so we fail loudly at startup.

---

## 11. Build 2: password utility

**File:** `src/utils/password.js`

```js
import { argon2, randomBytes, timingSafeEqual } from "node:crypto";
import { promisify } from "node:util";

const argon2Async = promisify(argon2);

const PARAMS = {
  memory: 19456,
  passes: 2,
  parallelism: 1,
  tagLength: 32,
};

function toBase64(buffer) {
  return buffer.toString("base64").replace(/=+$/, "");
}

export async function hashPassword(password) {
  const salt = randomBytes(16);

  const hash = await argon2Async("argon2id", {
    message: password,
    nonce: salt,
    ...PARAMS,
  });

  const settings = `m=${PARAMS.memory},t=${PARAMS.passes},p=${PARAMS.parallelism}`;
  return ["", "argon2id", "v=19", settings, toBase64(salt), toBase64(hash)].join("$");
}

export async function verifyPassword(password, stored) {
  const parts = stored.split("$");
  if (parts.length !== 6 || parts[1] !== "argon2id") {
    return false;
  }

  const settings = Object.fromEntries(parts[3].split(",").map((pair) => pair.split("=")));
  const salt = Buffer.from(parts[4], "base64");
  const expected = Buffer.from(parts[5], "base64");

  const actual = await argon2Async("argon2id", {
    message: password,
    nonce: salt,
    memory: Number(settings.m),
    passes: Number(settings.t),
    parallelism: Number(settings.p),
    tagLength: expected.length,
  });

  return actual.length === expected.length && timingSafeEqual(actual, expected);
}
```

**Explanation**

- `promisify(argon2)` turns Node's callback-style `argon2` into one that returns a Promise, so we can `await` it. It runs on a background thread, so the server stays responsive.
- **`hashPassword`:**
  1. `randomBytes(16)` creates a fresh random salt for this password.
  2. `argon2Async("argon2id", { message, nonce, ...PARAMS })` computes the hash. In Node's API, `message` is the password and `nonce` is the salt.
  3. We assemble one string: `$argon2id$v=19$m=19456,t=2,p=1$<salt>$<hash>`. `["", "argon2id", ...].join("$")` gives the leading `$`. We remove `=` padding from the base64 pieces, as the PHC format does.
- **`verifyPassword`:**
  1. Split the stored string into its parts. If it isn't shaped like ours, return `false`.
  2. Read the **parameters out of the string** (`m`, `t`, `p`), plus the salt and the expected hash. This is why you can change `PARAMS` later without breaking old users.
  3. Hash the guess with the **same** salt and parameters.
  4. Compare with `timingSafeEqual`, after making sure the lengths match (it throws on different lengths).
- Both functions return a Promise, because hashing is slow on purpose.

---

## 12. Build 3: token utility

**File:** `src/utils/tokens.js`

```js
import crypto from "node:crypto";
import { SignJWT, jwtVerify } from "jose";
import { env } from "../config/env.js";

const secret = new TextEncoder().encode(env.JWT_ACCESS_SECRET);

const ISSUER = "mini-social-api";
const AUDIENCE = "mini-social-app";

export async function signAccessToken(user) {
  return new SignJWT({ role: user.role })
    .setProtectedHeader({ alg: "HS256" })
    .setSubject(user.id)
    .setIssuer(ISSUER)
    .setAudience(AUDIENCE)
    .setIssuedAt()
    .setExpirationTime(env.ACCESS_TOKEN_TTL)
    .sign(secret);
}

export async function verifyAccessToken(token) {
  const { payload } = await jwtVerify(token, secret, {
    issuer: ISSUER,
    audience: AUDIENCE,
    algorithms: ["HS256"],
  });

  return { id: payload.sub, role: payload.role };
}

export function generateRefreshToken() {
  return crypto.randomBytes(32).toString("base64url");
}

export function hashToken(token) {
  return crypto.createHash("sha256").update(token).digest("hex");
}
```

**Explanation**

- `secret`: `jose` wants the secret as bytes, so we encode the string once.
- **`signAccessToken(user)`** builds a JWT with a fluent chain:
  - `new SignJWT({ role })` is the custom claims.
  - `setProtectedHeader({ alg: "HS256" })` sets the signing algorithm (HMAC with SHA-256, which uses one shared secret).
  - `setSubject(user.id)` sets `sub`. `setIssuer`, `setAudience`, `setIssuedAt`, `setExpirationTime("15m")` set the other claims.
  - `.sign(secret)` produces the final string.
- **`verifyAccessToken(token)`:** `jwtVerify` checks the signature, expiry, issuer and audience, and **only accepts `HS256`**. If anything is wrong, it **throws**. On success we return only what the app needs: `{ id, role }`.
- **`generateRefreshToken`**: 32 random bytes (256 bits) in URL-safe base64. Not a JWT, just an unguessable string.
- **`hashToken`**: SHA-256 hex. We store this, never the token.

---

## 13. Build 4: models

**File:** `src/models/User.js` (replace the whole file)

```js
import mongoose from "mongoose";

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
    passwordHash: { type: String, required: true, select: false },
    role: { type: String, enum: ["user", "admin"], default: "user" },
    avatarUrl: { type: String, default: "" },
  },
  {
    timestamps: true,
    toJSON: {
      virtuals: true,
      versionKey: false,
      transform(doc, ret) {
        delete ret._id;
        delete ret.passwordHash;
        return ret;
      },
    },
  }
);

export const User = model("User", userSchema);
```

**Explanation**

- **`passwordHash` has `select: false`**: normal queries **don't return it**. To read it (only when logging in) you must explicitly ask: `.select("+passwordHash")`. This is a safety net, so you can't leak it by accident.
- The `toJSON` transform **also deletes** `passwordHash`. Two layers: even if a document loaded with the hash is sent as JSON, the hash is removed.
- `role` is limited to `"user"` or `"admin"` by `enum`.
- We no longer use the shared `jsonOptions` for users, because it must also remove the hash.

**File:** `src/models/RefreshToken.js`

```js
import mongoose from "mongoose";

const { Schema, model } = mongoose;

const refreshTokenSchema = new Schema(
  {
    user: { type: Schema.Types.ObjectId, ref: "User", required: true, index: true },
    tokenHash: { type: String, required: true, unique: true },
    family: { type: String, required: true, index: true },
    expiresAt: { type: Date, required: true },
    revokedAt: { type: Date, default: null },
  },
  { timestamps: true }
);

refreshTokenSchema.index({ expiresAt: 1 }, { expireAfterSeconds: 0 });

export const RefreshToken = model("RefreshToken", refreshTokenSchema);
```

**Explanation**

- One document per refresh token we've issued. We store the **hash**, never the token.
- `family`: the id shared by all tokens in one login chain (for reuse detection).
- `revokedAt`: `null` means "still valid". A date means "used or cancelled".
- `refreshTokenSchema.index({ expiresAt: 1 }, { expireAfterSeconds: 0 })` is a **TTL index**: MongoDB automatically deletes each document at its `expiresAt` time (it checks about once a minute). The collection cleans itself up.
- Revoked tokens are kept until they would have expired anyway, so reuse detection still works for them.

---

## 14. Build 5: schemas

**File:** `src/schemas/auth.schemas.js`

```js
import { z } from "zod";

export const registerBody = z.object({
  name: z.string().trim().min(1).max(60),
  email: z.string().trim().toLowerCase().email().max(254),
  password: z.string().min(8).max(128),
});

export const loginBody = z.object({
  email: z.string().trim().toLowerCase().email().max(254),
  password: z.string().min(1).max(128),
});

export const refreshBody = z.object({
  refreshToken: z.string().min(20).max(200),
});
```

**Explanation**

- Emails are trimmed and lowercased, so `Ali@Mail.com ` and `ali@mail.com` are the same account.
- **Passwords are not trimmed.** Spaces may be part of a password.
- The password maximum (128) protects the server from someone sending a 10 MB "password" to burn CPU.
- On login the password schema is lenient (`min(1)`): we don't reveal our password rules to attackers, and old accounts with shorter passwords still work.
- `refreshBody` checks only the rough shape and size of a refresh token.

---

## 15. Build 6: auth service

**File:** `src/services/auth.service.js`

```js
import crypto from "node:crypto";
import { env } from "../config/env.js";
import { RefreshToken } from "../models/RefreshToken.js";
import { User } from "../models/User.js";
import { HttpError } from "../utils/HttpError.js";
import { hashPassword, verifyPassword } from "../utils/password.js";
import {
  generateRefreshToken,
  hashToken,
  signAccessToken,
} from "../utils/tokens.js";

const DUMMY_HASH = await hashPassword("a-dummy-password-for-timing");
const DAY_MS = 24 * 60 * 60 * 1000;

async function issueTokens(user, family = crypto.randomUUID()) {
  const refreshToken = generateRefreshToken();

  await RefreshToken.create({
    user: user._id,
    tokenHash: hashToken(refreshToken),
    family,
    expiresAt: new Date(Date.now() + env.REFRESH_TOKEN_DAYS * DAY_MS),
  });

  return {
    accessToken: await signAccessToken(user),
    refreshToken,
  };
}

async function revokeFamily(family) {
  await RefreshToken.updateMany(
    { family, revokedAt: null },
    { $set: { revokedAt: new Date() } }
  );
}

export async function register({ name, email, password }) {
  const passwordHash = await hashPassword(password);

  let user;
  try {
    user = await User.create({
      name,
      email,
      passwordHash,
      avatarUrl: `https://picsum.photos/seed/${crypto.randomUUID()}/100`,
    });
  } catch (error) {
    if (error.code === 11000) {
      throw new HttpError(409, "An account with this email already exists");
    }
    throw error;
  }

  return { user, ...(await issueTokens(user)) };
}

export async function login({ email, password }) {
  const user = await User.findOne({ email }).select("+passwordHash");

  const valid = await verifyPassword(
    password,
    user ? user.passwordHash : DUMMY_HASH
  );

  if (!user || !valid) {
    throw new HttpError(401, "Invalid email or password");
  }

  return { user, ...(await issueTokens(user)) };
}

export async function refresh(refreshToken) {
  const record = await RefreshToken.findOne({ tokenHash: hashToken(refreshToken) });

  if (!record) {
    throw new HttpError(401, "Invalid refresh token");
  }

  if (record.revokedAt) {
    await revokeFamily(record.family);
    throw new HttpError(401, "Refresh token reuse detected. Please sign in again.");
  }

  if (record.expiresAt < new Date()) {
    throw new HttpError(401, "Refresh token expired. Please sign in again.");
  }

  const claimed = await RefreshToken.findOneAndUpdate(
    { _id: record._id, revokedAt: null },
    { $set: { revokedAt: new Date() } }
  );
  if (!claimed) {
    throw new HttpError(401, "Refresh token already used");
  }

  const user = await User.findById(record.user);
  if (!user) {
    throw new HttpError(401, "Account no longer exists");
  }

  return issueTokens(user, record.family);
}

export async function logout(refreshToken) {
  const record = await RefreshToken.findOne({ tokenHash: hashToken(refreshToken) });
  if (record) {
    await revokeFamily(record.family);
  }
}

export async function getMe(userId) {
  const user = await User.findById(userId);
  if (!user) {
    throw new HttpError(401, "Account no longer exists");
  }
  return user;
}
```

**Explanation**

*Top of the file*

- `DUMMY_HASH` is a real hash of a throwaway password, computed once when the file loads (top-level `await`). We use it to equalize login timing (Part 2.3).

*`issueTokens(user, family)`*

- Makes a refresh token, saves its **hash** with the family and an expiry date, and returns both tokens.
- A **new login creates a new family** (`crypto.randomUUID()`). A **refresh keeps the same family**.

*`register`*

- Hash the password first, then create the user. If MongoDB reports a duplicate email (code `11000` from the unique index), we convert it to a friendly **409**.
- The returned `user` is a Mongoose document. Its `toJSON` strips the hash.

*`login`*

- Fetch the user **with** the hash (`+passwordHash`).
- Always call `verifyPassword`. If the user doesn't exist, it checks against `DUMMY_HASH`, so the work (and time) is the same.
- Both "no such user" and "wrong password" give the **same** message: `Invalid email or password`.

*`refresh`* (the heart of rotation and reuse detection)

1. Look the token up by hash. Unknown → 401.
2. If it's **already revoked**, somebody is reusing a used token: **revoke the whole family**, then 401.
3. If it expired → 401.
4. **Claim it atomically:** `findOneAndUpdate` with the condition `revokedAt: null` can succeed for only one of two simultaneous requests. The loser gets a 401.
5. Load the user and issue a new pair in the **same family**.

*`logout`* revokes the whole family. It doesn't throw for unknown tokens, so it never reveals whether a token was valid.

---

## 16. Build 7: auth controller and routes

**File:** `src/controllers/auth.controller.js`

```js
import * as authService from "../services/auth.service.js";

export async function register(req, res) {
  const { body } = res.locals.validated;
  res.status(201).json(await authService.register(body));
}

export async function login(req, res) {
  const { body } = res.locals.validated;
  res.json(await authService.login(body));
}

export async function refresh(req, res) {
  const { body } = res.locals.validated;
  res.json(await authService.refresh(body.refreshToken));
}

export async function logout(req, res) {
  const { body } = res.locals.validated;
  await authService.logout(body.refreshToken);
  res.status(204).end();
}

export async function me(req, res) {
  res.json(await authService.getMe(req.user.id));
}
```

**File:** `src/routes/auth.routes.js`

```js
import { Router } from "express";
import rateLimit from "express-rate-limit";
import { env } from "../config/env.js";
import { requireAuth } from "../middleware/auth.js";
import { validate } from "../middleware/validate.js";
import * as controller from "../controllers/auth.controller.js";
import { loginBody, refreshBody, registerBody } from "../schemas/auth.schemas.js";

const router = Router();

const credentialsLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: env.NODE_ENV === "production" ? 10 : 100,
  standardHeaders: true,
  legacyHeaders: false,
  message: { error: { message: "Too many attempts. Please try again later." } },
});

router.post("/register", credentialsLimiter, validate({ body: registerBody }), controller.register);
router.post("/login", credentialsLimiter, validate({ body: loginBody }), controller.login);
router.post("/refresh", validate({ body: refreshBody }), controller.refresh);
router.post("/logout", validate({ body: refreshBody }), controller.logout);
router.get("/me", requireAuth, controller.me);

export default router;
```

**Explanation**

- `rateLimit` is middleware: it counts requests per IP. After `limit` requests in `windowMs` (15 minutes), it replies **429 Too Many Requests** with our usual error shape. We allow 10 in production and 100 in development, so your testing isn't blocked.
- `standardHeaders: true` adds the modern `RateLimit-*` headers so clients know their remaining quota.
- The limiter sits **before** validation on register and login, so abusive traffic is stopped cheaply.
- `/me` uses `requireAuth` (next build). The other routes are public by nature: you can't have a token before you log in.
- Behind a reverse proxy in production, the server sees the proxy's IP unless you configure Express's `trust proxy` setting. We cover that when deploying in Module 11.

---

## 17. Build 8: auth middleware

**File:** `src/middleware/auth.js`

```js
import { HttpError } from "../utils/HttpError.js";
import { verifyAccessToken } from "../utils/tokens.js";

export async function requireAuth(req, res, next) {
  const header = req.headers.authorization ?? "";
  const [scheme, token] = header.split(" ");

  if (scheme !== "Bearer" || !token) {
    throw new HttpError(401, "Missing access token");
  }

  try {
    req.user = await verifyAccessToken(token);
  } catch {
    throw new HttpError(401, "Invalid or expired access token");
  }

  next();
}

export function requireRole(...roles) {
  return (req, res, next) => {
    if (!req.user || !roles.includes(req.user.role)) {
      throw new HttpError(403, "You do not have permission to do that");
    }
    next();
  };
}
```

**Explanation**

- `requireAuth` expects `Authorization: Bearer <token>`. It splits the header, checks the scheme, and verifies the token. On success it attaches `req.user = { id, role }` for everything that runs later. Any failure becomes a **401**.
- It's an `async` middleware that **throws**, which works in Express 5 (thrown errors go to the error handler).
- We catch the verification error and throw our own generic message, so we never reveal **why** a token failed.
- `requireRole("admin")` is a middleware factory (like `validate`). It answers **403** when the signed-in user's role isn't in the list. We don't use it on a route yet, so it's ready for the admin challenges.

---

## 18. Build 9: protect the API and add ownership rules

**File:** `src/routes/index.js` (replace the whole file)

```js
import { Router } from "express";
import { requireAuth } from "../middleware/auth.js";
import authRoutes from "./auth.routes.js";
import postsRoutes from "./posts.routes.js";
import uploadsRoutes from "./uploads.routes.js";

const router = Router();

router.get("/health", (req, res) => {
  res.json({ status: "ok", time: new Date().toISOString() });
});

router.use("/auth", authRoutes);

router.use(requireAuth);

router.use("/posts", postsRoutes);
router.use("/uploads", uploadsRoutes);

export default router;
```

**Explanation:** **order is the design.** `health` and `auth` are registered first, so they're public. Then `router.use(requireAuth)` guards **everything registered after it**. Adding a new protected feature later can't accidentally forget the guard, as long as it goes below that line.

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
  const post = await postsService.createPost(req.user.id, body);
  res.status(201).location(`/api/posts/${post.id}`).json(post);
}

export async function update(req, res) {
  const { params, body } = res.locals.validated;
  res.json(await postsService.updatePost(params.id, req.user, body));
}

export async function remove(req, res) {
  const { params } = res.locals.validated;
  await postsService.deletePost(params.id, req.user);
  res.status(204).end();
}

export async function listComments(req, res) {
  const { params } = res.locals.validated;
  res.json(await postsService.listComments(params.id));
}

export async function createComment(req, res) {
  const { params, body } = res.locals.validated;
  const comment = await postsService.createComment(params.id, req.user.id, body);
  res.status(201).json(comment);
}
```

**Explanation:** controllers pass **who is asking** (`req.user`) to the service. The service enforces the rules. The author is **never** taken from the request body.

**File:** `src/services/posts.service.js`: make these changes.

1. **Remove** the line `import { getCurrentUser } from "./users.service.js";` and delete the file `src/services/users.service.js`.
2. **Add** this helper below `escapeRegex`:

```js
function assertCanModify(post, user) {
  const isOwner = post.author.toString() === user.id;
  if (!isOwner && user.role !== "admin") {
    throw new HttpError(403, "You can only change your own posts");
  }
}
```

3. **Replace** `createPost`, `updatePost`, `deletePost` and `createComment` with:

```js
export async function createPost(userId, { title, body, imageUrl, place }) {
  const post = await Post.create({
    author: userId,
    title,
    body,
    imageUrl: imageUrl ?? "",
    place: place ?? "",
  });

  await post.populate("author", AUTHOR_FIELDS);
  return post;
}

export async function updatePost(id, user, changes) {
  const existing = await Post.findById(id);
  if (!existing) {
    throw new HttpError(404, "Post not found");
  }
  assertCanModify(existing, user);

  const post = await Post.findByIdAndUpdate(
    id,
    { $set: changes },
    { new: true, runValidators: true }
  ).populate("author", AUTHOR_FIELDS);

  return post;
}

export async function deletePost(id, user) {
  const existing = await Post.findById(id);
  if (!existing) {
    throw new HttpError(404, "Post not found");
  }
  assertCanModify(existing, user);

  await Post.deleteOne({ _id: id });
  await Comment.deleteMany({ post: id });
}

export async function createComment(postId, userId, { body }) {
  const exists = await Post.exists({ _id: postId });
  if (!exists) {
    throw new HttpError(404, "Post not found");
  }

  const comment = await Comment.create({
    post: postId,
    author: userId,
    body,
  });
  await Post.updateOne({ _id: postId }, { $inc: { commentsCount: 1 } });

  await comment.populate("author", AUTHOR_FIELDS);
  return comment;
}
```

**Explanation**

- `createPost` and `createComment` take the **user id from the verified token**.
- `assertCanModify` implements the rule from Part 5: the author **or** an admin. `post.author` is an ObjectId, so we call `.toString()` to compare it with the string id.
- We check **existence first (404)**, then **permission (403)**. The order matters a little: if you reversed it, a non-existent post would reveal nothing, but an existing one you can't touch would also look like "not found". Either choice is defensible. We chose to tell the truth about permissions.
- `getPost`, `listPosts` and `listComments` are unchanged.

**File:** `src/scripts/seed.js`: replace to hash a password and add an admin. Replace the whole file:

```js
import { env } from "../config/env.js";
import { connectDb, disconnectDb } from "../config/db.js";
import { User } from "../models/User.js";
import { Post } from "../models/Post.js";
import { Comment } from "../models/Comment.js";
import { RefreshToken } from "../models/RefreshToken.js";
import { hashPassword } from "../utils/password.js";

if (env.NODE_ENV === "production") {
  console.error("Refusing to seed a production database.");
  process.exit(1);
}

await connectDb();

await Promise.all([
  User.deleteMany({}),
  Post.deleteMany({}),
  Comment.deleteMany({}),
  RefreshToken.deleteMany({}),
]);

const passwordHash = await hashPassword("Password123!");

const users = await User.insertMany([
  {
    name: "Admin",
    email: "admin@example.com",
    role: "admin",
    passwordHash,
    avatarUrl: "https://picsum.photos/seed/admin/100",
  },
  ...Array.from({ length: 5 }, (_, i) => ({
    name: `Demo User ${i + 1}`,
    email: `user${i + 1}@example.com`,
    passwordHash,
    avatarUrl: `https://picsum.photos/seed/user${i + 1}/100`,
  })),
]);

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
console.log("Dev logins: admin@example.com or user1@example.com, password Password123!");

await disconnectDb();
```

**Explanation:** every seeded account shares one development password. That's fine for fake dev data, and the script refuses to run in production. **Never ship accounts with known passwords.** Run it:

```bash
npm run seed
```

---

## 19. Build 10: errors for auth

No change is needed. `HttpError(401 | 403 | 409)` and the rate limiter's own 429 reply already flow through the Module 8 error handler. (The rate limiter sends its own JSON body, which we set to match our error shape.)

---

## 20. Build 11: test the server

Start the server (`npm run dev`). You can run these with **curl**, or with the **REST Client** extension using the `requests.http` file below, which captures tokens for you.

### 20.1 With `requests.http` (easiest)

Replace the contents of `server/requests.http`:

```
@host = http://localhost:3000/api

### health (public)
GET {{host}}/health

### login as a normal user
# @name login
POST {{host}}/auth/login
Content-Type: application/json

{ "email": "user1@example.com", "password": "Password123!" }

###
@accessToken = {{login.response.body.accessToken}}
@refreshToken = {{login.response.body.refreshToken}}

### who am I
GET {{host}}/auth/me
Authorization: Bearer {{accessToken}}

### posts without a token -> 401
GET {{host}}/posts

### posts with a token
GET {{host}}/posts?limit=3
Authorization: Bearer {{accessToken}}

### refresh (rotates the token)
# @name refreshed
POST {{host}}/auth/refresh
Content-Type: application/json

{ "refreshToken": "{{refreshToken}}" }

### logout
POST {{host}}/auth/logout
Content-Type: application/json

{ "refreshToken": "{{refreshToken}}" }
```

### 20.2 With curl

```bash
# register
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Test Person","email":"test@example.com","password":"correct horse battery"}'

# login (save the two tokens from the response)
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user1@example.com","password":"Password123!"}'

# use the access token
curl http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer PASTE_ACCESS_TOKEN"
```

### 20.3 What to test (and what you should see)

| Test | Expected |
|---|---|
| Register a new email | `201` with `user`, `accessToken`, `refreshToken`. **No `passwordHash` anywhere.** |
| Register the same email again | `409` |
| Register with a 5-character password | `400 Validation failed` |
| Login with the right password | `200` with tokens |
| Login with a wrong password | `401 Invalid email or password` |
| Login with an unknown email | `401`, **the same message** |
| `GET /api/posts` with no header | `401 Missing access token` |
| `GET /api/posts` with a garbage token | `401 Invalid or expired access token` |
| `GET /api/auth/me` with a valid token | `200`, your user (with `role`) |
| As `user1`, delete a post by `user2` | `403` |
| As `user1`, delete a post by `user1` | `204` |
| As `admin@example.com`, delete anyone's post | `204` |
| Spam `POST /auth/login` 101 times (dev limit) | `429` |

To find a post id by a given author, list posts and read `author.name`. Demo users are `Demo User 1` to `5` (posts are assigned round-robin).

### 20.4 Test refresh rotation and reuse detection

1. Login. Save `refreshToken` as **R1**.
2. `POST /auth/refresh` with **R1**. You get a new pair. Save the new refresh token as **R2**.
3. Use **R1 again**. Result: `401 reuse detected`.
4. Now use **R2** (which was perfectly valid a moment ago). Result: `401`. **The whole family was revoked** by step 3. This is reuse detection working.
5. Look in the `refreshtokens` collection in Compass: all tokens in that family have a `revokedAt` date.

### 20.5 Read a token yourself

```bash
node -e "console.log(JSON.parse(Buffer.from(process.argv[1].split('.')[1],'base64url')))" PASTE_ACCESS_TOKEN
```

You'll see `{ role, sub, iss, aud, iat, exp }` in plain text. That's the proof that a JWT is **readable by anyone**. The signature only stops them from changing it. Don't paste real production tokens into websites.

### 20.6 Check the database

In Compass, open the `users` collection. You'll see `passwordHash` like `$argon2id$v=19$m=19456,t=2,p=1$...`. Open `refreshtokens`: only **hashes** are there, not the tokens you got in responses.

---

## 21. Build 12: auth store

From here, all app files are in `practice/mobile` (your source root).

**File:** `lib/authStore.ts` (replace the whole file)

```ts
import { create } from "zustand";
import * as SecureStore from "expo-secure-store";

const ACCESS_KEY = "auth_access_token";
const REFRESH_KEY = "auth_refresh_token";

type AuthState = {
  accessToken: string | null;
  refreshToken: string | null;
  ready: boolean;
  restore: () => Promise<void>;
  setTokens: (accessToken: string, refreshToken: string) => Promise<void>;
  clearSession: () => Promise<void>;
};

export const useAuthStore = create<AuthState>()((set) => ({
  accessToken: null,
  refreshToken: null,
  ready: false,

  restore: async () => {
    try {
      const [accessToken, refreshToken] = await Promise.all([
        SecureStore.getItemAsync(ACCESS_KEY),
        SecureStore.getItemAsync(REFRESH_KEY),
      ]);
      set({ accessToken, refreshToken, ready: true });
    } catch {
      set({ accessToken: null, refreshToken: null, ready: true });
    }
  },

  setTokens: async (accessToken, refreshToken) => {
    await Promise.all([
      SecureStore.setItemAsync(ACCESS_KEY, accessToken),
      SecureStore.setItemAsync(REFRESH_KEY, refreshToken),
    ]);
    set({ accessToken, refreshToken });
  },

  clearSession: async () => {
    set({ accessToken: null, refreshToken: null });
    try {
      await Promise.all([
        SecureStore.deleteItemAsync(ACCESS_KEY),
        SecureStore.deleteItemAsync(REFRESH_KEY),
      ]);
    } catch {
      // The in-memory session is already cleared.
    }
  },
}));
```

**Explanation**

- Two tokens, two SecureStore keys. `restore` reads both at startup and sets `ready` (the splash screen waits for it, as in Module 5).
- `setTokens` writes to SecureStore **first**, then updates memory, so storage never lags behind.
- `clearSession` clears **memory first**, so the guards react immediately. Then it deletes from storage. If deleting fails, the user is already signed out in the app and the next launch would try with stale tokens that the server would reject.
- There's no `user` here. The user's details come from the server (`/auth/me`) through TanStack Query, which is the right home for server data.
- "Signed in" now means **a refresh token exists**.

---

## 22. Build 13: Axios with automatic refresh

**File:** `lib/api.ts` (replace the whole file)

```ts
import axios, { InternalAxiosRequestConfig } from "axios";
import { useAuthStore } from "./authStore";

export class ApiError extends Error {
  status?: number;

  constructor(message: string, status?: number) {
    super(message);
    this.name = "ApiError";
    this.status = status;
  }
}

const baseURL = process.env.EXPO_PUBLIC_API_URL;

if (!baseURL) {
  throw new Error(
    "EXPO_PUBLIC_API_URL is not set. Create .env.local and restart Expo with --clear."
  );
}

export const api = axios.create({ baseURL, timeout: 10000 });

// A second client with no interceptors, used only to refresh tokens.
const plain = axios.create({ baseURL, timeout: 10000 });

type RetriableConfig = InternalAxiosRequestConfig & { _retry?: boolean };

let refreshPromise: Promise<string> | null = null;

async function refreshAccessToken(): Promise<string> {
  const { refreshToken, setTokens, clearSession } = useAuthStore.getState();

  if (!refreshToken) {
    throw new ApiError("Not signed in", 401);
  }

  try {
    const { data } = await plain.post<{ accessToken: string; refreshToken: string }>(
      "/auth/refresh",
      { refreshToken }
    );
    await setTokens(data.accessToken, data.refreshToken);
    return data.accessToken;
  } catch (error) {
    if (axios.isAxiosError(error) && error.response) {
      await clearSession();
    }
    throw error;
  }
}

function toApiError(error: unknown) {
  if (axios.isAxiosError(error)) {
    if (error.response) {
      const serverMessage = (
        error.response.data as { error?: { message?: string } } | undefined
      )?.error?.message;

      return new ApiError(
        serverMessage ?? `Server error (${error.response.status})`,
        error.response.status
      );
    }
    return new ApiError("Network error. Check your connection.");
  }
  return error;
}

api.interceptors.request.use((config) => {
  const token = useAuthStore.getState().accessToken;
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

api.interceptors.response.use(
  (response) => response,
  async (error) => {
    const original = error.config as RetriableConfig | undefined;

    const shouldRefresh =
      axios.isAxiosError(error) &&
      error.response?.status === 401 &&
      original !== undefined &&
      !original._retry &&
      !original.url?.startsWith("/auth/");

    if (!shouldRefresh) {
      return Promise.reject(toApiError(error));
    }

    original._retry = true;

    let newToken: string;
    try {
      refreshPromise ??= refreshAccessToken().finally(() => {
        refreshPromise = null;
      });
      newToken = await refreshPromise;
    } catch {
      return Promise.reject(
        new ApiError("Your session has expired. Please sign in again.", 401)
      );
    }

    original.headers.Authorization = `Bearer ${newToken}`;
    return api(original);
  }
);
```

**Explanation**

*Two clients.* `api` has the interceptors. `plain` has none and is used **only** for the refresh call, so a failing refresh can't trigger another refresh (an infinite loop).

*Request interceptor:* reads the current `accessToken` from the store (`getState()`, because this isn't a component) and attaches it.

*Error mapping (`toApiError`):* if the server answered with our standard error shape `{ error: { message } }`, we use **its message** (so the user sees "Invalid email or password" instead of "Server error (401)"). With no response at all, it's a network error.

*Response interceptor, step by step:*

1. `shouldRefresh` is true only when **all** of these hold: it's a 401, we have the original request, we haven't retried it yet (`_retry`), and it isn't an `/auth/` call. Anything else is rejected with a normal `ApiError`.
2. Mark the request as retried: `original._retry = true`. This guarantees at most one retry.
3. **Single-flight:** `refreshPromise ??= refreshAccessToken().finally(...)`. The first failing request starts a refresh and stores its Promise. Every other request that fails meanwhile **reuses that same Promise** (`??=` only assigns when it's `null`), so only **one** refresh call is sent. `finally` resets it when done.
4. If the refresh fails, reject with "session expired". In `refreshAccessToken`, if the **server answered** with an error (the refresh token is invalid, reused or expired), we `clearSession()`. The guards then send the user to sign-in. If it failed because of a **network error** (no response), we keep the session, because the user is probably just offline.
5. Otherwise set the new token on the original request and **repeat it** with `api(original)`. That call is outside the `try`, so if the retry itself fails for some other reason, that error is reported normally and not mislabeled as "session expired".

---

## 23. Build 14: auth API and `useMe`

**File:** `lib/authApi.ts`

```ts
import { api } from "./api";

export type AuthUser = {
  id: string;
  name: string;
  email: string;
  avatarUrl: string;
  role: "user" | "admin";
};

export type AuthResponse = {
  user: AuthUser;
  accessToken: string;
  refreshToken: string;
};

export async function register(input: {
  name: string;
  email: string;
  password: string;
}) {
  const { data } = await api.post<AuthResponse>("/auth/register", input);
  return data;
}

export async function login(input: { email: string; password: string }) {
  const { data } = await api.post<AuthResponse>("/auth/login", input);
  return data;
}

export async function logout(refreshToken: string) {
  await api.post("/auth/logout", { refreshToken });
}

export async function getMe(signal?: AbortSignal) {
  const { data } = await api.get<AuthUser>("/auth/me", { signal });
  return data;
}
```

**File:** `lib/useMe.ts`

```ts
import { useQuery } from "@tanstack/react-query";
import { getMe } from "./authApi";
import { useAuthStore } from "./authStore";

export function useMe() {
  const signedIn = useAuthStore((state) => state.refreshToken !== null);

  return useQuery({
    queryKey: ["me"],
    queryFn: ({ signal }) => getMe(signal),
    enabled: signedIn,
    staleTime: 10 * 60 * 1000,
  });
}
```

**Explanation:** `useMe` is a custom hook (Module 2) around a query. Any screen that needs the current user calls `useMe()` and they all share one cached request. `enabled: signedIn` stops it from running while signed out. The query key `["me"]` is what sign-in pre-fills.

---

## 24. Build 15: root layout

This is the complete, current root layout. It combines everything from Modules 4 to 9. **Replace the whole file.**

**File:** `app/_layout.tsx`

```tsx
import "../global.css";
import { useEffect } from "react";
import {
  AppState,
  AppStateStatus,
  Platform,
  useColorScheme,
} from "react-native";
import { Href, SplashScreen, Stack, router } from "expo-router";
import { StatusBar } from "expo-status-bar";
import * as Notifications from "expo-notifications";
import { GestureHandlerRootView } from "react-native-gesture-handler";
import { QueryClientProvider, focusManager } from "@tanstack/react-query";
import { queryClient } from "../lib/queryClient";
import { useAuthStore } from "../lib/authStore";
import "../lib/notifications";

SplashScreen.preventAutoHideAsync();

function onAppStateChange(status: AppStateStatus) {
  if (Platform.OS !== "web") {
    focusManager.setFocused(status === "active");
  }
}

function useNotificationObserver() {
  useEffect(() => {
    function redirect(notification: Notifications.Notification) {
      const url = notification.request.content.data?.url;
      if (typeof url === "string") {
        router.push(url as Href);
        Notifications.clearLastNotificationResponse();
      }
    }

    const response = Notifications.getLastNotificationResponse();
    if (response?.notification) {
      redirect(response.notification);
    }

    const subscription = Notifications.addNotificationResponseReceivedListener(
      (response) => {
        redirect(response.notification);
      }
    );

    return () => subscription.remove();
  }, []);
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
        <Stack.Screen name="post/[id]" options={{ title: "Post" }} />
        <Stack.Screen
          name="new-post"
          options={{ presentation: "modal", title: "New post" }}
        />
        <Stack.Screen name="practice" options={{ headerShown: false }} />
      </Stack.Protected>

      <Stack.Protected guard={!signedIn}>
        <Stack.Screen name="sign-in" options={{ headerShown: false }} />
        <Stack.Screen name="sign-up" options={{ headerShown: false }} />
      </Stack.Protected>
    </Stack>
  );
}

export default function RootLayout() {
  useNotificationObserver();

  useEffect(() => {
    const subscription = AppState.addEventListener("change", onAppStateChange);
    return () => subscription.remove();
  }, []);

  return (
    <GestureHandlerRootView>
      <QueryClientProvider client={queryClient}>
        <StatusBar style="auto" />
        <RootNavigator />
      </QueryClientProvider>
    </GestureHandlerRootView>
  );
}
```

**What's new**

- `signedIn` is simply "a refresh token exists". When the Axios interceptor calls `clearSession()` after a failed refresh, `refreshToken` becomes `null`, the guards flip, and the user lands on sign-in. **No special navigation code is needed.**
- The effect with `queryClient.clear()` empties the cache **whenever the user is signed out**. That covers manual sign-out and forced sign-out from expired sessions in one place, and nobody ever sees someone else's cached data.
- `sign-up` joins the signed-out group.
- If you skipped the Module 6 notifications observer, remove `useNotificationObserver`, the `Notifications` import and `"../lib/notifications"`.

---

## 25. Build 16: sign-in and sign-up screens

**File:** `app/sign-in.tsx` (replace the whole file)

```tsx
import { useRef, useState } from "react";
import {
  Keyboard,
  KeyboardAvoidingView,
  Platform,
  Pressable,
  ScrollView,
  Text,
  TextInput,
  View,
} from "react-native";
import { Link, router } from "expo-router";
import { SafeAreaView } from "react-native-safe-area-context";
import { Ionicons } from "@expo/vector-icons";
import { useMutation, useQueryClient } from "@tanstack/react-query";
import AppButton from "../components/AppButton";
import { login } from "../lib/authApi";
import { useAuthStore } from "../lib/authStore";

const EMAIL_PATTERN = /^\S+@\S+\.\S+$/;

export default function SignIn() {
  const queryClient = useQueryClient();
  const setTokens = useAuthStore((state) => state.setTokens);

  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [showPassword, setShowPassword] = useState(false);
  const [submitted, setSubmitted] = useState(false);
  const passwordRef = useRef<TextInput>(null);

  const mutation = useMutation({
    mutationFn: login,
    onSuccess: async (result) => {
      await setTokens(result.accessToken, result.refreshToken);
      queryClient.setQueryData(["me"], result.user);
      router.replace("/");
    },
  });

  const trimmedEmail = email.trim();
  const emailError = !trimmedEmail
    ? "Email is required"
    : !EMAIL_PATTERN.test(trimmedEmail)
      ? "Enter a valid email"
      : "";
  const passwordError = !password ? "Password is required" : "";

  function handleSubmit() {
    Keyboard.dismiss();
    setSubmitted(true);
    if (emailError || passwordError) return;
    mutation.mutate({ email: trimmedEmail, password });
  }

  return (
    <SafeAreaView className="flex-1 bg-white dark:bg-black">
      <KeyboardAvoidingView
        className="flex-1"
        behavior={Platform.OS === "ios" ? "padding" : "height"}
      >
        <ScrollView
          contentContainerClassName="grow justify-center gap-4 p-6"
          keyboardShouldPersistTaps="handled"
        >
          <Text className="text-4xl font-bold text-black dark:text-white">
            Mini Social
          </Text>
          <Text className="mb-2 text-gray-500 dark:text-gray-400">
            Sign in to continue
          </Text>

          <View className="gap-1">
            <TextInput
              className="rounded-xl border border-gray-300 px-4 py-3 text-base text-black dark:border-neutral-700 dark:text-white"
              placeholder="Email"
              placeholderTextColor="#9ca3af"
              value={email}
              onChangeText={setEmail}
              keyboardType="email-address"
              autoCapitalize="none"
              autoCorrect={false}
              autoComplete="email"
              returnKeyType="next"
              onSubmitEditing={() => passwordRef.current?.focus()}
            />
            {submitted && emailError ? (
              <Text className="text-sm text-red-500">{emailError}</Text>
            ) : null}
          </View>

          <View className="gap-1">
            <View className="flex-row items-center rounded-xl border border-gray-300 px-4 dark:border-neutral-700">
              <TextInput
                ref={passwordRef}
                className="flex-1 py-3 text-base text-black dark:text-white"
                placeholder="Password"
                placeholderTextColor="#9ca3af"
                value={password}
                onChangeText={setPassword}
                secureTextEntry={!showPassword}
                autoCapitalize="none"
                autoComplete="current-password"
                returnKeyType="done"
                onSubmitEditing={handleSubmit}
              />
              <Pressable onPress={() => setShowPassword((s) => !s)} hitSlop={10}>
                <Ionicons
                  name={showPassword ? "eye-off-outline" : "eye-outline"}
                  size={22}
                  color="#9ca3af"
                />
              </Pressable>
            </View>
            {submitted && passwordError ? (
              <Text className="text-sm text-red-500">{passwordError}</Text>
            ) : null}
          </View>

          {mutation.isError ? (
            <Text className="text-red-500">{mutation.error.message}</Text>
          ) : null}

          <AppButton
            title={mutation.isPending ? "Signing in..." : "Sign in"}
            onPress={handleSubmit}
            disabled={mutation.isPending}
          />

          <Link href="/sign-up" className="text-center text-blue-600">
            Don't have an account? Sign up
          </Link>

          <Text className="mt-4 text-center text-xs text-gray-400">
            Dev accounts: user1@example.com / Password123!
          </Text>
        </ScrollView>
      </KeyboardAvoidingView>
    </SafeAreaView>
  );
}
```

**Explanation**

- It reuses the Module 2 form pattern: controlled inputs, `submitted` flag, derived errors, `useRef` to jump to the password field, the show/hide toggle, keyboard handling.
- `useMutation({ mutationFn: login, onSuccess })`: on success we **store the tokens** (`await setTokens`), put the returned user into the `["me"]` cache so the profile has it instantly, and `router.replace("/")`.
- The server's message ("Invalid email or password", "Too many attempts...") reaches the screen through `mutation.error.message`, thanks to the interceptor's error mapping.
- `autoComplete="email"` and `"current-password"` let the phone offer saved passwords.
- The footer line with dev accounts is for development only. Remove it before you publish.

**File:** `app/sign-up.tsx`

```tsx
import { useRef, useState } from "react";
import {
  Keyboard,
  KeyboardAvoidingView,
  Platform,
  ScrollView,
  Text,
  TextInput,
  View,
} from "react-native";
import { Link, router } from "expo-router";
import { SafeAreaView } from "react-native-safe-area-context";
import { useMutation, useQueryClient } from "@tanstack/react-query";
import AppButton from "../components/AppButton";
import { register } from "../lib/authApi";
import { useAuthStore } from "../lib/authStore";

const EMAIL_PATTERN = /^\S+@\S+\.\S+$/;

export default function SignUp() {
  const queryClient = useQueryClient();
  const setTokens = useAuthStore((state) => state.setTokens);

  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [confirm, setConfirm] = useState("");
  const [submitted, setSubmitted] = useState(false);

  const emailRef = useRef<TextInput>(null);
  const passwordRef = useRef<TextInput>(null);
  const confirmRef = useRef<TextInput>(null);

  const mutation = useMutation({
    mutationFn: register,
    onSuccess: async (result) => {
      await setTokens(result.accessToken, result.refreshToken);
      queryClient.setQueryData(["me"], result.user);
      router.replace("/");
    },
  });

  const trimmedEmail = email.trim();
  const errors = {
    name: name.trim() ? "" : "Name is required",
    email: !trimmedEmail
      ? "Email is required"
      : !EMAIL_PATTERN.test(trimmedEmail)
        ? "Enter a valid email"
        : "",
    password: password.length < 8 ? "Use at least 8 characters" : "",
    confirm: confirm !== password ? "Passwords don't match" : "",
  };
  const hasErrors = Object.values(errors).some(Boolean);

  function handleSubmit() {
    Keyboard.dismiss();
    setSubmitted(true);
    if (hasErrors) return;
    mutation.mutate({ name: name.trim(), email: trimmedEmail, password });
  }

  const inputClass =
    "rounded-xl border border-gray-300 px-4 py-3 text-base text-black dark:border-neutral-700 dark:text-white";

  return (
    <SafeAreaView className="flex-1 bg-white dark:bg-black">
      <KeyboardAvoidingView
        className="flex-1"
        behavior={Platform.OS === "ios" ? "padding" : "height"}
      >
        <ScrollView
          contentContainerClassName="grow justify-center gap-4 p-6"
          keyboardShouldPersistTaps="handled"
        >
          <Text className="text-4xl font-bold text-black dark:text-white">
            Create account
          </Text>

          <View className="gap-1">
            <TextInput
              className={inputClass}
              placeholder="Name"
              placeholderTextColor="#9ca3af"
              value={name}
              onChangeText={setName}
              autoComplete="name"
              returnKeyType="next"
              onSubmitEditing={() => emailRef.current?.focus()}
            />
            {submitted && errors.name ? (
              <Text className="text-sm text-red-500">{errors.name}</Text>
            ) : null}
          </View>

          <View className="gap-1">
            <TextInput
              ref={emailRef}
              className={inputClass}
              placeholder="Email"
              placeholderTextColor="#9ca3af"
              value={email}
              onChangeText={setEmail}
              keyboardType="email-address"
              autoCapitalize="none"
              autoCorrect={false}
              autoComplete="email"
              returnKeyType="next"
              onSubmitEditing={() => passwordRef.current?.focus()}
            />
            {submitted && errors.email ? (
              <Text className="text-sm text-red-500">{errors.email}</Text>
            ) : null}
          </View>

          <View className="gap-1">
            <TextInput
              ref={passwordRef}
              className={inputClass}
              placeholder="Password (8+ characters)"
              placeholderTextColor="#9ca3af"
              value={password}
              onChangeText={setPassword}
              secureTextEntry
              autoCapitalize="none"
              autoComplete="new-password"
              returnKeyType="next"
              onSubmitEditing={() => confirmRef.current?.focus()}
            />
            {submitted && errors.password ? (
              <Text className="text-sm text-red-500">{errors.password}</Text>
            ) : null}
          </View>

          <View className="gap-1">
            <TextInput
              ref={confirmRef}
              className={inputClass}
              placeholder="Confirm password"
              placeholderTextColor="#9ca3af"
              value={confirm}
              onChangeText={setConfirm}
              secureTextEntry
              autoCapitalize="none"
              returnKeyType="done"
              onSubmitEditing={handleSubmit}
            />
            {submitted && errors.confirm ? (
              <Text className="text-sm text-red-500">{errors.confirm}</Text>
            ) : null}
          </View>

          {mutation.isError ? (
            <Text className="text-red-500">{mutation.error.message}</Text>
          ) : null}

          <AppButton
            title={mutation.isPending ? "Creating account..." : "Sign up"}
            onPress={handleSubmit}
            disabled={mutation.isPending}
          />

          <Link href="/sign-in" className="text-center text-blue-600">
            Already have an account? Sign in
          </Link>
        </ScrollView>
      </KeyboardAvoidingView>
    </SafeAreaView>
  );
}
```

**Explanation:** the same pattern with four fields. `errors` is one object of derived messages. `Object.values(errors).some(Boolean)` is true if any message is non-empty. `confirm !== password` checks that the two passwords match **in the app only** (the server never sees `confirm`). The `inputClass` constant avoids repeating a long class string. Client-side checks improve the experience, but **the server's validation is the real one**. Try a password of `1234567` and see both layers.

---

## 26. Build 17: profile and sign-out

**File:** `app/(tabs)/profile.tsx` (replace the whole file)

```tsx
import { ActivityIndicator, Text, View } from "react-native";
import { router } from "expo-router";
import { Image } from "expo-image";
import AppButton from "../../components/AppButton";
import { logout } from "../../lib/authApi";
import { useAuthStore } from "../../lib/authStore";
import { useFavoritesStore } from "../../lib/favoritesStore";
import { mediaUrl } from "../../lib/media";
import { useMe } from "../../lib/useMe";

export default function ProfileScreen() {
  const me = useMe();
  const favoritesCount = useFavoritesStore((state) => state.ids.length);
  const clearFavorites = useFavoritesStore((state) => state.clear);

  async function handleSignOut() {
    const { refreshToken, clearSession } = useAuthStore.getState();
    try {
      if (refreshToken) {
        await logout(refreshToken);
      }
    } catch {
      // Even if the server can't be reached, sign out on this device.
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
        <View className="flex-row items-center gap-4">
          <Image
            source={{ uri: mediaUrl(me.data.avatarUrl) }}
            style={{ width: 64, height: 64, borderRadius: 32 }}
            contentFit="cover"
          />
          <View className="flex-1">
            <Text className="text-2xl font-bold text-black dark:text-white">
              {me.data.name}
            </Text>
            <Text className="text-gray-500 dark:text-gray-400">
              {me.data.email}
            </Text>
            {me.data.role === "admin" ? (
              <Text className="mt-1 text-xs font-semibold text-blue-600">
                ADMIN
              </Text>
            ) : null}
          </View>
        </View>
      )}

      <Text className="text-gray-500 dark:text-gray-400">
        {favoritesCount} favorite posts
      </Text>

      <AppButton title="New post" onPress={() => router.push("/new-post")} />
      <AppButton
        title="Practice lessons"
        variant="outline"
        onPress={() => router.push("/practice")}
      />
      <AppButton
        title="Clear favorites"
        variant="outline"
        onPress={clearFavorites}
        disabled={favoritesCount === 0}
      />
      <AppButton title="Sign out" variant="outline" onPress={handleSignOut} />
    </View>
  );
}
```

**Explanation**

- `useMe()` loads the profile from the server. The three states (loading, error, data) follow the same pattern as everywhere else.
- **Sign-out:** tell the server to revoke the token family (best effort), then **always** clear the local session in `finally`. A user must always be able to sign out, even offline. The guards and the cache-clearing effect do the rest.
- The `ADMIN` label appears only for admin accounts.

---

## 27. Build 18: delete a post

**Add to `lib/postsApi.ts`:**

```ts
export async function deletePost(id: string) {
  await api.delete(`/posts/${id}`);
}
```

**Edit `app/post/[id].tsx`** (from Module 8). Four small changes.

1. Add imports:

```tsx
import { Alert } from "react-native";
import { InfiniteData } from "@tanstack/react-query";
import { useMe } from "../../lib/useMe";
import { createComment, deletePost, getComments, getPost } from "../../lib/postsApi";
import { ApiComment, PostsPage } from "../../lib/types";
```

(Merge with your existing imports, so you import `Alert` from `react-native` together with the others, and `deletePost` appears in the existing `postsApi` import.)

2. Below the `addComment` mutation, add:

```tsx
  const me = useMe();

  const removePost = useMutation({
    mutationFn: () => deletePost(id),
    onSuccess: () => {
      queryClient.setQueryData<InfiniteData<PostsPage, string | null>>(
        ["posts"],
        (old) =>
          old && {
            ...old,
            pages: old.pages.map((page) => ({
              ...page,
              data: page.data.filter((item) => item.id !== id),
            })),
          }
      );
      queryClient.removeQueries({ queryKey: ["post", id] });
      router.back();
    },
  });

  function confirmDelete() {
    Alert.alert("Delete post?", "This can't be undone.", [
      { text: "Cancel", style: "cancel" },
      {
        text: "Delete",
        style: "destructive",
        onPress: () => removePost.mutate(),
      },
    ]);
  }
```

3. After `const post = postQuery.data;` add:

```tsx
  const canManage =
    me.data !== undefined &&
    (me.data.id === post.author.id || me.data.role === "admin");
```

4. Inside the returned `ScrollView`, right **before** the `Comments` heading `Text`, add:

```tsx
      {canManage ? (
        <View className="gap-2">
          <AppButton
            title={removePost.isPending ? "Deleting..." : "Delete post"}
            variant="outline"
            onPress={confirmDelete}
            disabled={removePost.isPending}
          />
          {removePost.isError ? (
            <Text className="text-red-500">{removePost.error.message}</Text>
          ) : null}
        </View>
      ) : null}
```

**Explanation**

- `canManage` shows the button only to the **author or an admin**. This is convenience only. The server enforces the rule with a 403 anyway.
- `Alert.alert` with a `"destructive"` button asks for confirmation before deleting.
- On success we **remove the post from the cached list** (so Home updates instantly), drop its own cache entry, and go back.
- If the server says 403 (for example the user's role changed), the error text appears.

---

## 28. Test script

**Server:** `npm run seed` then `npm run dev`. **App:** `npx expo start --clear`.

1. **Fresh install state:** the app opens on **Sign in** (no tokens).
2. **Wrong password:** shows "Invalid email or password". Try an invalid email format: client error appears before any request.
3. **Sign in** as `user1@example.com` / `Password123!`. You reach Home. Profile shows the name and email.
4. **Fully close the app and reopen it.** You stay signed in (tokens in SecureStore, restored at startup).
5. **Sign out.** You land on Sign in. Press the back gesture: you can't get back in.
6. **Sign up** a new account (use an email like `you@example.com` and an 8+ character password). Check Compass: a new user with a hash. Sign out and sign in again with it.
7. **Duplicate email:** sign up with the same email: "An account with this email already exists".
8. **Ownership:** as `user1`, open a post by someone else: **no delete button**. Open your own post (`Demo User 1`): delete button appears. Delete it. Home updates.
9. **Admin:** sign in as `admin@example.com`. Every post has a delete button. Profile shows ADMIN. Delete a post by someone else.
10. **Silent refresh (the important one).** Stop the server. In `.env` set `ACCESS_TOKEN_TTL=20s`, start it again, sign in in the app. Wait **30 seconds**, then pull to refresh on Home. It works: watch the **server log**. You'll see a `401` on `/posts`, then `/auth/refresh`, then a successful `/posts`. The user noticed nothing. **Set the TTL back to `15m`** afterwards.
11. **Refresh failure:** with the app signed in, run `npm run seed` (it wipes users and tokens). Pull to refresh in the app: the access token is rejected, the refresh fails, and you're sent to Sign in automatically.
12. **Offline:** stop the server and open the app: you stay signed in and see network errors. You are **not** signed out just because the server is down.
13. **Rate limit:** temporarily change the development limit in `src/routes/auth.routes.js` from `100` to `5`, then try six wrong passwords in a row. The sixth attempt shows "Too many attempts. Please try again later." Change the limit back to `100` afterwards (the counter also resets when you restart the server).

---

## 29. Challenges

1. **Update post:** add an "Edit" screen (using `PATCH /api/posts/:id`) that only the owner or an admin sees.
2. **Admin-only endpoint:** add `GET /api/admin/users` protected with `requireRole("admin")`, and test that a normal user gets `403`.
3. **Change password:** add `POST /api/auth/change-password` that requires the current password, and **revokes all of the user's refresh tokens**.
4. **Sessions list:** add "sign out of all devices" (revoke every refresh-token family for the user).
5. **Common-password check:** reject passwords from a small list of very common ones.
6. **Account lockout:** after 5 failed logins for the same **email** (not just IP) within 15 minutes, answer 429. Think about how to avoid letting attackers lock out real users.
7. **Refresh grace period:** allow a just-used refresh token to be reused within 10 seconds (to survive a lost response on a bad network) without triggering family revocation.
8. **Email verification:** add an `emailVerifiedAt` field and a verification token flow (you can print the link in the server console instead of sending real email).
9. **Password reset:** design the endpoints and token rules for "forgot password". What must a reset token **never** allow?
10. **Biometric unlock:** use `expo-local-authentication` to require Face ID or fingerprint before showing the app after it has been in the background.
11. **Argon2 tuning:** time `hashPassword` with different `memory` and `passes` values and pick settings that take about 200 ms on your Mac.
12. **Move to a provider:** read the docs of Clerk, Auth0 or Supabase Auth and list what they handle that you'd have to build yourself.

---

## 30. Common errors

| Symptom | Cause and fix |
|---|---|
| Server exits: `JWT_ACCESS_SECRET: must be at least 32 characters` | Secret missing or too short in `.env`. Generate one with the `node -e` command. |
| `401 Missing access token` from the app | The request had no token. Is the user signed in? Did `restore()` run before the call? |
| `401 Invalid or expired access token` on every request | Wrong secret (changed `.env` after issuing tokens), or the phone's clock is far off, or the token really expired and refresh isn't working. |
| App flips to Sign in right after logging in | The refresh failed with an answer from the server. Check the server log for `/auth/refresh`. |
| Endless refresh loop | The `_retry` flag or the `/auth/` URL check is missing in the interceptor. |
| Two refresh calls at once, then logged out | Single-flight is broken: `refreshPromise` isn't shared. Reuse detection treats the second call as theft. |
| `crypto.argon2 is not a function` | Node older than 24.7.0. Check `node -v`. |
| `RangeError: Input buffers must have the same byte length` | You compared hashes of different lengths with `timingSafeEqual`. Our code checks lengths first. |
| `passwordHash` shows up in a response | A schema `toJSON` transform is missing, or `select("+passwordHash")` result was serialized by hand. |
| `Cannot read properties of undefined (reading 'id')` in a controller | `requireAuth` isn't running before that route. Check the order in `routes/index.js`. |
| `429` during normal testing | The dev limit (100/15 min) was hit. Wait, or restart the server (in-memory counters reset). |
| `E11000 duplicate key` on `tokenHash` | Practically impossible with random tokens. If it happens, check you aren't inserting the same token twice. |
| SecureStore errors on startup | A key contains an invalid character. Ours use letters and underscores only. |
| After `npm run seed`, the app still thinks it's signed in | It has tokens for users that no longer exist. The next request fails refresh and signs you out. Expected. |
| "Network error" only on the sign-in screen | `EXPO_PUBLIC_API_URL` or the server address is wrong. Test it in your phone's browser. |
| Tokens work in curl but not in the app | Compare the base URL. The Axios request interceptor only adds the header after `accessToken` is in the store. |

---

## 31. Self-check questions and answers

**Questions**

1. What is the difference between authentication and authorization, and which status codes go with each?
2. Why do we hash passwords with a slow algorithm, and why a unique salt?
3. Why does the login code verify against a dummy hash when the email doesn't exist?
4. Is a JWT encrypted? What does the signature protect?
5. Why is the access token short-lived?
6. Why do we need a refresh token, and why is it stored hashed on the server?
7. What is refresh token rotation, and what does reuse detection do?
8. Why must refresh calls from the app be single-flight?
9. Where should tokens be stored on the phone, and where not?
10. Why is hiding the Delete button not enough?
11. Why does `/auth/refresh` use a second Axios instance?
12. Why do we answer "Invalid email or password" for both cases?

**Answers**

1. Authentication is proving who you are (401 when missing or invalid). Authorization is what you're allowed to do once identified (403 when forbidden).
2. A slow, memory-hungry hash makes mass guessing of stolen hashes very expensive. A unique salt makes identical passwords produce different hashes and defeats precomputed tables.
3. So that "unknown email" and "wrong password" take about the same time, otherwise timing reveals which emails have accounts.
4. No. It's only signed, so anyone can read the payload. The signature proves the token wasn't altered and was made with the server's secret.
5. The server can't revoke a JWT, so a stolen one is only useful for a few minutes.
6. It lets users stay signed in for weeks while the access token stays short-lived. It's hashed so a database leak doesn't hand out working tokens.
7. Each refresh token works once and is replaced by a new one. If an already-used token appears again, the server assumes theft and revokes the whole token family.
8. Parallel refreshes would reuse the same one-time refresh token, which looks like theft, and the user would be signed out.
9. In SecureStore (Keychain or Keystore). Not in AsyncStorage, which is plain text.
10. Anyone can send requests directly to your API. The server must enforce every rule.
11. If the refresh call used the instance with interceptors, a failing refresh would trigger another refresh, in an endless loop.
12. A different message for each would tell attackers which emails are registered.

---

## 32. Checklist and Git

- [ ] Module 8 committed before starting
- [ ] `JWT_ACCESS_SECRET` is long, random, in `.env`, and **not** in Git
- [ ] Register, login, refresh, logout and me all behave as in the test table
- [ ] No response ever contains `passwordHash`
- [ ] Protected routes return 401 without a token and 403 for someone else's post
- [ ] Refresh rotation and reuse detection tested (Part 20.4)
- [ ] I decoded a JWT and saw its payload in plain text
- [ ] The app signs in, signs up, and stays signed in after a restart
- [ ] Silent refresh works (tested with a 20-second access token)
- [ ] A failed refresh sends me to Sign in automatically
- [ ] Only the owner or an admin sees the Delete button, and the server rejects everyone else
- [ ] I set `ACCESS_TOKEN_TTL` back to `15m`
- [ ] I can explain access vs refresh tokens, rotation, and single-flight refresh
- [ ] Committed and pushed to GitHub

### Git

From the repo root:

```bash
git status
```

Check that `.env`, `.env.local`, `node_modules` and `uploads` are **not** listed. Then:

```bash
git add .
git commit -m "module-09: auth with argon2, jwt, refresh rotation, protected routes, app sign-in"
git tag module-09-complete
git push
git push --tags
```

**Next:** Module 10 (`module-10.md`): capstone projects. You plan and build full apps from scratch in `projects/`, reusing everything you've learned. Then Module 11: shipping.
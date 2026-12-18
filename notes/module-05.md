# Module 5: State and Data

**Save this file as:** `notes/module-05.md`
**What changes in your project:** the Home tab, post detail screen and "new post" modal from Module 4 become real data-driven screens. Sign-in state moves from Context to a Zustand store backed by SecureStore.

**Before you start:** finish Module 4 and commit it. This module replaces several Module 4 files.

**Versions (checked December 2026):** TanStack Query is on **v5** (`@tanstack/react-query`). The code below uses the v5 API (`isPending`, `initialPageParam`, the object form of `useQuery`). If you read older tutorials that say `isLoading`, `cacheTime` or `useQuery(key, fn)`, that is v4 and it differs.

**What you will learn:** `fetch` and Axios, why you may use both Axios **and** TanStack Query, TanStack Query (queries, infinite queries, mutations, cache), React Context in depth, Zustand, Redux Toolkit, AsyncStorage and SecureStore.

**What you will build:**

- an Axios client with an auth interceptor,
- an infinite-scrolling Home feed from a real public API with TanStack Query,
- a post detail screen with comments,
- a create-post modal that updates the cache,
- a persisted favorites feature with Zustand,
- the same favorites feature with Redux Toolkit, to compare,
- token storage with SecureStore and a splash screen that waits for it,
- a side-by-side `fetch` vs Axios demo.

## Contents

1. Two kinds of state
2. `fetch`
3. Axios
4. `fetch` vs Axios, and Axios with TanStack Query
5. TanStack Query
6. React Context in depth
7. Zustand
8. Redux Toolkit
9. Which tool for which job
10. Device storage: AsyncStorage and SecureStore
11. The API we use
12. Build 1: install and set up
13. Build 2: token storage and auth store (Zustand + SecureStore)
14. Build 3: Axios client and API functions
15. Build 4: query client
16. Build 5: root layout
17. Build 6: sign-in and profile update
18. Build 7: favorites store (Zustand + persist)
19. Build 8: PostRow component
20. Build 9: Home feed (infinite query)
21. Build 10: post detail (queries)
22. Build 11: create post modal (mutation)
23. Build 12: `fetch` vs Axios demo
24. Build 13: favorites with Redux Toolkit
25. Build 14: update the practice hub
26. Test script
27. Challenges
28. Common errors
29. Self-check questions and answers
30. Checklist and Git

---

## 1. Two kinds of state

Most confusion about "state management" disappears when you separate two things.

| | **Server state** | **Client state** |
|---|---|---|
| What | data that lives on a server: posts, users, comments | data that only exists in the app: theme, favorites, signed-in token, a draft |
| Who owns it | the server (you only have a copy) | the app |
| Problems | loading, errors, caching, staleness, refetching, paging | sharing between screens, saving to the phone |
| Tool | **TanStack Query** (or RTK Query) | **Zustand**, **Redux Toolkit**, Context |

A copy of server data goes stale. TanStack Query is built for that. Putting API data in Zustand or Redux means you must write all the loading, error and cache code yourself.

**Rule of thumb:** data from an API → TanStack Query. Everything else shared between screens → Zustand (or Redux Toolkit). A value that rarely changes → Context.

---

## 2. `fetch`

`fetch` is built into React Native. No install.

```ts
async function getPost() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts/1");
  if (!res.ok) {
    throw new Error(`HTTP ${res.status}`);
  }
  return res.json();
}
```

**Three things to remember:**

1. **`fetch` doesn't throw on 404 or 500.** It only throws when the network fails. You must check `res.ok` yourself. Forgetting this is the most common `fetch` bug.
2. Reading the body is a second async step: `await res.json()`.
3. Sending data takes more typing:

```ts
const res = await fetch(url, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ title: "Hi" }),
});
```

There is no built-in timeout and no interceptors. You can cancel a request with `AbortController`.

---

## 3. Axios

Axios is a library that wraps HTTP requests with a nicer API.

```bash
npm install axios
```

### Basic use

```ts
import axios from "axios";

const { data } = await axios.get<Post>("https://jsonplaceholder.typicode.com/posts/1");
```

- The result is an object with `data`, `status`, `headers`. You usually destructure `data`.
- JSON is parsed for you.
- **It throws on any non-2xx status**, so `try/catch` just works.
- Query parameters: `axios.get(url, { params: { _page: 1, _limit: 10 } })`.
- POST: `axios.post(url, { title: "Hi" })`. JSON headers and `JSON.stringify` are automatic.
- The generic `get<Post>` tells TypeScript what `data` looks like.

### An instance

Create one configured client and reuse it:

```ts
export const api = axios.create({
  baseURL: "https://jsonplaceholder.typicode.com",
  timeout: 10000,
});

api.get("/posts/1");   // the base URL is added for you
```

### Interceptors

Interceptors are functions that run on **every** request or response.

```ts
// before every request: add the token
api.interceptors.request.use((config) => {
  config.headers.Authorization = `Bearer ${token}`;
  return config;
});

// after every response: handle errors in one place
api.interceptors.response.use(
  (response) => response,
  (error) => Promise.reject(error)
);
```

This is the main reason people use Axios. In Module 9 the same interceptor attaches the real JWT and handles expired tokens.

### Errors

```ts
try {
  await api.get("/posts/9999");
} catch (error) {
  if (axios.isAxiosError(error)) {
    error.response?.status;   // 404 (undefined if there was no response at all)
    error.message;
  }
}
```

If `error.response` exists, the server answered with an error. If it doesn't, the request never got an answer (offline, timeout, DNS).

### Cancelling

Pass `signal` in the config: `api.get(url, { signal })`. TanStack Query gives you a `signal` and cancels for you.

---

## 4. `fetch` vs Axios, and Axios with TanStack Query

| | `fetch` | Axios |
|---|---|---|
| Install | none | `npm install axios` |
| Throws on 404/500 | no, check `res.ok` | yes |
| JSON parsing | manual `res.json()` | automatic |
| JSON body | manual `JSON.stringify` and header | automatic |
| Timeout | manual | `timeout: 10000` |
| Interceptors | no | yes |
| Query params | build the URL yourself | `params: {}` |

### Do you need Axios if you use TanStack Query?

**No. They do different jobs and work together.**

- **Axios (or `fetch`)** sends the HTTP request.
- **TanStack Query** manages what comes back: caching, loading and error states, refetching, paging.

TanStack Query doesn't send requests. You give it **any function that returns a Promise** (the `queryFn`), and that function can use `fetch` or Axios.

```ts
useQuery({
  queryKey: ["post", 1],
  queryFn: () => api.get("/posts/1").then((res) => res.data),   // Axios inside
});
```

**My recommendation for this course:** Axios inside TanStack Query, because of interceptors (tokens, error handling) and tidy errors. Plain `fetch` works the same way. Build 12 lets you compare them side by side.

---

## 5. TanStack Query

```bash
npm install @tanstack/react-query
```

### 5.1 What it does for you

Without it, every screen needs `useState` for data, loading and error, a `useEffect` to fetch, and cleanup. TanStack Query replaces all of that, and adds:

- a **cache** shared by all screens, so a post you already loaded opens instantly,
- background refetching to keep data fresh,
- request deduplication (two components asking for the same data make one request),
- retries,
- paging helpers,
- mutations (POST/PUT/DELETE) with cache updates.

### 5.2 Setup

One `QueryClient` for the whole app, provided at the root:

```tsx
const queryClient = new QueryClient();

<QueryClientProvider client={queryClient}>
  {/* app */}
</QueryClientProvider>
```

### 5.3 `useQuery`

```tsx
const { data, isPending, isError, error, refetch } = useQuery({
  queryKey: ["post", postId],
  queryFn: () => getPost(postId),
});
```

- **`queryKey`** identifies the data. It's an array. Same key = same cache entry. Include every variable the query depends on (`postId`), so changing it fetches a new entry.
- **`queryFn`** loads the data. It must return a Promise, and it must **throw** on error (Axios does).

### 5.4 The status flags

| Flag | Meaning |
|---|---|
| `isPending` | no data yet (first load) |
| `isError` | the request failed and there's no data |
| `isSuccess` | data is here |
| `isFetching` | a request is running right now (first load **or** background) |
| `isRefetching` | a background refetch while you already have data |

**Use `isPending` for the first-load spinner.** In v5 `isLoading` means `isPending && isFetching`, which differs in edge cases like disabled queries.

### 5.5 Fresh vs stale, and the cache

- **`staleTime`**: how long data counts as *fresh*. While fresh, TanStack Query serves the cache and makes **no** request. Default is 0 (always stale).
- **`gcTime`** (called `cacheTime` in v4): how long **unused** data stays in memory before being removed. Default 5 minutes.
- When stale data is shown, TanStack Query refetches in the background and updates the screen when new data arrives.

### 5.6 `enabled`: dependent queries

```tsx
useQuery({
  queryKey: ["comments", postId],
  queryFn: () => getComments(postId),
  enabled: postQuery.isSuccess,   // wait for the post first
});
```

### 5.7 Mutations: `useMutation`

A mutation changes data on the server.

```tsx
const mutation = useMutation({
  mutationFn: createPost,
  onSuccess: (created) => { /* update the cache */ },
});

mutation.mutate({ title: "Hi", body: "..." });
// mutation.isPending, mutation.isError, mutation.error
```

After a mutation you have two ways to keep the screen right:

1. **Invalidate:** `queryClient.invalidateQueries({ queryKey: ["posts"] })` marks it stale and refetches. Simple and always correct with a real server.
2. **Update the cache directly:** `queryClient.setQueryData(key, updater)`. Instant, no extra request. We use this because our practice API is fake and doesn't save anything.

### 5.8 Infinite queries

`useInfiniteQuery` is built for "load more". It's the proper version of the paging code from Module 3:

```tsx
useInfiniteQuery({
  queryKey: ["posts"],
  queryFn: ({ pageParam }) => getPosts(pageParam),
  initialPageParam: 1,
  getNextPageParam: (lastPage, allPages) =>
    lastPage.length >= PAGE_SIZE ? allPages.length + 1 : undefined,
});
```

- `initialPageParam` is the first page number.
- `getNextPageParam` returns the next page, or `undefined` when there are no more.
- `data.pages` is an array of pages. `data.pages.flat()` gives one list.
- `fetchNextPage`, `hasNextPage`, `isFetchingNextPage` replace all the flags you wrote by hand in Module 3.
- `refetch()` **re-fetches every page loaded so far**.

### 5.9 React Native specifics

- On the web, queries refetch when the browser tab regains focus. On a phone there are no tabs, so we tell TanStack Query that "focus" means the **app coming back to the foreground**, using `AppState` (Build 5).
- Optionally, you can tell it when the phone is offline with the NetInfo library. We skip that for now.

---

## 6. React Context in depth

You built `AuthContext` in Module 4. Here is the full picture.

```tsx
type Theme = "light" | "dark";
type ThemeContextValue = { theme: Theme; toggle: () => void };

const ThemeContext = createContext<ThemeContextValue | null>(null);

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<Theme>("light");
  const toggle = () => setTheme((t) => (t === "light" ? "dark" : "light"));
  return (
    <ThemeContext.Provider value={{ theme, toggle }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error("useTheme must be used inside ThemeProvider");
  return ctx;
}
```

**Good for:** values that change rarely and are needed in many places (theme, language, current user).

**The catch:** when the context value changes, **every component that reads it re-renders**. If the value changes often, that hurts performance. You also can't read a part of it: a component that only needs `theme` still re-renders when anything in the value changes.

**What Zustand fixes:** components subscribe to only the piece they pick (a *selector*), so only those redraw. That's why we moved auth to Zustand.

---

## 7. Zustand

```bash
npm install zustand
```

A **store** is a hook you create once and use anywhere. No provider.

```ts
import { create } from "zustand";

type CounterState = {
  count: number;
  increment: () => void;
  reset: () => void;
};

export const useCounterStore = create<CounterState>()((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  reset: () => set({ count: 0 }),
}));
```

- `create<CounterState>()(...)` — the extra `()` is how you get TypeScript to work.
- `set` merges the object you give it into the state. With a function (`set((state) => ...)`) you can read the old state.
- State and actions live **together** in one object.

### Using it

```tsx
const count = useCounterStore((state) => state.count);   // subscribe to one value
const increment = useCounterStore((state) => state.increment);
```

**Always use a selector** (the `(state) => ...` function). Then the component only redraws when **that** value changes. This is the big difference from Context.

**Selector warning (Zustand v5):** if a selector returns a **new object or array every time**, like `(s) => ({ a: s.a, b: s.b })`, React can loop forever. Select single values, or wrap with `useShallow`.

### Outside React

```ts
useCounterStore.getState().count;           // read now, no hook
useCounterStore.getState().increment();     // call an action
```

We use this in the Axios interceptor, which isn't a component.

### Persisting to the phone

The `persist` middleware saves state to storage and restores it on start:

```ts
import { createJSONStorage, persist } from "zustand/middleware";
import AsyncStorage from "@react-native-async-storage/async-storage";

export const useStore = create<State>()(
  persist(
    (set) => ({ /* state and actions */ }),
    { name: "favorites", storage: createJSONStorage(() => AsyncStorage) }
  )
);
```

`name` is the storage key. Restoring is asynchronous, so for a split second after launch the store holds its default values.

---

## 8. Redux Toolkit

```bash
npm install @reduxjs/toolkit react-redux
```

Redux Toolkit (RTK) is the official, modern way to use Redux. It does the same job as Zustand with more structure and more files. It's very common in company codebases, which is why we learn it.

### Vocabulary

| Word | Meaning |
|---|---|
| **Store** | the one object holding all state |
| **Slice** | one piece of the state with its reducers |
| **Reducer** | a function that says how state changes for an action |
| **Action** | a description of "what happened", like `favorites/toggle` |
| **Dispatch** | sending an action to the store |
| **Selector** | a function that reads part of the state |
| **Provider** | a component that gives the store to your app |

### A slice

```ts
const favoritesSlice = createSlice({
  name: "favorites",
  initialState: { ids: [] as number[] },
  reducers: {
    toggle(state, action: PayloadAction<number>) {
      const index = state.ids.indexOf(action.payload);
      if (index === -1) state.ids.push(action.payload);
      else state.ids.splice(index, 1);
    },
  },
});
```

Inside a reducer you can **write code that looks like mutation** (`state.ids.push(...)`). That's safe here only, because RTK uses a library called Immer behind the scenes to turn it into a proper copy. Outside reducers, never mutate.

### Flow

1. A component calls `dispatch(toggle(5))`.
2. Redux runs the reducer with the current state and that action.
3. The new state is saved, and components using a changed selector redraw.

### Other RTK tools (just know they exist)

- **`createAsyncThunk`**: run async code (API calls) and dispatch the results.
- **RTK Query**: a data-fetching and caching tool inside RTK. It does the job of TanStack Query. If a project uses Redux, you may meet it. We use TanStack Query.
- **redux-persist**: saves a Redux store to storage. (Zustand's `persist` is built in.)

---

## 9. Which tool for which job

| Need | Use |
|---|---|
| Data from an API | **TanStack Query** |
| A form's input values | `useState` in the component |
| State used by one screen only | `useState` |
| Rarely changing value for the whole app (theme, language) | **Context** |
| Shared state that changes often (favorites, cart, auth token, filters) | **Zustand** |
| Large team, strict structure, existing Redux codebase | **Redux Toolkit** |
| Saved on the phone | AsyncStorage (via Zustand `persist` or directly) |
| Secrets (tokens) | **SecureStore** |

**Don't use two global state tools for the same data.** In this course: TanStack Query for server data, Zustand for client data. Redux Toolkit is a comparison exercise.

---

## 10. Device storage: AsyncStorage and SecureStore

```bash
npx expo install @react-native-async-storage/async-storage expo-secure-store
```

| | **AsyncStorage** | **SecureStore** |
|---|---|---|
| Stores | strings (use `JSON.stringify` for objects) | strings |
| Encrypted | **no** | **yes** (iOS Keychain, Android Keystore) |
| Good for | settings, favorites, cached data, onboarding flags | tokens, secrets |
| Size | larger data is fine | keep values small |
| Key rules | any string | letters, digits, `.`, `-`, `_` only |

### AsyncStorage

```ts
import AsyncStorage from "@react-native-async-storage/async-storage";

await AsyncStorage.setItem("theme", "dark");
const theme = await AsyncStorage.getItem("theme");     // string | null
await AsyncStorage.removeItem("theme");

await AsyncStorage.setItem("user", JSON.stringify({ name: "Ali" }));
const user = JSON.parse((await AsyncStorage.getItem("user")) ?? "null");
```

### SecureStore

```ts
import * as SecureStore from "expo-secure-store";

await SecureStore.setItemAsync("auth_token", token);
const token = await SecureStore.getItemAsync("auth_token");     // string | null
await SecureStore.deleteItemAsync("auth_token");
```

**Never store a password.** Store the **token** the server gives you after login.

---

## 11. The API we use

We use **JSONPlaceholder**, a free public practice API: `https://jsonplaceholder.typicode.com`.

| Request | Returns |
|---|---|
| `GET /posts?_page=1&_limit=10` | 10 posts (page 1 of 10) |
| `GET /posts/3` | one post |
| `GET /posts/3/comments` | comments of post 3 |
| `POST /posts` | echoes what you sent, with a fake id |

A post looks like `{ userId, id, title, body }`.

**It's a fake server.** `POST` returns a result but **doesn't save anything**, so a new post never shows up in later `GET`s. That's why we update the cache ourselves. In Modules 8–9 you build a real server that does save.

It's a free public service. If it is down or slow, tell me and we'll switch to another.

---

## 12. Build 1: install and set up

In `practice/mobile`:

```bash
npm install axios @tanstack/react-query zustand @reduxjs/toolkit react-redux
npx expo install expo-secure-store @react-native-async-storage/async-storage
```

Then stop the server and start it again with a clean cache:

```bash
npx expo start --clear
```

Create the folders:

```bash
mkdir -p lib lessons/module-05/redux
```

Delete the Module 4 Context file. We replace it with a store:

```bash
rm lib/auth.tsx
```

(Don't worry about errors from files that still import it. We update every one of them below.)

---

## 13. Build 2: token storage and auth store (Zustand + SecureStore)

**File:** `lib/authStore.ts`

```ts
import { create } from "zustand";
import * as SecureStore from "expo-secure-store";

const TOKEN_KEY = "auth_token";

type AuthState = {
  token: string | null;
  ready: boolean;
  restore: () => Promise<void>;
  signIn: (token: string) => Promise<void>;
  signOut: () => Promise<void>;
};

export const useAuthStore = create<AuthState>()((set) => ({
  token: null,
  ready: false,

  restore: async () => {
    try {
      const token = await SecureStore.getItemAsync(TOKEN_KEY);
      set({ token, ready: true });
    } catch {
      set({ token: null, ready: true });
    }
  },

  signIn: async (token) => {
    await SecureStore.setItemAsync(TOKEN_KEY, token);
    set({ token });
  },

  signOut: async () => {
    await SecureStore.deleteItemAsync(TOKEN_KEY);
    set({ token: null });
  },
}));
```

**Explanation**

- `token` is the current token, or `null` when signed out.
- `ready` becomes `true` after the app has **tried** to read the saved token at startup. The layout waits for it, so a signed-in user doesn't flash the sign-in screen.
- `restore` reads the token from SecureStore. If reading fails, we treat it as signed out, but still set `ready: true`, so the app never hangs on the splash screen.
- `signIn` saves the token to SecureStore **first**, then updates the store. If saving fails, the store isn't changed.
- `signOut` deletes the token, then clears the store.
- The token survives closing and reopening the app, because it's on the device in secure storage.

---

## 14. Build 3: Axios client and API functions

**File:** `lib/types.ts`

```ts
export type ApiPost = {
  userId: number;
  id: number;
  title: string;
  body: string;
};

export type ApiComment = {
  postId: number;
  id: number;
  name: string;
  email: string;
  body: string;
};

export type NewPostInput = {
  title: string;
  body: string;
  userId: number;
};
```

**File:** `lib/api.ts`

```ts
import axios from "axios";
import { useAuthStore } from "./authStore";

export class ApiError extends Error {
  status?: number;

  constructor(message: string, status?: number) {
    super(message);
    this.name = "ApiError";
    this.status = status;
  }
}

export const api = axios.create({
  baseURL: "https://jsonplaceholder.typicode.com",
  timeout: 10000,
});

api.interceptors.request.use((config) => {
  const token = useAuthStore.getState().token;
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (axios.isAxiosError(error)) {
      if (error.response) {
        return Promise.reject(
          new ApiError(
            `Server error (${error.response.status})`,
            error.response.status
          )
        );
      }
      return Promise.reject(
        new ApiError("Network error. Check your connection.")
      );
    }
    return Promise.reject(error);
  }
);
```

**Explanation**

- `ApiError` is our own error type with an optional `status`. Screens can check `error.status === 404` without knowing about Axios.
- `axios.create({ baseURL, timeout })` is the shared client. Every request waits at most 10 seconds.
- **Request interceptor:** reads the token with `useAuthStore.getState()` (no hook, because this isn't a component) and adds an `Authorization: Bearer ...` header on every request. JSONPlaceholder ignores it, but your own server in Module 9 will use it.
- **Response interceptor:** the first function passes good responses through. The second handles errors. `error.response` exists when the server answered with an error status. If it doesn't exist, there was no answer at all (offline or timeout). Either way we throw one tidy `ApiError`.
- Handling a `401` (expired token) here, in one place, is a challenge at the end.

**File:** `lib/postsApi.ts`

```ts
import { api } from "./api";
import { ApiComment, ApiPost, NewPostInput } from "./types";

export const PAGE_SIZE = 10;

export async function getPosts(page: number, signal?: AbortSignal) {
  const { data } = await api.get<ApiPost[]>("/posts", {
    params: { _page: page, _limit: PAGE_SIZE },
    signal,
  });
  return data;
}

export async function getPost(id: number, signal?: AbortSignal) {
  const { data } = await api.get<ApiPost>(`/posts/${id}`, { signal });
  return data;
}

export async function getComments(postId: number, signal?: AbortSignal) {
  const { data } = await api.get<ApiComment[]>(`/posts/${postId}/comments`, {
    signal,
  });
  return data;
}

export async function createPost(input: NewPostInput): Promise<ApiPost> {
  const { data } = await api.post<ApiPost>("/posts", input);
  // The fake server always answers with id 101, so we make our own id.
  return { ...data, id: Date.now() };
}
```

**Explanation**

- All server calls live in **one file**, away from the screens. Screens never see URLs or Axios. In Module 9, only this file changes when we switch to your own server.
- Each `get` has a generic (`get<ApiPost[]>`), so `data` is typed.
- `params` becomes `?_page=1&_limit=10` in the URL.
- `signal` is optional. TanStack Query passes one in so a request is cancelled if the screen is closed.
- `createPost` replaces the server's repeated id (`101`) with `Date.now()`, so two new posts never share a key in the list.

---

## 15. Build 4: query client

**File:** `lib/queryClient.ts`

```ts
import { QueryClient } from "@tanstack/react-query";
import { ApiError } from "./api";

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000,
      retry: (failureCount, error) => {
        if (error instanceof ApiError && error.status && error.status < 500) {
          return false;
        }
        return failureCount < 2;
      },
    },
  },
});
```

**Explanation**

- It's created **once**, outside any component, in its own file, so other files (like sign-out) can import it.
- `staleTime: 5 * 60 * 1000` is 5 minutes in milliseconds. Data counts as fresh for 5 minutes, so reopening a screen doesn't refetch.
- `retry` decides whether to try again after a failure. We **don't retry client errors** (status below 500, like 404): asking again won't help. For network or server errors we retry up to 2 times.

---

## 16. Build 5: root layout

**File:** `app/_layout.tsx` (replace the whole file)

```tsx
import "../global.css";
import { useEffect } from "react";
import { AppState, AppStateStatus, Platform, useColorScheme } from "react-native";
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
  const token = useAuthStore((state) => state.token);
  const ready = useAuthStore((state) => state.ready);
  const restore = useAuthStore((state) => state.restore);
  const isDark = useColorScheme() === "dark";

  useEffect(() => {
    restore();
  }, [restore]);

  useEffect(() => {
    if (ready) {
      SplashScreen.hideAsync();
    }
  }, [ready]);

  if (!ready) {
    return null;
  }

  const signedIn = token !== null;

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

**Explanation**

- `SplashScreen.preventAutoHideAsync()` at module level keeps the splash screen visible until we say so.
- `onAppStateChange` tells TanStack Query when the app is in the foreground. When you return to the app, stale queries refetch. This is the React Native replacement for "browser tab focus".
- `RootLayout` registers the AppState listener in an effect and **removes** it in the cleanup, then wraps the app in `QueryClientProvider`.
- `RootNavigator` selects single values from the store (`token`, `ready`, `restore`): it only redraws when those change.
- The first effect calls `restore()` once to read the saved token.
- The second effect hides the splash screen when `ready` becomes `true`.
- `if (!ready) return null;` renders nothing until the token check finishes, with the splash screen still covering the screen.
- `signedIn = token !== null` feeds the same two guards as Module 4.

---

## 17. Build 6: sign-in and profile update

**File:** `app/sign-in.tsx` (replace)

```tsx
import { useState } from "react";
import { Text, View } from "react-native";
import { router } from "expo-router";
import { SafeAreaView } from "react-native-safe-area-context";
import AppButton from "../components/AppButton";
import { useAuthStore } from "../lib/authStore";

export default function SignIn() {
  const signIn = useAuthStore((state) => state.signIn);
  const [busy, setBusy] = useState(false);

  async function handleSignIn() {
    setBusy(true);
    try {
      await signIn("demo-token-123");
      router.replace("/");
    } finally {
      setBusy(false);
    }
  }

  return (
    <SafeAreaView className="flex-1 bg-white dark:bg-black">
      <View className="flex-1 justify-center gap-4 px-6">
        <Text className="text-4xl font-bold text-black dark:text-white">
          Mini Social
        </Text>
        <Text className="mb-4 text-gray-500 dark:text-gray-400">
          Sign-in is still fake, but the token is now saved securely on your
          phone. Close the app and reopen it.
        </Text>
        <AppButton
          title={busy ? "Signing in..." : "Sign in"}
          onPress={handleSignIn}
          disabled={busy}
        />
      </View>
    </SafeAreaView>
  );
}
```

**Explanation**

- `signIn` is now async (it writes to SecureStore), so the handler is `async` and we `await` it before navigating.
- `busy` disables the button while saving, so it can't be double-tapped.
- `finally` always turns `busy` off.

**File:** `app/(tabs)/profile.tsx` (replace)

```tsx
import { Text, View } from "react-native";
import { router } from "expo-router";
import AppButton from "../../components/AppButton";
import { useAuthStore } from "../../lib/authStore";
import { useFavoritesStore } from "../../lib/favoritesStore";
import { queryClient } from "../../lib/queryClient";

export default function ProfileScreen() {
  const signOut = useAuthStore((state) => state.signOut);
  const favoritesCount = useFavoritesStore((state) => state.ids.length);
  const clearFavorites = useFavoritesStore((state) => state.clear);

  async function handleSignOut() {
    await signOut();
    queryClient.clear();
  }

  return (
    <View className="flex-1 gap-4 p-4">
      <Text className="text-2xl font-bold text-black dark:text-white">
        Alomgir Hossain
      </Text>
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

- `queryClient.clear()` after sign-out **empties the cache**. Without it, the next person to sign in on this phone could briefly see the previous user's cached data. This is a real security habit.
- The favorites count comes straight from the store (next build). The screen redraws whenever the count changes, and only then.

---

## 18. Build 7: favorites store (Zustand + persist)

**File:** `lib/favoritesStore.ts`

```ts
import { create } from "zustand";
import { createJSONStorage, persist } from "zustand/middleware";
import AsyncStorage from "@react-native-async-storage/async-storage";

type FavoritesState = {
  ids: number[];
  toggle: (id: number) => void;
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
      name: "favorites",
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

**Explanation**

- State is a list of favorite post ids. `toggle` adds the id if missing, removes it if present. It creates a **new array** each time, the same rule as Module 2.
- `persist(..., { name, storage })` saves the state to AsyncStorage under the key `"favorites"` after every change, and loads it at startup. Favorites survive closing the app.
- `createJSONStorage(() => AsyncStorage)` tells Zustand how to turn state into a string and back.

---

## 19. Build 8: PostRow component

**File:** `components/PostRow.tsx`

```tsx
import { memo } from "react";
import { Pressable, Text, View } from "react-native";
import { Link } from "expo-router";
import { Image } from "expo-image";
import { Ionicons } from "@expo/vector-icons";
import { useFavoritesStore } from "../lib/favoritesStore";
import { ApiPost } from "../lib/types";

type PostRowProps = {
  post: ApiPost;
};

function PostRowBase({ post }: PostRowProps) {
  const isFavorite = useFavoritesStore((state) => state.ids.includes(post.id));
  const toggle = useFavoritesStore((state) => state.toggle);

  return (
    <Link
      href={{ pathname: "/post/[id]", params: { id: String(post.id) } }}
      asChild
    >
      <Pressable className="flex-row items-center gap-3 border-b border-gray-200 bg-white p-4 active:bg-gray-100 dark:border-neutral-800 dark:bg-neutral-900 dark:active:bg-neutral-800">
        <Image
          source={{ uri: `https://picsum.photos/seed/user${post.userId}/100` }}
          style={{ width: 48, height: 48, borderRadius: 24 }}
          contentFit="cover"
        />
        <View className="flex-1">
          <Text
            numberOfLines={1}
            className="font-semibold text-black dark:text-white"
          >
            {post.title}
          </Text>
          <Text
            numberOfLines={2}
            className="text-gray-500 dark:text-gray-400"
          >
            {post.body}
          </Text>
        </View>
        <Pressable onPress={() => toggle(post.id)} hitSlop={10}>
          <Ionicons
            name={isFavorite ? "heart" : "heart-outline"}
            size={24}
            color={isFavorite ? "#ef4444" : "#9ca3af"}
          />
        </Pressable>
      </Pressable>
    </Link>
  );
}

export default memo(PostRowBase);
```

**Explanation**

- Each row **selects only its own answer** from the store: `state.ids.includes(post.id)` returns a boolean. When you favorite post 5, only the row for post 5 changes its selected value, so only that row redraws. This is the selector benefit from Part 7.
- `toggle` is a stable function from the store, so it never causes extra redraws.
- The heart is a `Pressable` **inside** the row's `Pressable`. Tapping the heart toggles the favorite and doesn't open the post. Tapping anywhere else opens the post.
- `memo` (Module 3) skips redraws when `post` hasn't changed.
- Avatars use the post's `userId` as a seed, so each user always gets the same picture.

---

## 20. Build 9: Home feed (infinite query)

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
import { PAGE_SIZE, getPosts } from "../../lib/postsApi";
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
    queryFn: ({ pageParam, signal }) => getPosts(pageParam, signal),
    initialPageParam: 1,
    getNextPageParam: (lastPage, allPages) =>
      lastPage.length >= PAGE_SIZE ? allPages.length + 1 : undefined,
  });

  const posts = data?.pages.flat() ?? [];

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
      keyExtractor={(item) => String(item.id)}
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

**Explanation**

*Compare with Module 3's `PostFeed`.* There you wrote about 80 lines of state and `try/catch/finally`. Here one hook does it.

- `queryKey: ["posts"]` names this data in the cache.
- `queryFn: ({ pageParam, signal }) => getPosts(pageParam, signal)` loads one page. `pageParam` is the page number TanStack Query wants. `signal` lets it cancel.
- `initialPageParam: 1` starts at page 1.
- `getNextPageParam`: if the last page was full (10 items or more), the next page is `allPages.length + 1`. If not, return `undefined` and there are no more pages. We use `>=` rather than `===` because Build 11 adds a post to page 1, making it 11 items.
- `data?.pages.flat() ?? []` joins all pages into one array. `flat()` turns `[[...10], [...10]]` into one list of 20. `?? []` handles "no data yet".
- `isPending`: the first-load spinner.
- `isError && posts.length === 0`: the first load failed, so show an error with a retry button. `error.message` is the `ApiError` message from our interceptor.
- The footer is a three-way choice again: loading more, load-more failed, or the end of the list.
- `refreshing` and `onRefresh` give pull to refresh. `isRefetching && !isFetchingNextPage` stops the pull-down spinner from also showing when scrolling loads the next page.
- `onEndReached` has the guards from Module 3, but the flags now come free from the hook.
- `renderItem` is wrapped in `useCallback` and `PostRow` is memoized (Module 3).

**Try:** scroll to the bottom (100 posts, 10 pages). Pull to refresh. Turn on airplane mode and scroll, then turn it off and tap "Try again". Open the detail screen and go back: the list doesn't reload (it's cached and fresh).

---

## 21. Build 10: post detail (queries)

**File:** `app/post/[id].tsx` (replace the whole file)

```tsx
import {
  ActivityIndicator,
  Pressable,
  ScrollView,
  Text,
  View,
  useColorScheme,
} from "react-native";
import { Stack, router, useLocalSearchParams } from "expo-router";
import { Image } from "expo-image";
import { Ionicons } from "@expo/vector-icons";
import { useQuery } from "@tanstack/react-query";
import AppButton from "../../components/AppButton";
import { ApiError } from "../../lib/api";
import { useFavoritesStore } from "../../lib/favoritesStore";
import { getComments, getPost } from "../../lib/postsApi";

export default function PostDetail() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const isDark = useColorScheme() === "dark";

  const postId = Number(id);
  const validId = Number.isInteger(postId) && postId > 0;

  const postQuery = useQuery({
    queryKey: ["post", postId],
    queryFn: ({ signal }) => getPost(postId, signal),
    enabled: validId,
  });

  const commentsQuery = useQuery({
    queryKey: ["comments", postId],
    queryFn: ({ signal }) => getComments(postId, signal),
    enabled: postQuery.isSuccess,
  });

  const isFavorite = useFavoritesStore((state) => state.ids.includes(postId));
  const toggleFavorite = useFavoritesStore((state) => state.toggle);

  const notFound =
    !validId ||
    (postQuery.error instanceof ApiError && postQuery.error.status === 404);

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
    <ScrollView contentContainerClassName="gap-4 p-4">
      <Stack.Screen
        options={{
          title: `Post ${post.id}`,
          headerRight: () => (
            <Pressable onPress={() => toggleFavorite(postId)} hitSlop={8}>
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
          source={{ uri: `https://picsum.photos/seed/user${post.userId}/100` }}
          style={{ width: 48, height: 48, borderRadius: 24 }}
          contentFit="cover"
        />
        <Text className="text-gray-500 dark:text-gray-400">
          User {post.userId}
        </Text>
      </View>

      <Text className="text-2xl font-bold text-black dark:text-white">
        {post.title}
      </Text>
      <Text className="text-base text-black dark:text-white">{post.body}</Text>

      <Text className="mt-4 text-xl font-bold text-black dark:text-white">
        Comments
      </Text>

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
      ) : (
        commentsQuery.data.map((comment) => (
          <View
            key={comment.id}
            className="gap-1 rounded-xl bg-white p-3 dark:bg-neutral-900"
          >
            <Text className="font-semibold text-black dark:text-white">
              {comment.email}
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

**Explanation**

- `Number(id)` converts the string param. `validId` rejects `NaN`, decimals and zero.
- **First query:** key `["post", postId]`. `enabled: validId` means "don't even try for a nonsense id". The key includes `postId`, so each post has its own cache entry.
- **Second query (dependent):** key `["comments", postId]`. `enabled: postQuery.isSuccess` makes it wait until the post has loaded.
- `notFound` covers two cases: a bad id, or a **404** from the server. We check `error instanceof ApiError` and `status === 404` thanks to the interceptor. Because our `retry` rule doesn't retry 404s, the message shows quickly.
- The order of the early returns matters: not found → loading → error → success.
- Once past those, `postQuery.data` is a real `ApiPost`, so TypeScript is happy.
- The **heart** is in the header (`headerRight`) and uses the same favorites store as the list. Favorite a post here, go back, and the heart in the list is already filled.
- Comments have their own three states (loading, error with retry, data).
- **Cache in action:** open a post, go back, open it again within 5 minutes. It appears instantly with no spinner, because the data is fresh in the cache.

---

## 22. Build 11: create post modal (mutation)

**File:** `app/new-post.tsx` (replace the whole file)

```tsx
import { useState } from "react";
import { Text, TextInput, View } from "react-native";
import { router } from "expo-router";
import { InfiniteData, useMutation, useQueryClient } from "@tanstack/react-query";
import AppButton from "../components/AppButton";
import { createPost } from "../lib/postsApi";
import { ApiPost } from "../lib/types";

export default function NewPost() {
  const queryClient = useQueryClient();
  const [title, setTitle] = useState("");
  const [body, setBody] = useState("");

  const mutation = useMutation({
    mutationFn: createPost,
    onSuccess: (created) => {
      queryClient.setQueryData<InfiniteData<ApiPost[], number>>(
        ["posts"],
        (old) => {
          if (!old) return old;
          const [first, ...rest] = old.pages;
          return { ...old, pages: [[created, ...first], ...rest] };
        }
      );
      queryClient.setQueryData(["post", created.id], created);
      router.back();
    },
  });

  const canSubmit = title.trim().length > 0 && body.trim().length > 0;

  function submit() {
    mutation.mutate({ title: title.trim(), body: body.trim(), userId: 1 });
  }

  return (
    <View className="flex-1 gap-4 p-4">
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

      <Text className="text-sm text-gray-500 dark:text-gray-400">
        The practice API doesn't save posts. We add yours to the app's cache so
        you can see it. Opening it again after 5 minutes may say "not found".
        Your own server in Module 8 fixes this.
      </Text>
    </View>
  );
}
```

**Explanation**

- `useMutation({ mutationFn: createPost, onSuccess })` wraps our API function. `mutation.mutate(input)` runs it.
- `mutation.isPending` disables the buttons while the request runs, so it can't be sent twice. `mutation.isError` and `mutation.error` show failures.
- In `onSuccess` we receive the created post and **update the cache by hand**:
  - For the list: `setQueryData` with an updater function. `old` is the current infinite-query data (`{ pages, pageParams }`). We take the first page, put the new post at the start, and keep the other pages. A **new object** is returned, never a mutation (Module 2's rule again).
  - For the detail: we also store the post under `["post", created.id]`, so opening it works right away.
  - Then `router.back()` closes the modal and the new post is already at the top of the Home list.
- With a **real server** (Module 9) you'd normally do `queryClient.invalidateQueries({ queryKey: ["posts"] })` and let the list refetch.
- `InfiniteData<ApiPost[], number>` is the type of an infinite query's data: pages of `ApiPost[]`, with a number as the page parameter.

---

## 23. Build 12: `fetch` vs Axios demo

**File:** `lessons/module-05/FetchVsAxios.tsx`

```tsx
import { useState } from "react";
import { ScrollView, Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import axios from "axios";
import AppButton from "../../components/AppButton";

const BASE = "https://jsonplaceholder.typicode.com";

async function fetchWithCheck(path: string) {
  const res = await fetch(`${BASE}${path}`);
  if (!res.ok) {
    throw new Error(`fetch: HTTP ${res.status}`);
  }
  return res.json();
}

async function fetchWithoutCheck(path: string) {
  const res = await fetch(`${BASE}${path}`);
  return res.json();
}

async function axiosGet(path: string) {
  const { data } = await axios.get(`${BASE}${path}`);
  return data;
}

export default function FetchVsAxios() {
  const [output, setOutput] = useState("Tap a button.");
  const [busy, setBusy] = useState(false);

  async function run(label: string, task: () => Promise<unknown>) {
    setBusy(true);
    setOutput(`${label}\n\nLoading...`);
    try {
      const result = await task();
      setOutput(`${label}\n\nSUCCESS (no error thrown)\n\n${JSON.stringify(result).slice(0, 200)}`);
    } catch (error) {
      const message = error instanceof Error ? error.message : String(error);
      setOutput(`${label}\n\nERROR THROWN\n\n${message}`);
    } finally {
      setBusy(false);
    }
  }

  return (
    <SafeAreaView className="flex-1 bg-white dark:bg-black">
      <ScrollView contentContainerClassName="gap-3 p-4">
        <Text className="text-2xl font-bold text-black dark:text-white">
          fetch vs Axios
        </Text>
        <Text className="text-gray-500 dark:text-gray-400">
          Post 9999 doesn't exist, so the server answers 404.
        </Text>

        <AppButton
          title="fetch: /posts/1 (with ok check)"
          onPress={() => run("fetch /posts/1", () => fetchWithCheck("/posts/1"))}
          disabled={busy}
        />
        <AppButton
          title="Axios: /posts/1"
          onPress={() => run("axios /posts/1", () => axiosGet("/posts/1"))}
          disabled={busy}
        />
        <AppButton
          title="fetch: 404 WITHOUT ok check"
          variant="outline"
          onPress={() => run("fetch /posts/9999 (no check)", () => fetchWithoutCheck("/posts/9999"))}
          disabled={busy}
        />
        <AppButton
          title="fetch: 404 with ok check"
          variant="outline"
          onPress={() => run("fetch /posts/9999 (checked)", () => fetchWithCheck("/posts/9999"))}
          disabled={busy}
        />
        <AppButton
          title="Axios: 404"
          variant="outline"
          onPress={() => run("axios /posts/9999", () => axiosGet("/posts/9999"))}
          disabled={busy}
        />

        <View className="rounded-xl bg-gray-100 p-4 dark:bg-neutral-900">
          <Text className="text-black dark:text-white">{output}</Text>
        </View>
      </ScrollView>
    </SafeAreaView>
  );
}
```

**Explanation**

- Three small functions do the same job in different ways: `fetch` with a check, `fetch` without a check, and Axios.
- `run(label, task)` runs any async function, shows loading, then success or error.
- **The key result:** "fetch: 404 WITHOUT ok check" reports **SUCCESS** with an empty `{}`. The request "worked" as far as `fetch` is concerned. This is the bug to avoid. With the check, or with Axios, a 404 throws.
- `Promise<unknown>` means "an async function returning anything".
- Note that this demo calls Axios directly, not through our `api` instance, so no interceptors are involved.

---

## 24. Build 13: favorites with Redux Toolkit

The same "favorites" idea as Build 7, built with Redux Toolkit so you can compare. It is a practice screen and doesn't touch the main app's store.

**File:** `lessons/module-05/redux/favoritesSlice.ts`

```ts
import { PayloadAction, createSlice } from "@reduxjs/toolkit";

type FavoritesState = {
  ids: number[];
};

const initialState: FavoritesState = { ids: [] };

const favoritesSlice = createSlice({
  name: "favorites",
  initialState,
  reducers: {
    toggle(state, action: PayloadAction<number>) {
      const id = action.payload;
      const index = state.ids.indexOf(id);
      if (index === -1) {
        state.ids.push(id);
      } else {
        state.ids.splice(index, 1);
      }
    },
    clear(state) {
      state.ids = [];
    },
  },
});

export const { toggle, clear } = favoritesSlice.actions;
export default favoritesSlice.reducer;
```

**Explanation**

- `createSlice` bundles the slice's name, starting state and reducers.
- `toggle(state, action: PayloadAction<number>)`: `action.payload` is the id. `PayloadAction<number>` types it.
- Inside reducers the code **mutates** (`push`, `splice`, `state.ids = []`), which is allowed only here because of Immer.
- RTK **creates the action creators for you**: `toggle(5)` produces `{ type: "favorites/toggle", payload: 5 }`. We export them.
- `export default favoritesSlice.reducer` is what the store needs.

**File:** `lessons/module-05/redux/store.ts`

```ts
import { configureStore } from "@reduxjs/toolkit";
import favoritesReducer from "./favoritesSlice";

export const store = configureStore({
  reducer: {
    favorites: favoritesReducer,
  },
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

**Explanation**

- `configureStore` builds the store from your reducers. The key (`favorites`) is where this slice's state lives: `state.favorites.ids`.
- The two `type` lines let TypeScript know the shape of the whole state and the dispatch function.

**File:** `lessons/module-05/redux/hooks.ts`

```ts
import { useDispatch, useSelector } from "react-redux";
import type { AppDispatch, RootState } from "./store";

export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppSelector = useSelector.withTypes<RootState>();
```

**Explanation**

- These are the normal `useDispatch` and `useSelector` with your types baked in. Use these two everywhere instead of the plain ones, so `state` is fully typed in selectors.

**File:** `lessons/module-05/ReduxFavorites.tsx`

```tsx
import { FlatList, Pressable, Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { Ionicons } from "@expo/vector-icons";
import { Provider } from "react-redux";
import AppButton from "../../components/AppButton";
import { clear, toggle } from "./redux/favoritesSlice";
import { useAppDispatch, useAppSelector } from "./redux/hooks";
import { store } from "./redux/store";

const ITEMS = Array.from({ length: 12 }, (_, i) => ({
  id: i + 1,
  title: `Item number ${i + 1}`,
}));

function Inner() {
  const ids = useAppSelector((state) => state.favorites.ids);
  const dispatch = useAppDispatch();

  return (
    <SafeAreaView className="flex-1 bg-white dark:bg-black">
      <View className="gap-3 p-4">
        <Text className="text-2xl font-bold text-black dark:text-white">
          Redux Toolkit favorites
        </Text>
        <Text className="text-gray-500 dark:text-gray-400">
          {ids.length} favorites (in memory only, resets when the app restarts)
        </Text>
        <AppButton
          title="Clear all"
          variant="outline"
          onPress={() => dispatch(clear())}
          disabled={ids.length === 0}
        />
      </View>

      <FlatList
        data={ITEMS}
        keyExtractor={(item) => String(item.id)}
        extraData={ids}
        renderItem={({ item }) => {
          const isFavorite = ids.includes(item.id);
          return (
            <Pressable
              onPress={() => dispatch(toggle(item.id))}
              className="flex-row items-center justify-between border-b border-gray-200 px-4 py-4 dark:border-neutral-800"
            >
              <Text className="text-base text-black dark:text-white">
                {item.title}
              </Text>
              <Ionicons
                name={isFavorite ? "heart" : "heart-outline"}
                size={24}
                color={isFavorite ? "#ef4444" : "#9ca3af"}
              />
            </Pressable>
          );
        }}
      />
    </SafeAreaView>
  );
}

export default function ReduxFavorites() {
  return (
    <Provider store={store}>
      <Inner />
    </Provider>
  );
}
```

**Explanation**

- `ReduxFavorites` wraps `Inner` in `<Provider store={store}>`. We put the Provider **only here**, not at the app root, because Redux is just a demo. `Inner` has to be a separate component, because hooks like `useAppSelector` only work **below** the Provider.
- `useAppSelector((state) => state.favorites.ids)` reads the list. `useAppDispatch()` gives you `dispatch`.
- `dispatch(toggle(item.id))` is the whole flow from Part 8: call the action creator, send it to the store, the reducer runs, the screen redraws.
- `extraData={ids}` tells the `FlatList` that rows depend on `ids`, which isn't part of `data`. Without it the hearts might not update. (Module 3.)

**Compare Zustand and Redux Toolkit for the same feature**

| | Zustand (`favoritesStore.ts`) | Redux Toolkit (`redux/`) |
|---|---|---|
| Files | 1 | 4 |
| Provider | none | `<Provider>` |
| Change state | `toggle(id)` | `dispatch(toggle(id))` |
| Read state | `useFavoritesStore(selector)` | `useAppSelector(selector)` |
| Persist | built-in `persist` | needs `redux-persist` |
| Strength | tiny, fast to write | strict structure, great dev tools, huge ecosystem |

---

## 25. Build 14: update the practice hub

Add two route files. From `practice/mobile`:

```bash
cd app/practice
echo 'export { default } from "../../lessons/module-05/FetchVsAxios";' > m5-fetch.tsx
echo 'export { default } from "../../lessons/module-05/ReduxFavorites";' > m5-redux.tsx
cd ../..
```

Then add two lines to the `LESSONS` array in `app/practice/index.tsx`:

```tsx
  { href: "/practice/m5-fetch", title: "Module 5 · fetch vs Axios" },
  { href: "/practice/m5-redux", title: "Module 5 · Redux Toolkit favorites" },
```

Restart `npx expo start` so typed routes regenerate.

---

## 26. Test script

1. **Fresh start:** open the app. The splash screen stays until the token check finishes, then Sign in shows.
2. Tap **Sign in**, then **fully close the app** (swipe it away) and reopen it. You should land on Home without signing in again. The token is in SecureStore.
3. **Home:** 10 posts load. Scroll to the bottom. Page 2 loads. Keep going to the end ("You are all caught up").
4. **Pull to refresh** at the top.
5. Tap a **heart** on a few rows. Close and reopen the app. Hearts persist (AsyncStorage).
6. Open a post. The post and comments load. Heart it in the header, go back: the row heart matches.
7. Open the same post again within a minute. It appears instantly.
8. Open **Search** (the Module 4 tab). Enter `9999`: "Post not found" (a real 404). Enter `abc`: "Post not found".
9. **Profile → New post.** Write a title and body and tap Post. You return to Home and your post is at the top. The Profile tab shows your favorites count.
10. **Airplane mode:** turn it on, then pull to refresh or open a new post you haven't opened. You get an error with "Try again". Turn it off and retry.
11. **Sign out:** the cache clears and you return to Sign in. Close and reopen: still signed out.
12. **Practice → fetch vs Axios:** run all five buttons and read the results. Then **Redux favorites**: heart a few items.

---

## 27. Challenges

1. **Handle 401:** in the response interceptor, if the status is `401`, call `useAuthStore.getState().signOut()` and `queryClient.clear()`. How would you test it without a real server?
2. **Optimistic favorite:** nothing to do here, since favorites are local. Instead build a `useMutation` that "likes" a post with an **optimistic update** (read about `onMutate`, `onError`, `onSettled` in the TanStack Query docs).
3. **`select`:** on the detail screen's comments query, add `select: (comments) => comments.slice(0, 3)` to show only three. What does `select` do to the cache?
4. **Filter the feed:** add a search box to Home that filters the loaded posts by title. Should the filter live in the query or in the component? Why?
5. **Delete mutation:** add a delete button on the detail screen that calls `DELETE /posts/:id` and removes the post from the list cache (`setQueryData`).
6. **Theme store:** build a Zustand store with a `theme` of `"system" | "light" | "dark"`, persisted with AsyncStorage, and a Profile control to change it.
7. **`useQueries` or prefetch:** prefetch the first post's detail when the feed finishes loading, using `queryClient.prefetchQuery`.
8. **AsyncStorage directly:** write a small screen that saves a note with `AsyncStorage.setItem` and reads it back with `getItem` on mount.
9. **Redux async:** add a `createAsyncThunk` to the Redux demo that loads post titles from `/posts?_limit=5` and stores them in the slice. Compare the code with TanStack Query.
10. **Network status:** install `@react-native-community/netinfo` and connect it to TanStack Query's `onlineManager`. Check the TanStack Query React Native docs for the setup.

---

## 28. Common errors

| Symptom | Cause and fix |
|---|---|
| "No QueryClient set, use QueryClientProvider" | A component using a query is outside the provider. The provider must wrap the navigator in `app/_layout.tsx`. |
| Infinite loop or "Maximum update depth exceeded" from a Zustand selector | The selector returns a new object or array each time. Select single values, or use `useShallow`. |
| `Cannot read property 'getItem' of null` or AsyncStorage native error | The package isn't installed correctly. Run `npx expo install @react-native-async-storage/async-storage` and restart with `--clear`. |
| SecureStore: "Invalid key" | The key has characters other than letters, digits, `.`, `-`, `_`. |
| "Network Error" in Axios | Phone offline, the API is down, or a firewall. `error.response` is missing. |
| Spinner forever on the first load | The `queryFn` doesn't return the data, or never resolves. Always `return data`. |
| Stale data shown | `staleTime` is long (5 minutes). Pull to refresh or call `refetch()`. |
| List doesn't show the new post | You didn't update the cache correctly. Check the `queryKey` matches exactly (`["posts"]`). |
| New post opens as "not found" after a while | Expected with the fake server. It never saved the post. |
| Favorites don't persist | `persist` storage not set, or the app was killed before AsyncStorage wrote. Check the `name` and `storage` options. |
| Hearts flash empty on app start | `persist` loads asynchronously. That brief moment is normal. |
| TypeScript: `Property 'status' does not exist on type 'Error'` | Check `error instanceof ApiError` first. |
| Using `isLoading` and the spinner never shows for disabled queries | Use `isPending` (v5). |
| App stuck on the splash screen | `restore()` never set `ready: true`. Check the `try/catch` in `authStore.ts`. |
| `http://` request fails on a real phone | Phones block plain `http` by default on iOS, and `localhost` means the phone itself. We deal with this in Module 8 when we call your own server. |

---

## 29. Self-check questions and answers

**Questions**

1. What is the difference between server state and client state, and which tool fits each?
2. Why must you check `res.ok` with `fetch`, and why don't you with Axios?
3. Do you need Axios if you use TanStack Query? Why use both?
4. What does the `queryKey` do, and why include variables in it?
5. What is the difference between `staleTime` and `gcTime`?
6. When do you use `enabled`?
7. After a mutation, what are two ways to update what the user sees?
8. Why do Zustand selectors matter?
9. Why is writing `state.ids.push(...)` fine in a Redux Toolkit reducer but wrong in React state?
10. AsyncStorage or SecureStore for an auth token? Why?
11. Why do we call `queryClient.clear()` on sign-out?
12. Why does `useInfiniteQuery`'s `refetch()` cost more than a normal one?

**Answers**

1. Server state is data owned by a server (a copy that can go stale), so use TanStack Query. Client state is data that only exists in the app (favorites, theme, token), so use Zustand or Redux Toolkit.
2. `fetch` only throws on network failure, so a 404 or 500 looks like success unless you check `res.ok`. Axios throws on any non-2xx status.
3. No. Axios (or `fetch`) sends the request, and TanStack Query manages the result: caching, states, refetching, paging. Axios adds interceptors, timeouts and tidy errors.
4. It identifies the cached data. Variables like the post id go in it so each value gets its own cache entry and changing it triggers a new fetch.
5. `staleTime` is how long data counts as fresh (no refetch). `gcTime` is how long **unused** data stays in memory before being deleted.
6. When a query depends on something that isn't ready yet, like waiting for another query or a valid id.
7. Invalidate the query so it refetches, or update the cache directly with `setQueryData`.
8. A selector subscribes the component to one piece of state, so it redraws only when that piece changes. Without selectors, every state change redraws every user of the store.
9. RTK reducers use Immer, which turns that code into a safe copy. Plain React state has no Immer, so mutating it means React sees the same object and doesn't redraw.
10. SecureStore, because it is encrypted. AsyncStorage is plain text.
11. So cached data from one user can't be seen by the next person who signs in on the same device.
12. It re-fetches every page loaded so far, not just one.

---

## 30. Checklist and Git

- [ ] Module 4 committed before starting
- [ ] Packages installed and the dev server restarted with `--clear`
- [ ] Sign-in persists after fully closing the app
- [ ] The splash screen waits for the token check
- [ ] Home loads 10 posts, pages through all 100, refreshes, and shows error states
- [ ] Post detail shows the post and its comments with separate loading and error states
- [ ] Bad ids and 404s show "Post not found"
- [ ] Creating a post puts it at the top of Home
- [ ] Favorites persist, and the Profile count is correct
- [ ] I ran the `fetch` vs Axios demo and can explain the 404 difference
- [ ] The Redux Toolkit demo works
- [ ] I can explain server state vs client state
- [ ] I can say when to use Context, Zustand and Redux Toolkit
- [ ] Sign-out clears the query cache
- [ ] Committed and pushed to GitHub

### Git

```bash
git add .
git commit -m "module-05: axios, tanstack query, zustand, redux toolkit, secure store"
git tag module-05-complete
git push
git push --tags
```

**Next:** Module 6, Animations and device features (Reanimated, gestures, bottom sheets, camera, image picker, location, permissions, notifications).
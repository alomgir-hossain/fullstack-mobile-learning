# Module 4: Navigation with Expo Router

**Save this file as:** `notes/module-04.md`
**What changes in your project:** the `app/` folder becomes a real multi-screen app. Your earlier lessons stay in `lessons/` and get their own "Practice" section inside the app.

**Before you start:** finish Modules 1–3. Commit your work first, because this module deletes and replaces some files from the Expo starter.

**Versions (checked December 2026):** Expo Router ships with Expo SDK 58. Protected routes (`Stack.Protected`) exist since SDK 53, and SDK 58 adds an optional `redirectTo` prop. Starter templates change between versions, so your starter files may look a bit different from what I describe. If something doesn't match, send me a listing of your `app/` folder.

**What you will learn:** file-based routing, layouts, Stack and Tabs, `Link` and `router`, dynamic routes, route groups, nested navigators, modals, headers, not-found screens, and protected (sign-in only) routes.

**What you will build:** a small multi-screen social app with sign-in, three tabs (Home, Search, Profile), a post detail screen, a "new post" modal, and a hub for your earlier practice lessons.

## Contents

1. How Expo Router works
2. Layouts and the Stack
3. Moving between screens
4. Dynamic routes and params
5. Route groups
6. Tabs
7. Nesting: tabs inside a stack
8. Modals
9. Headers
10. Not-found, redirects and deep links
11. Context: the minimum you need
12. Protected routes
13. The app we are building
14. Step 0: prepare the project
15. Build 1: auth context
16. Build 2: root layout
17. Build 3: sign-in screen
18. Build 4: tabs layout
19. Build 5: add `fetchPost` to the fake API
20. Build 6: Home tab
21. Build 7: post detail screen
22. Build 8: Search tab
23. Build 9: Profile tab
24. Build 10: new post modal
25. Build 11: not-found screen
26. Build 12: practice hub
27. Test script
28. Challenges
29. Common errors
30. Self-check questions and answers
31. Checklist and Git

---

## 1. How Expo Router works

**Every file inside `app/` is a screen with a URL.** You don't register routes in code. You create files.

| File | URL |
|---|---|
| `app/index.tsx` | `/` |
| `app/search.tsx` | `/search` |
| `app/post/[id].tsx` | `/post/3` (the `[id]` part is a variable) |
| `app/(tabs)/profile.tsx` | `/profile` (folders in `(brackets)` are not part of the URL) |
| `app/+not-found.tsx` | shown for any URL that doesn't match |

Rules:

- A screen file must **default-export a component**.
- A folder name in `[square brackets]` is a **dynamic** segment.
- A folder name in `(round brackets)` is a **group**: it organizes files and layouts without changing the URL.
- Files starting with `_` (like `_layout.tsx`) or `+` (like `+not-found.tsx`) are special.
- Two files can't have the same URL. `app/index.tsx` and `app/(tabs)/index.tsx` both mean `/`, so you can only have one.

If you know React Router or Next.js, this is the same idea.

---

## 2. Layouts and the Stack

A **layout** (`_layout.tsx`) is a component that wraps all screens in its folder. It decides **which kind of navigator** to use.

```tsx
// app/_layout.tsx
import { Stack } from "expo-router";

export default function RootLayout() {
  return <Stack />;
}
```

A **Stack** shows one screen at a time and keeps history: opening a screen puts it on top, going back removes it. On iOS it slides in from the right, on Android it follows the platform animation.

`app/_layout.tsx` is the **root layout**. It runs for the whole app, so global things go here: the CSS import, providers, and the splash screen.

Configure a stack screen with `Stack.Screen`. The `name` must match the file or folder:

```tsx
<Stack>
  <Stack.Screen name="index" options={{ title: "Home" }} />
  <Stack.Screen name="post/[id]" options={{ title: "Post" }} />
</Stack>
```

---

## 3. Moving between screens

### 3.1 `Link` (declarative, like `<a>`)

```tsx
import { Link } from "expo-router";

<Link href="/search">Go to search</Link>
```

To make your **own** component pressable, use `asChild` so the link doesn't add its own `Text`:

```tsx
<Link href={{ pathname: "/post/[id]", params: { id: "3" } }} asChild>
  <Pressable>
    <Text>Open post 3</Text>
  </Pressable>
</Link>
```

### 3.2 `router` (imperative, from code)

```tsx
import { router } from "expo-router";
// or inside a component: const router = useRouter();

router.push("/search");     // add a screen on top of the stack
router.replace("/sign-in"); // swap the current screen (no way back to it)
router.back();              // go back one screen
router.canGoBack();         // true or false
router.navigate("/search"); // go to the screen, reusing it if it is already in the stack
```

| Method | Use it when |
|---|---|
| `push` | opening a detail screen, the user should be able to go back |
| `replace` | after login or logout, the old screen shouldn't be reachable |
| `back` | a Cancel or Close button |
| `navigate` | switching to a screen that may already be open |

**Two ways to write an href.** A plain string works for fixed paths. For dynamic routes use the **object form** `{ pathname: "/post/[id]", params: { id } }`. It is safe with typed routes (Part 14) and avoids string-building mistakes.

---

## 4. Dynamic routes and params

File: `app/post/[id].tsx`

```tsx
import { useLocalSearchParams } from "expo-router";

export default function PostDetail() {
  const { id } = useLocalSearchParams<{ id: string }>();
  return <Text>Post {id}</Text>;
}
```

- `useLocalSearchParams` reads the params of **this** screen.
- **Params are always strings** (or arrays of strings). `Number(id)` if you need a number.
- Don't trust params. Someone could open `/post/banana`. Always handle "not found".
- Extra values after `?` in a URL, like `/search?q=react`, also arrive as params.

---

## 5. Route groups

A folder in round brackets organizes files without changing URLs.

```
app/
├── (tabs)/        ← a group with its own layout (the tab bar)
│   ├── _layout.tsx
│   ├── index.tsx
│   └── profile.tsx
└── sign-in.tsx
```

Groups are useful for:

- giving a set of screens their own layout (tabs, an auth section),
- keeping related files together.

---

## 6. Tabs

A tab layout lives in a group folder:

```tsx
// app/(tabs)/_layout.tsx
import { Tabs } from "expo-router";
import { Ionicons } from "@expo/vector-icons";

export default function TabsLayout() {
  return (
    <Tabs>
      <Tabs.Screen
        name="index"
        options={{
          title: "Home",
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="home-outline" size={size} color={color} />
          ),
        }}
      />
    </Tabs>
  );
}
```

- Each file in the folder becomes a tab, even if you don't list it in `Tabs.Screen`. If you don't want a file to appear as a tab, delete it or hide it with `options={{ href: null }}`.
- `tabBarIcon` is a function that receives the `color` (active or not) and `size`.
- `tabBarActiveTintColor` sets the active color.
- Tabs have their own header by default (`headerShown`).

**Other ways:** Expo Router also offers a native tab bar option. Check the Expo Router docs for its current status. We use the standard `Tabs`, which is the stable choice.

---

## 7. Nesting: tabs inside a stack

Our app will use this structure:

```
Root Stack
├── (tabs)      ← Tabs: Home, Search, Profile
├── post/[id]   ← pushed on top of the tabs
├── new-post    ← a modal on top of everything
└── practice    ← another stack for earlier lessons
```

Because `post/[id]` belongs to the **root stack**, opening it covers the whole tab bar, like opening a post in Instagram. Going back reveals the tabs again, in the same state as you left them.

The tabs group needs `headerShown: false` in the root stack. Otherwise you'd get **two headers**: the stack's and the tab's.

---

## 8. Modals

A modal is just a screen with a different presentation:

```tsx
<Stack.Screen name="new-post" options={{ presentation: "modal", title: "New post" }} />
```

- On iOS it slides up as a sheet. On Android it behaves like a normal screen, with its own look.
- Close it with `router.back()`.

---

## 9. Headers

Set options in the layout, or **from inside the screen**, which is useful when the title depends on data:

```tsx
import { Stack } from "expo-router";

<Stack.Screen options={{ title: post.author }} />
```

Useful options: `title`, `headerShown`, `headerRight` (a function that returns a button), `headerBackTitle`, `headerStyle`, `headerTintColor`, `presentation`, `contentStyle`.

To match the header to dark mode, read `useColorScheme()` and pass colors (we do this in the root layout).

---

## 10. Not-found, redirects and deep links

**Not found:** `app/+not-found.tsx` shows for any URL with no matching file.

**Redirect** a screen to another:

```tsx
import { Redirect } from "expo-router";

if (!ready) return <Redirect href="/sign-in" />;
```

**Deep links:** every route is also a link. The `scheme` in `app.json` is your app's own link prefix, so `myapp://post/3` can open post 3 directly. We just note this now. We use deep links when we reach notifications and publishing.

---

## 11. Context: the minimum you need

Protected routes need to know "is the user signed in?" from the layout. **React Context** shares a value with many components without passing props down. Module 5 covers it in depth. The minimum:

```tsx
const MyContext = createContext<Value | null>(null);      // 1. create

function Provider({ children }) {                         // 2. provide
  return <MyContext.Provider value={...}>{children}</MyContext.Provider>;
}

function useMyContext() {                                 // 3. consume
  return useContext(MyContext);
}
```

Anything inside the Provider can call the hook and read the value.

---

## 12. Protected routes

`Stack.Protected` takes a boolean `guard`. If it is `false`, those screens **can't be reached**, and the user is redirected:

```tsx
<Stack>
  <Stack.Protected guard={signedIn}>
    <Stack.Screen name="(tabs)" />
  </Stack.Protected>

  <Stack.Protected guard={!signedIn}>
    <Stack.Screen name="sign-in" />
  </Stack.Protected>
</Stack>
```

- When a guard changes from `true` to `false`, the screens' history is removed. After sign-out, pressing Back can't return to private screens.
- SDK 58 adds an optional `redirectTo` prop (for example `redirectTo="/sign-in"`) to choose where blocked users go.
- This protects **client-side navigation only**. Your server must still check the token on every API request. We build that in Modules 8 and 9.
- Reported issues: on iOS the protected screen may flash briefly before redirecting (GitHub issue #37305), and an SDK 58 report says that on web a duplicate home screen can appear after a guard turns false (issue #53545, marked low severity). Neither blocks learning. If you see odd behavior after sign-out, tell me.

---

## 13. The app we are building

```
app/
├── _layout.tsx               ← root Stack, providers, protected routes
├── sign-in.tsx
├── new-post.tsx              ← modal
├── +not-found.tsx
├── (tabs)/
│   ├── _layout.tsx           ← Tabs
│   ├── index.tsx             ← Home (list of posts)
│   ├── search.tsx
│   └── profile.tsx
├── post/
│   └── [id].tsx              ← post detail
└── practice/                 ← your earlier lessons
    ├── _layout.tsx
    ├── index.tsx             ← hub with links
    └── m1-profile.tsx ...    ← one-line files that re-export a lesson
lib/
└── auth.tsx                  ← sign-in state (Context)
```

Sign-in is fake for now (a button). In Module 5 we store a real token safely, and in Module 9 we connect a real server.

---

## 14. Step 0: prepare the project

1. Commit everything you have:

```bash
git add .
git commit -m "before module-04"
```

2. In `practice/mobile`, delete starter files we replace. Names vary by template, so delete only the ones you have:

```bash
rm -f "app/(tabs)/explore.tsx" app/modal.tsx
```

3. Create folders:

```bash
mkdir -p lib app/post app/practice
```

4. Open `app.json` and check whether `"typedRoutes": true` exists under `experiments`. If it does, route names are type-checked. After you add new route files, **restart `npx expo start`** so the types regenerate. If TypeScript complains about an `href` right after creating a file, that's why.

You will overwrite `app/_layout.tsx`, `app/(tabs)/_layout.tsx` and `app/(tabs)/index.tsx` with the code below.

---

## 15. Build 1: auth context

**File:** `lib/auth.tsx`

```tsx
import { createContext, ReactNode, useContext, useState } from "react";

type AuthContextValue = {
  signedIn: boolean;
  signIn: () => void;
  signOut: () => void;
};

const AuthContext = createContext<AuthContextValue | null>(null);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [signedIn, setSignedIn] = useState(false);

  const value: AuthContextValue = {
    signedIn,
    signIn: () => setSignedIn(true),
    signOut: () => setSignedIn(false),
  };

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error("useAuth must be used inside AuthProvider");
  }
  return context;
}
```

**Explanation**

- `createContext<AuthContextValue | null>(null)` makes the context. The default is `null`, which means "no provider above me".
- `AuthProvider` holds the `signedIn` state and offers it, along with `signIn` and `signOut`, to everything inside.
- `useAuth` is a custom hook (Module 2) that reads the context and **throws a clear error** if you forgot to wrap the app in `AuthProvider`.
- State is in memory only, so closing the app signs you out. We fix that in Module 5.

---

## 16. Build 2: root layout

**File:** `app/_layout.tsx` (replace the whole file)

```tsx
import "../global.css";
import { Stack } from "expo-router";
import { StatusBar } from "expo-status-bar";
import { useColorScheme } from "react-native";
import { AuthProvider, useAuth } from "../lib/auth";

function RootNavigator() {
  const { signedIn } = useAuth();
  const isDark = useColorScheme() === "dark";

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
  return (
    <AuthProvider>
      <StatusBar style="auto" />
      <RootNavigator />
    </AuthProvider>
  );
}
```

**Explanation**

- `import "../global.css"` stays at the top. It's the NativeWind setup from Module 1. Don't delete it.
- `RootLayout` wraps everything in `AuthProvider`. `RootNavigator` is a separate component because it needs to **call `useAuth`**, which only works **inside** the provider.
- `screenOptions` applies to every screen: header colors and background follow dark mode (a plain `useColorScheme` check, like Module 1).
- The first `Stack.Protected` (`guard={signedIn}`) holds every private screen. The second (`guard={!signedIn}`) holds only `sign-in`, so a signed-in user can't see it.
- `name` must match the file or folder: `(tabs)`, `post/[id]`, `new-post`, `practice`, `sign-in`.
- `headerShown: false` on `(tabs)` and `practice`, because those have their own headers. Without it you'd see two.
- `presentation: "modal"` on `new-post` makes it a modal.

---

## 17. Build 3: sign-in screen

**File:** `app/sign-in.tsx`

```tsx
import { Text, View } from "react-native";
import { router } from "expo-router";
import { SafeAreaView } from "react-native-safe-area-context";
import AppButton from "../components/AppButton";
import { useAuth } from "../lib/auth";

export default function SignIn() {
  const { signIn } = useAuth();

  function handleSignIn() {
    signIn();
    router.replace("/");
  }

  return (
    <SafeAreaView className="flex-1 bg-white dark:bg-black">
      <View className="flex-1 justify-center gap-4 px-6">
        <Text className="text-4xl font-bold text-black dark:text-white">
          Mini Social
        </Text>
        <Text className="mb-4 text-gray-500 dark:text-gray-400">
          A practice app for Expo Router. Sign-in is fake for now.
        </Text>
        <AppButton title="Sign in" onPress={handleSignIn} />
      </View>
    </SafeAreaView>
  );
}
```

**Explanation**

- `signIn()` flips the context state to `true`. The guards in the root layout re-evaluate, so the private screens become available and `sign-in` becomes blocked.
- `router.replace("/")` then moves to the home screen. `replace` (not `push`) because the user should not be able to go back to the sign-in screen.
- `AppButton` is your component from Module 2.

---

## 18. Build 4: tabs layout

**File:** `app/(tabs)/_layout.tsx` (replace the whole file)

```tsx
import { Tabs } from "expo-router";
import { Ionicons } from "@expo/vector-icons";
import { useColorScheme } from "react-native";

export default function TabsLayout() {
  const isDark = useColorScheme() === "dark";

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
          title: "Home",
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="home-outline" size={size} color={color} />
          ),
        }}
      />
      <Tabs.Screen
        name="search"
        options={{
          title: "Search",
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="search-outline" size={size} color={color} />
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

**Explanation**

- `screenOptions` applies to all tabs. `tabBarActiveTintColor` is the active tab's color (blue), the colors of header and tab bar follow dark mode.
- Each `Tabs.Screen` matches a file: `index.tsx`, `search.tsx`, `profile.tsx`.
- `tabBarIcon` receives `{ color, size }` and returns an icon. The `color` is automatically blue when active and gray when not.
- Tabs show a header by default, with the `title`.

---

## 19. Build 5: add `fetchPost` to the fake API

The detail screen needs one post by id. Open `lessons/module-03/fakeApi.ts` and add this function at the bottom:

```ts
export async function fetchPost(id: string): Promise<Post | null> {
  await sleep(400);

  const n = Number(id);
  if (!Number.isInteger(n) || n < 1 || n > TOTAL_POSTS) {
    return null;
  }
  return makePost(n);
}
```

**Explanation**

- It returns a `Post`, or `null` when the id is invalid (not a whole number, or out of range). The detail screen uses `null` to show "Post not found".
- `Number("banana")` is `NaN`, and `Number.isInteger(NaN)` is `false`, so bad ids are rejected.

---

## 20. Build 6: Home tab

**File:** `app/(tabs)/index.tsx` (replace the whole file)

```tsx
import { useEffect, useState } from "react";
import { ActivityIndicator, FlatList, Pressable, Text, View } from "react-native";
import { Link } from "expo-router";
import { Image } from "expo-image";
import { Ionicons } from "@expo/vector-icons";
import { Post, fetchPosts } from "../../lessons/module-03/fakeApi";

export default function HomeScreen() {
  const [posts, setPosts] = useState<Post[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetchPosts(1)
      .then((result) => setPosts(result.posts))
      .finally(() => setLoading(false));
  }, []);

  if (loading) {
    return (
      <View className="flex-1 items-center justify-center">
        <ActivityIndicator size="large" />
      </View>
    );
  }

  return (
    <FlatList
      data={posts}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <Link href={{ pathname: "/post/[id]", params: { id: item.id } }} asChild>
          <Pressable className="flex-row items-center gap-3 border-b border-gray-200 bg-white p-4 active:bg-gray-100 dark:border-neutral-800 dark:bg-neutral-900 dark:active:bg-neutral-800">
            <Image
              source={{ uri: item.avatar }}
              style={{ width: 48, height: 48, borderRadius: 24 }}
              contentFit="cover"
            />
            <View className="flex-1">
              <Text className="font-semibold text-black dark:text-white">
                {item.author}
              </Text>
              <Text
                numberOfLines={1}
                className="text-gray-500 dark:text-gray-400"
              >
                {item.text}
              </Text>
            </View>
            <Ionicons name="chevron-forward" size={20} color="#9ca3af" />
          </Pressable>
        </Link>
      )}
    />
  );
}
```

**Explanation**

- It loads the first page of the fake API from Module 3 once, in `useEffect`. `fetchPosts(1).then(...).finally(...)` is the Promise way of writing what you wrote with `async/await` before. `finally` always turns off the spinner.
- While loading, it returns a centered spinner early.
- Each row is a `Link` with `asChild` around your own `Pressable`, so the whole row is tappable and styled by you.
- `href={{ pathname: "/post/[id]", params: { id: item.id } }}` opens the detail route with the id filled in.
- The tab screen has a header from the Tabs layout, so we don't need `SafeAreaView`.
- This screen has no error handling or refresh yet. Module 5 replaces this data layer with TanStack Query, which handles all of it.

---

## 21. Build 7: post detail screen

**File:** `app/post/[id].tsx`

```tsx
import { useEffect, useState } from "react";
import {
  ActivityIndicator,
  Alert,
  Pressable,
  ScrollView,
  Text,
  View,
  useColorScheme,
} from "react-native";
import { Stack, router, useLocalSearchParams } from "expo-router";
import { Image } from "expo-image";
import { Ionicons } from "@expo/vector-icons";
import AppButton from "../../components/AppButton";
import { Post, fetchPost } from "../../lessons/module-03/fakeApi";

export default function PostDetail() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const isDark = useColorScheme() === "dark";

  const [post, setPost] = useState<Post | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    let cancelled = false;
    setLoading(true);

    fetchPost(id).then((result) => {
      if (!cancelled) {
        setPost(result);
        setLoading(false);
      }
    });

    return () => {
      cancelled = true;
    };
  }, [id]);

  if (loading) {
    return (
      <View className="flex-1 items-center justify-center">
        <ActivityIndicator size="large" />
      </View>
    );
  }

  if (!post) {
    return (
      <View className="flex-1 items-center justify-center gap-4 p-6">
        <Text className="text-xl font-bold text-black dark:text-white">
          Post not found
        </Text>
        <AppButton title="Go back" onPress={() => router.back()} />
      </View>
    );
  }

  const nextId = String(Number(id) + 1);

  return (
    <ScrollView contentContainerClassName="gap-4 p-4">
      <Stack.Screen
        options={{
          title: post.author,
          headerRight: () => (
            <Pressable onPress={() => Alert.alert("Shared!")} hitSlop={8}>
              <Ionicons
                name="share-outline"
                size={22}
                color={isDark ? "#ffffff" : "#000000"}
              />
            </Pressable>
          ),
        }}
      />

      <View className="flex-row items-center gap-3">
        <Image
          source={{ uri: post.avatar }}
          style={{ width: 48, height: 48, borderRadius: 24 }}
          contentFit="cover"
        />
        <Text className="text-lg font-semibold text-black dark:text-white">
          {post.author}
        </Text>
      </View>

      <Image
        source={{ uri: post.image }}
        style={{ width: "100%", height: 240, borderRadius: 12 }}
        contentFit="cover"
      />

      <Text className="text-base text-black dark:text-white">{post.text}</Text>
      <Text className="text-gray-500 dark:text-gray-400">
        {post.likes} likes
      </Text>

      <AppButton
        title="Next post"
        variant="outline"
        onPress={() =>
          router.push({ pathname: "/post/[id]", params: { id: nextId } })
        }
      />
      <Text className="text-center text-sm text-gray-500 dark:text-gray-400">
        History depth grows each time you push another post. Press back to unwind.
      </Text>
    </ScrollView>
  );
}
```

**Explanation**

- `useLocalSearchParams<{ id: string }>()` reads `id` from the URL.
- The effect depends on `[id]`, so if the id changes, it loads again.
- **`cancelled` flag + cleanup:** if the user leaves before the request finishes, we don't update state on a screen that's gone. This is the cleanup idea from Module 2's `useEffect`.
- Three states: loading → spinner, `null` → "Post not found" with a Back button, otherwise the post.
- `<Stack.Screen options={{ ... }} />` **inside the screen** sets the header title to the author's name, which we only know after loading. `headerRight` adds a share icon.
- The "Next post" button pushes the **same route** again with a new id. It works because stacks can hold the same screen many times. Press back repeatedly and watch the history unwind.
- Try `/post/999` by typing it in the Search tab (next build). You get "Post not found", not a crash.

---

## 22. Build 8: Search tab

**File:** `app/(tabs)/search.tsx`

```tsx
import { useState } from "react";
import { Text, TextInput, View } from "react-native";
import { router } from "expo-router";
import AppButton from "../../components/AppButton";

export default function SearchScreen() {
  const [value, setValue] = useState("");

  function openPost() {
    const trimmed = value.trim();
    if (!trimmed) return;
    router.push({ pathname: "/post/[id]", params: { id: trimmed } });
  }

  return (
    <View className="flex-1 gap-4 p-4">
      <Text className="text-gray-500 dark:text-gray-400">
        Enter a post number (1 to 50) to open it. Try 999 or abc too.
      </Text>
      <TextInput
        className="rounded-xl border border-gray-300 bg-white px-4 py-3 text-base text-black dark:border-neutral-700 dark:bg-neutral-900 dark:text-white"
        placeholder="Post number"
        placeholderTextColor="#9ca3af"
        value={value}
        onChangeText={setValue}
        onSubmitEditing={openPost}
        returnKeyType="go"
      />
      <AppButton title="Open post" onPress={openPost} disabled={!value.trim()} />
    </View>
  );
}
```

**Explanation**

- It's a controlled input (Module 2). `openPost` runs on the keyboard's "go" key and on the button.
- `router.push` with `params` navigates from code. We deliberately **don't validate** the number here, so you can see the detail screen's "not found" handling work.
- The button is disabled while the input is empty.

---

## 23. Build 9: Profile tab

**File:** `app/(tabs)/profile.tsx`

```tsx
import { Text, View } from "react-native";
import { router } from "expo-router";
import AppButton from "../../components/AppButton";
import { useAuth } from "../../lib/auth";

export default function ProfileScreen() {
  const { signOut } = useAuth();

  return (
    <View className="flex-1 gap-4 p-4">
      <Text className="text-2xl font-bold text-black dark:text-white">
        Alomgir Hossain
      </Text>
      <Text className="text-gray-500 dark:text-gray-400">Mobile Developer</Text>

      <AppButton title="New post" onPress={() => router.push("/new-post")} />
      <AppButton
        title="Practice lessons"
        variant="outline"
        onPress={() => router.push("/practice")}
      />
      <AppButton title="Sign out" variant="outline" onPress={signOut} />
    </View>
  );
}
```

**Explanation**

- "New post" opens the modal. "Practice lessons" opens the hub.
- `signOut` flips the context state. The guard for private screens becomes `false`, their history is removed, and the user lands on the sign-in screen. There's no `router` call because the guards do the work.

---

## 24. Build 10: new post modal

**File:** `app/new-post.tsx`

```tsx
import { useState } from "react";
import { Alert, Text, TextInput, View } from "react-native";
import { router } from "expo-router";
import AppButton from "../components/AppButton";

export default function NewPost() {
  const [text, setText] = useState("");

  function submit() {
    Alert.alert("Posted!", text.trim());
    router.back();
  }

  return (
    <View className="flex-1 gap-4 p-4">
      <Text className="text-gray-500 dark:text-gray-400">
        This is a modal. It doesn't save anything yet. We connect it in Module 5.
      </Text>
      <TextInput
        className="min-h-32 rounded-xl border border-gray-300 bg-white px-4 py-3 text-base text-black dark:border-neutral-700 dark:bg-neutral-900 dark:text-white"
        placeholder="What's on your mind?"
        placeholderTextColor="#9ca3af"
        value={text}
        onChangeText={setText}
        multiline
        textAlignVertical="top"
      />
      <View className="flex-row gap-3">
        <View className="flex-1">
          <AppButton
            title="Cancel"
            variant="outline"
            onPress={() => router.back()}
          />
        </View>
        <View className="flex-1">
          <AppButton title="Post" onPress={submit} disabled={!text.trim()} />
        </View>
      </View>
    </View>
  );
}
```

**Explanation**

- `multiline` makes it a text area. `textAlignVertical="top"` stops Android from centering the text vertically.
- `min-h-32` gives it a minimum height.
- Both Cancel and Post end with `router.back()` which closes the modal.

---

## 25. Build 11: not-found screen

**File:** `app/+not-found.tsx` (replace if the starter has one)

```tsx
import { Text, View } from "react-native";
import { Link, Stack } from "expo-router";

export default function NotFound() {
  return (
    <>
      <Stack.Screen options={{ title: "Oops" }} />
      <View className="flex-1 items-center justify-center gap-4 p-6">
        <Text className="text-xl font-bold text-black dark:text-white">
          This screen doesn't exist.
        </Text>
        <Link href="/" className="text-blue-600">
          Go to home
        </Link>
      </View>
    </>
  );
}
```

**Explanation**

- It shows for any URL with no matching file.
- `Link` can take `className` directly when it renders its own text, so no `asChild` needed here.
- The fragment `<> ... </>` lets us return two siblings (`Stack.Screen` and the `View`).

---

## 26. Build 12: practice hub

This brings your earlier lessons into the app. The lessons stay where they are. Each route file is **one line** that re-exports a lesson.

**File:** `app/practice/_layout.tsx`

```tsx
import { Stack } from "expo-router";
import { useColorScheme } from "react-native";

export default function PracticeLayout() {
  const isDark = useColorScheme() === "dark";

  return (
    <Stack
      screenOptions={{
        headerStyle: { backgroundColor: isDark ? "#000000" : "#ffffff" },
        headerTintColor: isDark ? "#ffffff" : "#000000",
      }}
    >
      <Stack.Screen name="index" options={{ title: "Practice lessons" }} />
    </Stack>
  );
}
```

**Create the one-line route files.** In Terminal, from `practice/mobile`:

```bash
cd app/practice
echo 'export { default } from "../../lessons/module-01/ProfileCard";' > m1-profile.tsx
echo 'export { default } from "../../lessons/module-01/SettingsList";' > m1-settings.tsx
echo 'export { default } from "../../lessons/module-01/LoginScreen";' > m1-login.tsx
echo 'export { default } from "../../lessons/module-01/FlexboxDemo";' > m1-flexbox.tsx
echo 'export { default } from "../../lessons/module-02/Counter";' > m2-counter.tsx
echo 'export { default } from "../../lessons/module-02/Stopwatch";' > m2-stopwatch.tsx
echo 'export { default } from "../../lessons/module-02/TodoApp";' > m2-todo.tsx
echo 'export { default } from "../../lessons/module-02/LoginForm";' > m2-loginform.tsx
echo 'export { default } from "../../lessons/module-03/BasicList";' > m3-basiclist.tsx
echo 'export { default } from "../../lessons/module-03/PostFeed";' > m3-feed.tsx
echo 'export { default } from "../../lessons/module-03/SectionedContacts";' > m3-sections.tsx
echo 'export { default } from "../../lessons/module-03/PhotoGrid";' > m3-grid.tsx
cd ../..
```

**Explanation of one file:** `export { default } from "..."` takes the default export of the lesson file and exports it as this file's default, so Expo Router sees it as a screen. The path goes up from `app/practice/` to the project root, then into `lessons/`.

**File:** `app/practice/index.tsx`

```tsx
import { FlatList, Pressable, Text, View } from "react-native";
import { Href, Link } from "expo-router";
import { Ionicons } from "@expo/vector-icons";

type Lesson = { href: Href; title: string };

const LESSONS: Lesson[] = [
  { href: "/practice/m1-profile", title: "Module 1 · Profile card" },
  { href: "/practice/m1-settings", title: "Module 1 · Settings list" },
  { href: "/practice/m1-login", title: "Module 1 · Login screen" },
  { href: "/practice/m1-flexbox", title: "Module 1 · Flexbox demo" },
  { href: "/practice/m2-counter", title: "Module 2 · Counter" },
  { href: "/practice/m2-stopwatch", title: "Module 2 · Stopwatch" },
  { href: "/practice/m2-todo", title: "Module 2 · Todo app" },
  { href: "/practice/m2-loginform", title: "Module 2 · Login form" },
  { href: "/practice/m3-basiclist", title: "Module 3 · Basic list" },
  { href: "/practice/m3-feed", title: "Module 3 · Post feed" },
  { href: "/practice/m3-sections", title: "Module 3 · Sectioned contacts" },
  { href: "/practice/m3-grid", title: "Module 3 · Photo grid" },
];

export default function PracticeHub() {
  return (
    <FlatList
      data={LESSONS}
      keyExtractor={(item) => item.title}
      renderItem={({ item }) => (
        <Link href={item.href} asChild>
          <Pressable className="flex-row items-center justify-between border-b border-gray-200 bg-white px-4 py-4 active:bg-gray-100 dark:border-neutral-800 dark:bg-neutral-900 dark:active:bg-neutral-800">
            <View>
              <Text className="text-base text-black dark:text-white">
                {item.title}
              </Text>
            </View>
            <Ionicons name="chevron-forward" size={20} color="#9ca3af" />
          </Pressable>
        </Link>
      )}
    />
  );
}
```

**Explanation**

- `Href` is a type from Expo Router that means "any valid route". It keeps TypeScript happy even with typed routes on.
- One `LESSONS` array drives the whole screen. Adding a lesson later means one new line and one new re-export file.
- You will see extra space at the top of some lessons, because they add their own safe-area padding below the stack header. That's expected. (Challenge 5 fixes it.)

---

## 27. Test script

Restart the server (`npx expo start --clear`) so new routes and types load, then test:

1. The app opens on **Sign in**. Tabs are not reachable.
2. Tap Sign in. You land on **Home** with 10 posts.
3. Tap a post. The detail screen opens with the author's name as the title.
4. Tap "Next post" three times, then press Back three times. The history unwinds.
5. On Android press the system Back button. On iPhone swipe from the left edge.
6. Go to **Search**, enter `7`, open the post. Then try `999` and `abc`: "Post not found".
7. Go to **Profile** → "New post". The modal opens. Cancel closes it.
8. Profile → "Practice lessons". Open the Feed lesson from Module 3 and go back.
9. Profile → **Sign out**. You land on Sign in. Press Back: you can't return to the private screens.
10. Dark mode: switch your phone and check headers, tab bar and screens.

---

## 28. Challenges

1. **Tab badge:** add `tabBarBadge: 3` to the Profile tab options.
2. **Tab hiding:** make a fourth file `app/(tabs)/hidden.tsx` and hide it from the tab bar with `href: null`.
3. **`redirectTo` (SDK 58):** add `redirectTo="/sign-in"` to the private `Stack.Protected` and describe what changes.
4. **Query param:** change Search to navigate to `/search-results?q=react` and read it with `useLocalSearchParams<{ q: string }>()`.
5. **Fix the double inset:** pass `edges={["bottom"]}` to the `SafeAreaView` of one practice lesson and compare.
6. **Back handling:** make the modal ask "Discard post?" with `Alert.alert` when the text isn't empty and the user taps Cancel.
7. **A `(settings)` group:** create a stack of two screens (Settings → About) reachable from Profile.
8. **Replace vs push:** change the Sign in handler to `router.push("/")`. What goes wrong when you press Back after signing in?

---

## 29. Common errors

| Symptom | Cause and fix |
|---|---|
| "Unmatched Route" or the not-found screen | The file name or location doesn't match the URL. Check spelling, brackets and folder. |
| Two headers at the top | The group screen needs `headerShown: false` in the parent stack. |
| An unwanted tab appears (like "explore") | A starter file is still in `app/(tabs)/`. Delete it or hide it with `href: null`. |
| Duplicate-route error for `/` | Both `app/index.tsx` and `app/(tabs)/index.tsx` exist. Keep one. |
| Screen name warning like "no route named ..." | The `name` in `Stack.Screen` doesn't match a file or folder. |
| TypeScript error on `href` | Typed routes: restart `npx expo start`, and use the object form for dynamic routes, or the `Href` type. |
| `id` is `NaN` | Params are strings. Convert with `Number(id)` and check with `Number.isInteger`. |
| `useAuth must be used inside AuthProvider` | A component using `useAuth` is outside the provider. Only `RootNavigator` should call it, inside `AuthProvider`. |
| Modal looks like a normal screen on Android | That's normal. Modal presentation is mostly an iOS look. |
| After sign-out you see odd history or a duplicate screen | Known reported guard issues. Tell me your platform and what you see. |
| Back button returns to Sign in after login | You used `push`. Use `replace`. |
| Lessons show extra top space | The lesson's own `SafeAreaView` plus the stack header. Challenge 5. |

---

## 30. Self-check questions and answers

**Questions**

1. How does a file become a screen?
2. What do `[id]` and `(tabs)` mean in a folder or file name?
3. When would you use `replace` instead of `push`?
4. Why are route params strings?
5. Why does `post/[id]` open *over* the tab bar in our app?
6. Why did we create `RootNavigator` as a separate component?
7. What does `Stack.Protected` do when its guard turns `false`?
8. Why is client-side route protection not enough on its own?
9. What does `asChild` on `Link` do?
10. How do you set a header title that depends on loaded data?

**Answers**

1. Put a file with a default-exported component inside `app/`. Its path becomes its URL.
2. `[id]` is a dynamic segment (a variable). `(tabs)` is a group: it organizes files and layouts but isn't part of the URL.
3. When the old screen shouldn't be reachable with Back, like after login or logout.
4. They come from URLs, and URLs are text.
5. It belongs to the root stack, which sits above the tabs navigator, so it covers the tab bar.
6. `useAuth` only works inside `AuthProvider`. `RootNavigator` is rendered inside it, so it can call the hook.
7. Those screens become unreachable, their history is removed, and the user is redirected.
8. Anyone can still call your server directly. The server must verify the token on every request.
9. It makes the link pass its behavior to your own child component instead of rendering its own text element.
10. Render `<Stack.Screen options={{ title: ... }} />` inside the screen once the data is available.

---

## 31. Checklist and Git

- [ ] Modules 1–3 committed before starting
- [ ] Sign-in → tabs flow works
- [ ] Home, Search and Profile tabs have icons
- [ ] Post detail opens with params and shows "not found" for bad ids
- [ ] "Next post" pushes the same route repeatedly, and Back unwinds it
- [ ] The modal opens and closes
- [ ] Sign out returns to sign-in and Back can't reach private screens
- [ ] The practice hub opens all 12 earlier lessons
- [ ] Dark mode looks right for headers and tab bar
- [ ] I can explain `push`, `replace`, `back` and `navigate`
- [ ] I can explain what groups and dynamic routes are
- [ ] Committed and pushed to GitHub

### Git

```bash
git add .
git commit -m "module-04: expo router, tabs, modal, protected routes, practice hub"
git tag module-04-complete
git push
git push --tags
```

**Next:** Module 5, State and data (Axios, `fetch`, TanStack Query, Context, Zustand, Redux Toolkit, SecureStore). It turns this app's Home tab into a real data-driven screen.
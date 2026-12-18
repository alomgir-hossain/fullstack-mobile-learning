# Module 3: Lists and Performance

**Save this file as:** `notes/module-03.md`
**Your practice code goes in:** `practice/mobile/lessons/module-03/`
**Shared components used:** `components/AppButton.tsx` (from Module 2)

**Before you start:** finish Modules 1 and 2. You need a running app with NativeWind, and you should be comfortable with `useState`, `useEffect`, `map`/`filter` updates and `key`.

**What you will learn:** `FlatList`, its header, footer, separator and empty slots, grids, `SectionList`, pull to refresh, infinite scroll, loading/empty/error states, `React.memo` and `useCallback` for smooth lists.

**What you will build:** a contacts list, a social feed with pull to refresh and infinite scroll, a sectioned A–Z contact list, and a photo grid.

## Contents

1. Why not `map` inside a `ScrollView`
2. FlatList basics
3. FlatList props you will use
4. Grids with `numColumns`
5. SectionList
6. Pull to refresh
7. Infinite scroll
8. Loading, empty and error states
9. Making lists fast
10. Scrolling by code (refs)
11. Shared files: data and fake API
12. Build 1: BasicList
13. Build 2: PostFeed
14. Build 3: SectionedContacts
15. Build 4: PhotoGrid
16. Challenges
17. Common errors
18. Self-check questions and answers
19. Checklist and Git

---

## 1. Why not `map` inside a `ScrollView`

In Module 2 you rendered lists with `map` inside a `ScrollView`. That renders **every** item immediately, even the ones far off-screen. With 20 items it is fine. With 1,000 items the app becomes slow and uses lots of memory.

**FlatList** only renders the items near the screen and recycles the rest as you scroll. This is called *virtualization*.

| | `ScrollView` + `map` | `FlatList` |
|---|---|---|
| Renders | everything at once | only what's near the screen |
| Good for | short, fixed content | long or growing lists |
| Built-in features | none | header, footer, separator, empty state, refresh, infinite scroll |

**Rule:** if the list comes from data and can grow, use `FlatList`.

---

## 2. FlatList basics

```tsx
import { FlatList, Text } from "react-native";

type Item = { id: string; title: string };

const DATA: Item[] = [
  { id: "1", title: "First" },
  { id: "2", title: "Second" },
];

<FlatList
  data={DATA}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => <Text>{item.title}</Text>}
/>
```

The three props you always give it:

- **`data`:** the array.
- **`renderItem`:** a function that receives `{ item, index }` and returns the UI for one row. Note the **destructuring with braces**: `({ item })`, not `(item)`.
- **`keyExtractor`:** returns a unique **string** key for each item. It is the same idea as `key` in `map`.

**The parent must have a size.** A `FlatList` needs to know how tall it can be. Put it inside a parent with `flex-1`, or it won't scroll properly.

---

## 3. FlatList props you will use

| Prop | What it does |
|---|---|
| `ItemSeparatorComponent` | draws something between rows (not before the first or after the last) |
| `ListHeaderComponent` | content above the first row, scrolls with the list |
| `ListFooterComponent` | content below the last row |
| `ListEmptyComponent` | shown when `data` is empty |
| `contentContainerClassName` | padding and gap for the scrolling content |
| `horizontal` | scrolls sideways |
| `showsVerticalScrollIndicator={false}` | hides the scroll bar |
| `numColumns` | grid (Part 4) |
| `refreshing` + `onRefresh` | pull to refresh (Part 6) |
| `onEndReached` + `onEndReachedThreshold` | infinite scroll (Part 7) |
| `extraData` | tells the list to redraw when something *outside* `data` changed |

**To center an empty state vertically**, add `contentContainerClassName="grow"` so the empty component can fill the screen.

**Separators and headers are components or elements.** Define a small component outside your screen and pass it:

```tsx
function Separator() {
  return <View className="h-px bg-gray-200" />;
}

<FlatList ItemSeparatorComponent={Separator} ... />
```

**Do not put a `FlatList` inside a vertical `ScrollView`.** React Native warns that virtualized lists should not be nested. If you need content above a list, use `ListHeaderComponent`.

---

## 4. Grids with `numColumns`

```tsx
<FlatList
  data={photos}
  numColumns={3}
  keyExtractor={(item) => item.id}
  renderItem={...}
/>
```

- Items fill each row left to right.
- To space them, use `columnWrapperStyle={{ gap: 2 }}` and `contentContainerStyle={{ gap: 2 }}`.
- You can't change `numColumns` on the fly. If you must, give the list a different `key` so it is rebuilt.
- Compute item size from the screen width: `(width - totalGaps) / numColumns`.

---

## 5. SectionList

For grouped data, like contacts under A, B, C, use `SectionList`.

```tsx
type Section = { title: string; data: Contact[] };

<SectionList
  sections={sections}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => <Text>{item.name}</Text>}
  renderSectionHeader={({ section }) => <Text>{section.title}</Text>}
  stickySectionHeadersEnabled
/>
```

- `sections` is an array of `{ title, data }`.
- `renderSectionHeader` receives the `section`, so `section.title` is available.
- `stickySectionHeadersEnabled` keeps the current header pinned at the top.

---

## 6. Pull to refresh

Two props make it work:

```tsx
<FlatList
  refreshing={refreshing}
  onRefresh={handleRefresh}
  ...
/>
```

- `refreshing` is state you control: `true` shows the spinner.
- `onRefresh` runs when the user pulls down. In it, set `refreshing` to `true`, load the data, then set it to `false`.

**The most common bug:** forgetting to set `refreshing` back to `false`, so the spinner never goes away. Use `finally` so it always resets.

---

## 7. Infinite scroll

Load the next page when the user nears the end:

```tsx
<FlatList
  onEndReached={() => loadMore()}
  onEndReachedThreshold={0.5}
  ...
/>
```

- `onEndReachedThreshold={0.5}` means "fire when the end is within half a screen length".
- **Write `() => loadMore()`**, not `onEndReached={loadMore}`. `onEndReached` passes an info object as the first argument, which would land in your function's parameters by mistake.

**Guards you need in `loadMore`** (without them you get duplicate or endless requests):

1. Don't run if already loading more.
2. Don't run during a refresh or the first load.
3. Don't run if there are no more pages (`hasMore` is false).

The pattern for paging: keep `nextPage` and `hasMore` in state, append new items with `[...prev, ...newItems]`, then increase `nextPage`.

---

## 8. Loading, empty and error states

A real list has more than one state:

| State | What the user sees |
|---|---|
| First load | a spinner |
| Loaded, has items | the list |
| Loaded, no items | a friendly empty message |
| First load failed | an error and a "Try again" button |
| Loading more | a small spinner at the bottom |
| Loading more failed | "Couldn't load more" and a button |
| Reached the end | "You are all caught up" |

The clean way to do it is with the list's own slots: `ListEmptyComponent` for loading/error/empty on an empty list, and `ListFooterComponent` for the bottom states.

---

## 9. Making lists fast

You only need these when a list feels slow. Know them now, apply them when needed.

### 9.1 `React.memo`

By default, when a parent redraws, **every child redraws**. `memo` makes a component skip a redraw if its props are the same as last time.

```tsx
import { memo } from "react";

function RowBase({ item }: { item: Item }) { ... }
export default memo(RowBase);
```

### 9.2 `useCallback`

`memo` compares props with `===`. A function defined inside a component is a **new function on every render**, so the props always look "changed". `useCallback` keeps the same function between renders:

```tsx
const toggleLike = useCallback((id: string) => {
  setPosts((prev) => prev.map(/* ... */));
}, []);
```

The `[]` at the end is a dependency array, like in `useEffect`. It is fine to leave it empty here because `setPosts` never changes and we use the functional update `prev => ...`.

### 9.3 Other rules

- Keep `keyExtractor` stable and unique.
- Keep `renderItem` light. No heavy calculations inside it.
- Always give images a fixed size.
- `getItemLayout` helps only when every row has the **same fixed height**. Skip it otherwise.
- Don't optimize first. Build it, then see if it's slow.

**Other ways:** **FlashList** (from Shopify) is a popular drop-in replacement for `FlatList` that recycles rows for better performance on very long lists. Check its current docs before installing. `FlatList` is enough for everything in this course.

---

## 10. Scrolling by code (refs)

You can scroll a list from code with a ref (from Module 2):

```tsx
import { useRef } from "react";
import { FlatList } from "react-native";

const listRef = useRef<FlatList<Post>>(null);

<FlatList ref={listRef} ... />

listRef.current?.scrollToOffset({ offset: 0, animated: true });  // back to top
```

---

## 11. Shared files: data and fake API

We don't talk to a real server until Modules 7–9. For now we **fake** one: a function that waits a moment and returns a page of posts. Everything you learn (loading states, paging, errors) works the same with a real API later.

**File:** `lessons/module-03/fakeApi.ts`

```ts
export type Post = {
  id: string;
  author: string;
  avatar: string;
  text: string;
  image: string;
  likes: number;
  liked: boolean;
};

const TOTAL_POSTS = 50;
const PAGE_SIZE = 10;

let shouldFailNext = false;

export function failNextRequest() {
  shouldFailNext = true;
}

function sleep(ms: number) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

function makePost(n: number): Post {
  return {
    id: String(n),
    author: `User ${n}`,
    avatar: `https://picsum.photos/seed/avatar${n}/100`,
    text: `This is post number ${n}. React Native lists are fun once you know FlatList.`,
    image: `https://picsum.photos/seed/post${n}/600/400`,
    likes: (n * 7) % 50,
    liked: false,
  };
}

export async function fetchPosts(
  page: number
): Promise<{ posts: Post[]; hasMore: boolean }> {
  await sleep(800);

  if (shouldFailNext) {
    shouldFailNext = false;
    throw new Error("Network error");
  }

  const start = (page - 1) * PAGE_SIZE;
  const count = Math.max(0, Math.min(PAGE_SIZE, TOTAL_POSTS - start));
  const posts = Array.from({ length: count }, (_, i) => makePost(start + i + 1));

  return { posts, hasMore: start + count < TOTAL_POSTS };
}
```

**Explanation**

- `type Post` describes one post. The feed and the card both import it.
- `sleep` returns a Promise that resolves after `ms` milliseconds, which makes the fake server feel slow, like a real one.
- `async function` lets us write `await sleep(800)`. An `async` function always returns a Promise.
- `failNextRequest()` flips a flag so the **next** call throws. We use it to test the error state on purpose.
- `makePost` builds a post from a number. The picsum URLs include a `seed`, so each post always gets the same picture.
- `fetchPosts(page)`:
  - Page 1 starts at index 0, page 2 at 10, and so on.
  - `Math.min(PAGE_SIZE, TOTAL_POSTS - start)` stops at the end of the data, and `Math.max(0, ...)` avoids a negative count.
  - `Array.from({ length: count }, (_, i) => ...)` builds an array of `count` posts. The `_` means "I don't use this argument".
  - `hasMore` is `true` while there are posts after this page.

**File:** `lessons/module-03/contacts.ts`

```ts
export type Contact = {
  id: string;
  name: string;
  phone: string;
};

export const CONTACTS: Contact[] = [
  { id: "1", name: "Aisha Khan", phone: "+1 555 0101" },
  { id: "2", name: "Adam Smith", phone: "+1 555 0102" },
  { id: "3", name: "Bilal Ahmed", phone: "+1 555 0103" },
  { id: "4", name: "Bella Rossi", phone: "+1 555 0104" },
  { id: "5", name: "Carlos Diaz", phone: "+1 555 0105" },
  { id: "6", name: "Chen Wei", phone: "+1 555 0106" },
  { id: "7", name: "Daniel Lee", phone: "+1 555 0107" },
  { id: "8", name: "Elena Petrova", phone: "+1 555 0108" },
  { id: "9", name: "Emma Wilson", phone: "+1 555 0109" },
  { id: "10", name: "Farah Ali", phone: "+1 555 0110" },
  { id: "11", name: "Grace Kim", phone: "+1 555 0111" },
  { id: "12", name: "Hassan Raza", phone: "+1 555 0112" },
  { id: "13", name: "Isabel Cruz", phone: "+1 555 0113" },
  { id: "14", name: "Jamal Brown", phone: "+1 555 0114" },
];
```

The names are already in alphabetical order, which the A–Z list will rely on.

---

## 12. Build 1: BasicList

**File:** `lessons/module-03/BasicList.tsx`

```tsx
import { useState } from "react";
import { FlatList, Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import AppButton from "../../components/AppButton";
import { CONTACTS, Contact } from "./contacts";

function Separator() {
  return <View className="ml-16 h-px bg-gray-200 dark:bg-neutral-800" />;
}

export default function BasicList() {
  const [data, setData] = useState<Contact[]>(CONTACTS);

  return (
    <SafeAreaView className="flex-1 bg-white dark:bg-black">
      <FlatList
        data={data}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <View className="flex-row items-center gap-3 px-4 py-3">
            <View className="h-10 w-10 items-center justify-center rounded-full bg-blue-600">
              <Text className="font-bold text-white">{item.name[0]}</Text>
            </View>
            <View>
              <Text className="text-base font-semibold text-black dark:text-white">
                {item.name}
              </Text>
              <Text className="text-sm text-gray-500 dark:text-gray-400">
                {item.phone}
              </Text>
            </View>
          </View>
        )}
        ItemSeparatorComponent={Separator}
        ListHeaderComponent={
          <View className="gap-3 p-4">
            <Text className="text-3xl font-bold text-black dark:text-white">
              Contacts
            </Text>
            <View className="flex-row gap-3">
              <View className="flex-1">
                <AppButton
                  title="Clear"
                  variant="outline"
                  onPress={() => setData([])}
                />
              </View>
              <View className="flex-1">
                <AppButton title="Restore" onPress={() => setData(CONTACTS)} />
              </View>
            </View>
          </View>
        }
        ListEmptyComponent={
          <Text className="py-20 text-center text-gray-500 dark:text-gray-400">
            No contacts. Tap Restore to bring them back.
          </Text>
        }
        ListFooterComponent={
          data.length > 0 ? (
            <Text className="py-6 text-center text-gray-500 dark:text-gray-400">
              {data.length} contacts
            </Text>
          ) : null
        }
      />
    </SafeAreaView>
  );
}
```

**Explanation**

- `data` is state, initialised from `CONTACTS`. The Clear and Restore buttons change it, so you can see the empty state.
- `keyExtractor={(item) => item.id}` gives each row a unique string key.
- `renderItem={({ item }) => (...)}` returns one row: a blue circle with the first letter of the name (`item.name[0]`), then the name and phone stacked.
- `Separator` is a component **defined outside** the screen. Defining it inline would make a new component each render. `ml-16` lines the divider up with the text, not the avatar.
- `ListHeaderComponent` holds the title and two buttons. It scrolls with the list.
- `ListEmptyComponent` shows when `data` is empty.
- `ListFooterComponent` shows the count. When the list is empty it's `null`, so nothing renders.
- The `FlatList` sits directly inside the `flex-1` `SafeAreaView`, so it knows its size.

**Try:** scroll the list. Tap Clear and see the empty message. Tap Restore. Add `horizontal` to the `FlatList` and see what changes (then remove it).

---

## 13. Build 2: PostFeed

This is the main build of the module: a feed with loading, pull to refresh, infinite scroll, error handling and likes.

**File:** `lessons/module-03/PostCard.tsx`

```tsx
import { memo } from "react";
import { Pressable, Text, View } from "react-native";
import { Image } from "expo-image";
import { Ionicons } from "@expo/vector-icons";
import { Post } from "./fakeApi";

type PostCardProps = {
  post: Post;
  onToggleLike: (id: string) => void;
};

function PostCardBase({ post, onToggleLike }: PostCardProps) {
  console.log("render PostCard", post.id);

  return (
    <View className="gap-3 bg-white p-4 dark:bg-neutral-900">
      <View className="flex-row items-center gap-3">
        <Image
          source={{ uri: post.avatar }}
          style={{ width: 40, height: 40, borderRadius: 20 }}
          contentFit="cover"
        />
        <Text className="font-semibold text-black dark:text-white">
          {post.author}
        </Text>
      </View>

      <Text className="text-base text-black dark:text-white">{post.text}</Text>

      <Image
        source={{ uri: post.image }}
        style={{ width: "100%", height: 200, borderRadius: 12 }}
        contentFit="cover"
      />

      <Pressable
        onPress={() => onToggleLike(post.id)}
        hitSlop={8}
        className="flex-row items-center gap-2 self-start"
      >
        <Ionicons
          name={post.liked ? "heart" : "heart-outline"}
          size={24}
          color={post.liked ? "#ef4444" : "#9ca3af"}
        />
        <Text className="text-gray-600 dark:text-gray-300">{post.likes}</Text>
      </Pressable>
    </View>
  );
}

export default memo(PostCardBase);
```

**Explanation**

- `PostCardBase` is a normal component. `export default memo(PostCardBase)` wraps it so it only redraws when `post` or `onToggleLike` actually change.
- The `console.log` is there on purpose. It prints in your terminal each time a card redraws, so you can **see** `memo` working. Delete it afterwards.
- The post image uses `width: "100%"` with a fixed `height`, so it has a defined size.
- `self-start` stops the like button from stretching across the card.
- The heart icon and its color depend on `post.liked`. The count is `post.likes`.

**File:** `lessons/module-03/PostFeed.tsx`

```tsx
import { useCallback, useEffect, useState } from "react";
import {
  ActivityIndicator,
  Alert,
  FlatList,
  ListRenderItemInfo,
  Pressable,
  Text,
  View,
} from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import AppButton from "../../components/AppButton";
import { Post, failNextRequest, fetchPosts } from "./fakeApi";
import PostCard from "./PostCard";

function Separator() {
  return <View className="h-2" />;
}

export default function PostFeed() {
  const [posts, setPosts] = useState<Post[]>([]);
  const [nextPage, setNextPage] = useState(2);
  const [hasMore, setHasMore] = useState(true);

  const [loading, setLoading] = useState(true);
  const [refreshing, setRefreshing] = useState(false);
  const [loadingMore, setLoadingMore] = useState(false);

  const [error, setError] = useState("");
  const [loadMoreFailed, setLoadMoreFailed] = useState(false);

  async function loadFirstPage(kind: "initial" | "refresh") {
    if (kind === "initial") {
      setLoading(true);
      setError("");
    } else {
      setRefreshing(true);
    }

    try {
      const result = await fetchPosts(1);
      setPosts(result.posts);
      setNextPage(2);
      setHasMore(result.hasMore);
      setLoadMoreFailed(false);
    } catch {
      if (kind === "initial") {
        setError("Couldn't load posts.");
      } else {
        Alert.alert("Couldn't refresh", "Please try again.");
      }
    } finally {
      setLoading(false);
      setRefreshing(false);
    }
  }

  async function loadMore(force = false) {
    if (loading || refreshing || loadingMore || !hasMore) return;
    if (loadMoreFailed && !force) return;

    setLoadingMore(true);
    setLoadMoreFailed(false);

    try {
      const result = await fetchPosts(nextPage);
      setPosts((prev) => [...prev, ...result.posts]);
      setNextPage((p) => p + 1);
      setHasMore(result.hasMore);
    } catch {
      setLoadMoreFailed(true);
    } finally {
      setLoadingMore(false);
    }
  }

  useEffect(() => {
    loadFirstPage("initial");
  }, []);

  const toggleLike = useCallback((id: string) => {
    setPosts((prev) =>
      prev.map((p) =>
        p.id === id
          ? { ...p, liked: !p.liked, likes: p.likes + (p.liked ? -1 : 1) }
          : p
      )
    );
  }, []);

  const renderItem = useCallback(
    ({ item }: ListRenderItemInfo<Post>) => (
      <PostCard post={item} onToggleLike={toggleLike} />
    ),
    [toggleLike]
  );

  const header = (
    <View className="flex-row items-center justify-between p-4">
      <Text className="text-3xl font-bold text-black dark:text-white">Feed</Text>
      <Pressable onPress={failNextRequest}>
        <Text className="text-blue-600">Fail next request</Text>
      </Pressable>
    </View>
  );

  const emptyView = loading ? (
    <View className="items-center py-20">
      <ActivityIndicator size="large" />
    </View>
  ) : error ? (
    <View className="items-center gap-3 px-6 py-20">
      <Text className="text-center text-red-500">{error}</Text>
      <AppButton title="Try again" onPress={() => loadFirstPage("initial")} />
    </View>
  ) : (
    <Text className="py-20 text-center text-gray-500 dark:text-gray-400">
      No posts yet.
    </Text>
  );

  const footer = loadingMore ? (
    <View className="py-6">
      <ActivityIndicator />
    </View>
  ) : loadMoreFailed ? (
    <View className="items-center gap-3 py-6">
      <Text className="text-gray-500 dark:text-gray-400">
        Couldn't load more.
      </Text>
      <AppButton
        title="Try again"
        variant="outline"
        onPress={() => loadMore(true)}
      />
    </View>
  ) : !hasMore && posts.length > 0 ? (
    <Text className="py-6 text-center text-gray-500 dark:text-gray-400">
      You are all caught up.
    </Text>
  ) : null;

  return (
    <SafeAreaView className="flex-1 bg-gray-100 dark:bg-black">
      <FlatList
        data={posts}
        keyExtractor={(item) => item.id}
        renderItem={renderItem}
        ItemSeparatorComponent={Separator}
        ListHeaderComponent={header}
        ListEmptyComponent={emptyView}
        ListFooterComponent={footer}
        refreshing={refreshing}
        onRefresh={() => loadFirstPage("refresh")}
        onEndReached={() => loadMore()}
        onEndReachedThreshold={0.5}
        contentContainerClassName={posts.length === 0 ? "grow" : undefined}
      />
    </SafeAreaView>
  );
}
```

**Explanation**

*State: one piece of state per question*

| State | Question it answers |
|---|---|
| `posts` | what to show |
| `nextPage` | which page to ask for next |
| `hasMore` | are there more pages |
| `loading` | is the first load running |
| `refreshing` | is a pull-to-refresh running |
| `loadingMore` | is the next page loading |
| `error` | did the first load fail |
| `loadMoreFailed` | did loading the next page fail |

*`loadFirstPage(kind)`*

- It's used for both the first load and refresh. `kind` decides which flag to set. The first load uses `loading` (full spinner), refresh uses `refreshing` (the pull-down spinner).
- `try` runs the request. On success it **replaces** the posts, resets paging to page 2, and stores `hasMore`.
- `catch` handles failure. For the first load we set an `error` message. For a refresh the old posts stay, and we show an `Alert`.
- `finally` always runs, success or failure, so both spinners always turn off. This is the cure for the "spinner never stops" bug.

*`loadMore(force)`*

- The first line is the three guards from Part 7. The second line stops it from auto-retrying after a failure. Only the "Try again" button (`force = true`) retries.
- On success it **appends** with `[...prev, ...result.posts]`, then increases `nextPage`.
- `onEndReached={() => loadMore()}` is written as an arrow so the event info object doesn't become `force`.

*Effects and callbacks*

- `useEffect(..., [])` runs `loadFirstPage("initial")` once when the screen opens.
- `toggleLike` updates one post with `map`, flipping `liked` and adjusting `likes` by 1. It's wrapped in `useCallback` with `[]`, so it's the **same function** every render.
- `renderItem` is also wrapped in `useCallback`, so the list doesn't see a new function each time.

*Why this matters:* because `PostCard` is memoized and `toggleLike` is stable, liking one post redraws **only that card**. Watch your terminal: you'll see one `render PostCard` line, not ten.

*The three slots*

- `header` has the title and a "Fail next request" link for testing.
- `emptyView` is a three-way choice: loading → spinner, error → message and retry, otherwise "No posts yet". It only shows when `posts` is empty.
- `footer` is a chain of states: loading more, load-more failed, reached the end, or nothing.
- `contentContainerClassName={posts.length === 0 ? "grow" : undefined}` lets the empty view fill the screen only when empty.

**Test it step by step**

1. Open the screen. A spinner shows, then 10 posts after about a second.
2. Scroll down. A footer spinner appears and 10 more arrive. Repeat until "You are all caught up" appears at 50.
3. Pull down at the top. The refresh spinner shows and the list resets to 10.
4. Like a post. Check the terminal: only one card re-renders.
5. Tap "Fail next request", then scroll to the bottom to load more. You see "Couldn't load more" with a button. Tap Try again and it works.
6. Reload the app (`r` in the terminal), quickly tap "Fail next request" while the spinner shows... if it's too fast, change the sleep to 3000 in `fakeApi.ts` to test the first-load error and its "Try again" button.

---

## 14. Build 3: SectionedContacts

**File:** `lessons/module-03/SectionedContacts.tsx`

```tsx
import { SectionList, Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { CONTACTS, Contact } from "./contacts";

type Section = {
  title: string;
  data: Contact[];
};

function groupByInitial(contacts: Contact[]): Section[] {
  const groups: Record<string, Contact[]> = {};

  for (const contact of contacts) {
    const letter = contact.name[0].toUpperCase();
    (groups[letter] ??= []).push(contact);
  }

  return Object.keys(groups)
    .sort()
    .map((letter) => ({ title: letter, data: groups[letter] }));
}

const SECTIONS = groupByInitial(CONTACTS);

export default function SectionedContacts() {
  return (
    <SafeAreaView className="flex-1 bg-white dark:bg-black">
      <SectionList
        sections={SECTIONS}
        keyExtractor={(item) => item.id}
        renderSectionHeader={({ section }) => (
          <View className="bg-gray-100 px-4 py-2 dark:bg-neutral-900">
            <Text className="font-bold text-blue-600">{section.title}</Text>
          </View>
        )}
        renderItem={({ item }) => (
          <View className="border-b border-gray-100 px-4 py-3 dark:border-neutral-800">
            <Text className="text-base text-black dark:text-white">
              {item.name}
            </Text>
            <Text className="text-sm text-gray-500 dark:text-gray-400">
              {item.phone}
            </Text>
          </View>
        )}
        stickySectionHeadersEnabled
        ListHeaderComponent={
          <Text className="p-4 text-3xl font-bold text-black dark:text-white">
            Contacts A–Z
          </Text>
        }
      />
    </SafeAreaView>
  );
}
```

**Explanation**

- `groupByInitial` turns a flat list into sections:
  - `Record<string, Contact[]>` means "an object whose keys are strings and whose values are arrays of contacts".
  - `contact.name[0].toUpperCase()` is the first letter.
  - `(groups[letter] ??= []).push(contact)` means: if `groups[letter]` doesn't exist yet, set it to an empty array, then push the contact into it.
  - `Object.keys(groups).sort()` gives the letters in order, and `map` turns each letter into `{ title, data }`.
- `SECTIONS` is computed **once**, outside the component, because the data doesn't change.
- `renderSectionHeader` receives `{ section }`, so `section.title` is the letter.
- `stickySectionHeadersEnabled` pins the current letter to the top as you scroll.

**Try:** add three contacts starting with a new letter to `contacts.ts` and watch a new section appear without changing the screen code.

---

## 15. Build 4: PhotoGrid

**File:** `lessons/module-03/PhotoGrid.tsx`

```tsx
import { FlatList, Text, useWindowDimensions } from "react-native";
import { Image } from "expo-image";
import { SafeAreaView } from "react-native-safe-area-context";

type Photo = { id: string; uri: string };

const PHOTOS: Photo[] = Array.from({ length: 60 }, (_, i) => ({
  id: String(i + 1),
  uri: `https://picsum.photos/seed/grid${i + 1}/300/300`,
}));

const COLUMNS = 3;
const GAP = 2;

export default function PhotoGrid() {
  const { width } = useWindowDimensions();
  const size = (width - GAP * (COLUMNS - 1)) / COLUMNS;

  return (
    <SafeAreaView className="flex-1 bg-white dark:bg-black">
      <FlatList
        data={PHOTOS}
        keyExtractor={(item) => item.id}
        numColumns={COLUMNS}
        columnWrapperStyle={{ gap: GAP }}
        contentContainerStyle={{ gap: GAP }}
        renderItem={({ item }) => (
          <Image
            source={{ uri: item.uri }}
            style={{ width: size, height: size }}
            contentFit="cover"
          />
        )}
        ListHeaderComponent={
          <Text className="p-4 text-3xl font-bold text-black dark:text-white">
            Photos ({PHOTOS.length})
          </Text>
        }
      />
    </SafeAreaView>
  );
}
```

**Explanation**

- `Array.from({ length: 60 }, (_, i) => ...)` builds 60 photo objects.
- `useWindowDimensions` gives the screen width. Each tile's size is the width minus the gaps, divided by the number of columns: `(width - GAP * (COLUMNS - 1)) / COLUMNS`. With 3 columns there are 2 gaps.
- `numColumns={3}` makes the grid. `columnWrapperStyle` spaces tiles in a row, `contentContainerStyle` spaces the rows.
- This list uses `style` props instead of classes because `gap` here comes from a constant and the values are numbers.
- Each `Image` has an exact width and height, so the layout never jumps while images load.

**Try:** change `COLUMNS` to 4. The tiles resize automatically. If you ever need to change columns while the screen is showing, give the `FlatList` a `key={COLUMNS}`, because `numColumns` can't change on a live list.

---

## 16. Challenges

1. **Back to top:** add a floating button to `PostFeed` that appears after scrolling down and jumps to the top (use a ref and `scrollToOffset`; for showing the button, look up the `onScroll` prop and `scrollEventThrottle={16}`).
2. **Search:** add a `TextInput` above `BasicList` that filters contacts by name as you type. Show a "No results" message in `ListEmptyComponent`.
3. **Horizontal stories:** at the top of `PostFeed`, add a horizontal `FlatList` of circular avatars. Put it inside `ListHeaderComponent`.
4. **Delete from the feed:** add a trash icon to `PostCard` that removes the post. Keep `PostCard` memoized.
5. **SectionList refresh:** add pull to refresh to `SectionedContacts` using `refreshing` and `onRefresh`.
6. **Remove `memo`:** take `memo` off `PostCard` and like a post. Check the terminal and count the re-renders. Put it back and compare.

---

## 17. Common errors

| Symptom | Cause and fix |
|---|---|
| List doesn't scroll or is cut off | The parent has no size. Add `flex-1` to the parent. |
| "VirtualizedLists should never be nested inside plain ScrollViews" | A `FlatList` is inside a vertical `ScrollView`. Use `ListHeaderComponent` instead. |
| Warning about missing keys | Add `keyExtractor`, and make sure ids are unique strings. |
| `renderItem` shows nothing or crashes | You wrote `(item) =>` instead of `({ item }) =>`. |
| Refresh spinner never stops | `refreshing` isn't set back to `false`. Use `finally`. |
| Infinite scroll loads the same page again and again | Missing guards, or `nextPage` isn't increasing. |
| `loadMore` gets an object instead of a boolean | You wrote `onEndReached={loadMore}`. Write `onEndReached={() => loadMore()}`. |
| Duplicate key warning after loading more | Page items share ids. Make ids unique across pages. |
| Whole list redraws on every like | `PostCard` isn't `memo`, or `renderItem`/callback is recreated each render. |
| Error about changing `numColumns` | Give the list a new `key` when columns change. |
| `contentContainerClassName` seems ignored | Use `contentContainerStyle` for that list instead. |
| Images jump around while loading | Give every image a fixed width and height. |

---

## 18. Self-check questions and answers

**Questions**

1. Why is `FlatList` better than `ScrollView` + `map` for long lists?
2. What are the three props every `FlatList` needs?
3. Why must the list's parent have a size?
4. What is `ListEmptyComponent` for?
5. Why write `onEndReached={() => loadMore()}`?
6. Name the three guards in `loadMore`.
7. Why do we reset the spinner in `finally`?
8. What does `React.memo` do, and why isn't it enough on its own here?
9. What does `useCallback` give you?
10. Why can't you change `numColumns` on a live list?

**Answers**

1. It only renders the items near the screen and recycles them, so it uses less memory and stays smooth.
2. `data`, `renderItem` and `keyExtractor`.
3. The list needs to know how much space it has to decide what to render and scroll. Without a size it may not scroll.
4. It shows a message (or spinner or error) when `data` is empty.
5. `onEndReached` passes an info object as the first argument. Calling `loadMore()` from an arrow avoids that object being treated as your `force` argument.
6. Don't run if loading (first load, refresh or more), if there is no more data, and if the last attempt failed (unless forced).
7. `finally` runs on success and on error, so the spinner always turns off.
8. It skips redrawing a component when its props haven't changed. It isn't enough alone because a new function each render makes the props look changed, so you also need `useCallback`.
9. It returns the same function between renders, so memoized children don't redraw because of a new function.
10. The grid layout is computed on first render, so you must rebuild the list by giving it a different `key`.

---

## 19. Checklist and Git

- [ ] Modules 1 and 2 are complete
- [ ] `fakeApi.ts` and `contacts.ts` are in `lessons/module-03/`
- [ ] BasicList works, including the empty state
- [ ] PostFeed loads, refreshes and loads more
- [ ] I tested all three error cases (first load, refresh, load more)
- [ ] I saw in the terminal that liking redraws one card only
- [ ] SectionedContacts shows sticky headers
- [ ] PhotoGrid shows 3 columns and I changed it to 4
- [ ] I can explain `memo` and `useCallback` in my own words
- [ ] I removed the `console.log` from `PostCard`
- [ ] Committed and pushed to GitHub

### Git

```bash
git add .
git commit -m "module-03: flatlist, sectionlist, feed with paging, photo grid"
git tag module-03-complete
git push
git push --tags
```

**Next:** Module 4, Navigation with Expo Router (stacks, tabs, dynamic routes, modals, protected routes).
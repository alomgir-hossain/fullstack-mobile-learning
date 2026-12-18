# Module 6: Animations and Device Features

**Save this file as:** `notes/module-06.md`
**Your practice code goes in:** `lessons/module-06/` (inside your source root, see Part 0)

**Before you start:** finish Module 5 and commit it. Several Module 4–5 files get small edits here.

**Versions (checked December 2026):** Expo SDK 58 uses **Reanimated 4** (it needs `react-native-worklets`) and **Gesture Handler 3**, which replaced the old `Gesture.Pan()` builder with **hooks** like `usePanGesture`. Most tutorials online still show the old APIs. Everything below uses the current ones.

**What you will learn:** Reanimated animations, gestures, a bottom sheet built from scratch, the permission flow, image picker, camera, location, local notifications, and how remote push notifications work.

**What you will build:** an animated like button, an animations playground, swipe-to-delete rows, a draggable bottom sheet, and demo screens for image picker, camera, location and notifications. Then you upgrade the "New post" modal with a photo and a location tag.

## Contents

0. Folder layout check (important)
1. Animation basics with Reanimated
2. Gestures with Gesture Handler
3. Permissions
4. Image picker
5. Camera
6. Location
7. Notifications
8. Build 1: install and root layout
9. Build 2: permission helper
10. Build 3: animated like button
11. Build 4: animations playground
12. Build 5: swipe to delete
13. Build 6: bottom sheet
14. Build 7: image picker demo
15. Build 8: camera demo
16. Build 9: location demo
17. Build 10: notifications
18. Build 11: upgrade the New post modal
19. Build 12: update the practice hub
20. Test script
21. Challenges
22. Common errors
23. Self-check questions and answers
24. Checklist and Git

---

## 0. Folder layout check (important)

While preparing this module I checked the current Expo docs. **The SDK 58 starter template puts your code inside a `src/` folder**: `src/app`, `src/components`, and so on. My Modules 1–5 wrote paths as if `app/` sat directly in the project root.

**The rule that makes both layouts work:**

> Call the folder that contains `app/` your **source root**. Keep `app/`, `components/`, `lib/` and `lessons/` **together, in the same source root**.

- If your project has `src/app`, the source root is `src/`. Everything I call `app/…`, `components/…`, `lib/…` or `lessons/…` lives under `src/`.
- If your project has `app/` at the project root, the source root is the project root.
- Run my `mkdir`, `echo` and `rm` commands **from the source root** (for example `cd src` first).
- Imports between those four folders (like `../../lib/api`) are the same in both layouts, because the folders move together.
- **The one import that changes** is `global.css`. If `global.css` sits in the project root and your source root is `src/`, then `import "../global.css"` in `app/_layout.tsx` becomes `import "../../global.css"`.
- Don't keep two copies of `app/` (one in the project root and one in `src/`). Delete the unused one.

**Check yours now.** From `practice/mobile`, run:

```bash
ls
ls src 2>/dev/null
```

If your Module 4–5 code works, your layout is already consistent and you don't need to change anything. If anything from earlier modules gave "unable to resolve" errors, this is the first thing to check, and you can send me the two `ls` outputs.

**Template notes for SDK 58:** the starter has the React Compiler turned on, and includes Reanimated and Gesture Handler already. With the compiler, Reanimated recommends reading and writing shared values with **`.get()` and `.set()`** instead of `.value`. This module uses `.get()` and `.set()`.

---

## 1. Animation basics with Reanimated

```bash
npx expo install react-native-reanimated react-native-worklets
```

### 1.1 Why Reanimated

React Native runs your JavaScript on one thread (the JS thread) and draws the screen on another (the UI thread). If an animation needs the JS thread for every frame, any busy JavaScript makes it stutter. Reanimated runs animation logic **on the UI thread**, so it stays smooth.

### 1.2 The three building blocks

```tsx
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withSpring,
} from "react-native-reanimated";

function Box() {
  const offset = useSharedValue(0);                       // 1. a shared value

  const style = useAnimatedStyle(() => ({                 // 2. a style that reads it
    transform: [{ translateX: offset.get() }],
  }));

  return (
    <>
      <Animated.View style={style} />                     // 3. an animated component
      <Button title="Move" onPress={() => offset.set(withSpring(100))} />
    </>
  );
}
```

1. **Shared value:** a box holding a number (or string, or object) that **both threads can read and write**. Changing it does **not** redraw the React component.
2. **Animated style:** a function that returns style values. It re-runs on the UI thread whenever a shared value it reads changes.
3. **Animated component:** `Animated.View`, `Animated.Text`, `Animated.Image`, `Animated.ScrollView`. Only these understand animated styles. A normal `View` ignores them.

**Why not `useState`?** `useState` redraws the whole component through React on every change, which is far too slow for 60 frames a second. Shared values skip React entirely.

### 1.3 Worklets

A **worklet** is a small JavaScript function that can run on the UI thread. Reanimated's Babel plugin turns the functions you pass to `useAnimatedStyle` and to gesture callbacks into worklets automatically. Two limits:

- A worklet can't call just any JavaScript function or `setState` directly.
- To call back into normal JavaScript, use **`scheduleOnRN`** from `react-native-worklets`:

```tsx
import { scheduleOnRN } from "react-native-worklets";

scheduleOnRN(setMounted, false);   // call setMounted(false) on the JS thread
```

(You'll find old code using `runOnJS` from Reanimated. In Reanimated 4 it's deprecated and replaced by `scheduleOnRN`.)

### 1.4 Animation functions

| Function | What it does |
|---|---|
| `withTiming(to, { duration, easing })` | moves to a value over a fixed time |
| `withSpring(to, { damping, stiffness, mass })` | physics-based spring; no fixed duration |
| `withSequence(a, b, c)` | runs animations one after another |
| `withRepeat(anim, times, reverse)` | repeats; `times = -1` repeats forever |
| `withDelay(ms, anim)` | waits, then runs |

Use `withTiming` for simple fades and color changes. Use `withSpring` for things that should feel physical: buttons, sheets, dragged items.

You can wrap a value: `offset.set(withSpring(100))` starts a spring to 100. A callback runs when it finishes:

```tsx
offset.set(withTiming(0, { duration: 200 }, (finished) => {
  if (finished) scheduleOnRN(doSomething);
}));
```

### 1.5 Interpolation

Map one range to another:

```tsx
import { interpolate, interpolateColor } from "react-native-reanimated";

interpolate(progress.get(), [0, 1], [0, 200]);                       // number
interpolateColor(progress.get(), [0, 1], ["#ef4444", "#22c55e"]);    // color
```

### 1.6 Entering, exiting and layout animations

Without any shared values, you can animate items that appear, disappear or move:

```tsx
import Animated, { FadeInDown, FadeOutRight, LinearTransition } from "react-native-reanimated";

<Animated.View entering={FadeInDown} exiting={FadeOutRight} layout={LinearTransition}>
```

- `entering` plays when the component mounts.
- `exiting` plays when it's removed.
- `layout` animates position changes when its siblings change (for example, a row moving up after the one above it is deleted).

### 1.7 Good habits

- Animate `transform` and `opacity` where you can. They're cheapest.
- Respect users who turn on **Reduce Motion**: `useReducedMotion()` from Reanimated tells you. Use shorter or no animations when it's `true`.
- Keep animations short (150–400 ms for most UI).

---

## 2. Gestures with Gesture Handler

```bash
npx expo install react-native-gesture-handler
```

### 2.1 Setup

Wrap the root of the app once in `GestureHandlerRootView` (Build 1). Gestures are only recognized inside it.

### 2.2 The hook API (Gesture Handler 3)

```tsx
import { GestureDetector, usePanGesture, useTapGesture } from "react-native-gesture-handler";

const pan = usePanGesture({
  onUpdate: (e) => {
    x.set(x.get() + e.changeX);      // change since the last event
  },
  onDeactivate: () => {
    x.set(withSpring(0));            // finger lifted
  },
});

<GestureDetector gesture={pan}>
  <Animated.View style={style} />
</GestureDetector>
```

- `GestureDetector` wraps **one child**, and that child should be an `Animated.View` (or another native view).
- Gesture hooks: `useTapGesture`, `usePanGesture`, `useLongPressGesture`, `usePinchGesture`, `useRotationGesture`, `useFlingGesture`.
- Callbacks (all auto-converted to worklets when Reanimated is installed):

| Callback | When |
|---|---|
| `onBegin` | a finger touched down, the gesture might start |
| `onActivate` | the gesture is recognized |
| `onUpdate` | while it is active (movement) |
| `onDeactivate` | an active gesture ended (called before `onFinalize`) |
| `onFinalize` | the gesture is completely over, successful or not |

- Event data for a pan: `translationX/Y` (total since the start) and `changeX/Y` (since the last event).
- Config for a tap: `numberOfTaps: 2` for a double tap. For a pan: `activeOffsetX: [-20, 20]` (only activate after moving 20 points sideways) and `failOffsetY: [-10, 10]` (fail if the finger moves 10 points up or down first). These two let a horizontal swipe coexist with a vertical list.
- **Combine** gestures with `useSimultaneousGestures(a, b)` (both at once) or `useCompetingGestures(a, b)` (first to activate wins).

### 2.3 Lists and gestures

When rows in a list have their own gestures, use the **`ScrollView` and `FlatList` exported by `react-native-gesture-handler`**. They take part in gesture recognition automatically, so the list scroll and the row swipe don't fight.

**Other ways:** Gesture Handler ships a ready-made `ReanimatedSwipeable` component for swipe actions. We build our own once so you understand how it works.

---

## 3. Permissions

Camera, photos, location and notifications all need the user's permission.

### 3.1 The model

Each permission request returns an object with:

| Field | Meaning |
|---|---|
| `granted` | `true` if allowed |
| `canAskAgain` | `false` after the user denied it and the system won't show the prompt again |
| `status` | `"granted"`, `"denied"` or `"undetermined"` |

### 3.2 The flow

1. **Check** the current status (no prompt shown).
2. If not granted and `canAskAgain` is `true`, **request** it (system prompt appears).
3. If the user denied and `canAskAgain` is `false`, the only way is **Settings**. Explain why you need it and offer to open Settings with `Linking.openSettings()`.

### 3.3 Good practice

- Ask **when the user taps the feature**, not at app launch. "Take photo" → camera prompt. A prompt out of nowhere gets denied.
- Say what you'll do with it before the system prompt.
- Handle denial gracefully. The rest of the app must keep working.
- Never block the whole app on one permission.

### 3.4 Permission text on real builds

In **Expo Go**, permission prompts use Expo Go's own texts. In your own build (Module 11), you set the text in `app.json` through each library's config plugin, and Apple reviewers read it. Example, for later:

```json
"plugins": [
  ["expo-camera", { "cameraPermission": "Mini Social uses the camera to take photos for your posts." }],
  ["expo-image-picker", { "photosPermission": "Mini Social lets you choose photos for your posts." }],
  ["expo-location", { "locationWhenInUsePermission": "Mini Social uses your location to tag your posts." }]
]
```

We write a reusable helper for the flow in Build 2.

---

## 4. Image picker

```bash
npx expo install expo-image-picker
```

```tsx
import * as ImagePicker from "expo-image-picker";

const result = await ImagePicker.launchImageLibraryAsync({
  mediaTypes: ["images"],
  allowsEditing: true,
  aspect: [4, 3],
  quality: 0.8,
});

if (!result.canceled) {
  const uri = result.assets[0].uri;
}
```

- It opens the **system photo picker**. For the photo library, no permission is needed.
- `mediaTypes` is an array: `["images"]`, `["videos"]`, or both.
- `result.canceled` is `true` if the user backed out. Otherwise `result.assets` is an array. Each asset has `uri`, `width`, `height`, `fileName`, `fileSize`.
- `quality` goes from 0 to 1. Lower means smaller files, which matters for uploads.
- To take a **new photo** with the system camera UI: `ImagePicker.launchCameraAsync({...})`. That **does** need camera permission: use `ImagePicker.useCameraPermissions()`.
- The `uri` points to a file in the app's cache. In Module 8 you upload that file to the server.

---

## 5. Camera

```bash
npx expo install expo-camera
```

When you want a camera **inside your own screen** (live preview, custom buttons), use `CameraView`:

```tsx
import { CameraView, useCameraPermissions } from "expo-camera";

const [permission, requestPermission] = useCameraPermissions();
const cameraRef = useRef<CameraView>(null);

<CameraView ref={cameraRef} style={{ flex: 1 }} facing="back" />

const photo = await cameraRef.current?.takePictureAsync({ quality: 0.7 });
// photo?.uri
```

- `useCameraPermissions()` returns `[permission, requestPermission]`. `permission` is `null` until the first check finishes.
- `facing` is `"back"` or `"front"`.
- **Image picker vs camera:** if you only need "take a photo", `launchCameraAsync` is simpler. Use `CameraView` when you need a custom camera UI.
- Simulators have no camera. Test on your phone.

---

## 6. Location

```bash
npx expo install expo-location
```

```tsx
import * as Location from "expo-location";

const { granted } = await Location.requestForegroundPermissionsAsync();

const position = await Location.getCurrentPositionAsync({
  accuracy: Location.Accuracy.Balanced,
});
position.coords.latitude;
position.coords.longitude;

const [place] = await Location.reverseGeocodeAsync({ latitude, longitude });
place?.city;   // "Dhaka"
```

- **Foreground** permission means "only while the app is open". That's what almost every app needs. Background location is much more sensitive and has strict store rules. We don't use it.
- `getCurrentPositionAsync` gets one reading. Accuracy levels trade battery for precision: `Lowest`, `Low`, `Balanced`, `High`, `Highest`. Start with `Balanced`.
- `reverseGeocodeAsync` turns coordinates into an address (city, country, street). It needs the internet and can fail, so wrap it in `try/catch`.
- `watchPositionAsync` gives continuous updates and returns a subscription. **Always call `subscription.remove()` in your effect cleanup.**
- Respect privacy: collect the minimum, say why, and never send a precise location you don't need.

---

## 7. Notifications

```bash
npx expo install expo-notifications
```

### 7.1 Two kinds

| | **Local notifications** | **Remote (push) notifications** |
|---|---|---|
| Sent by | the app itself, scheduled on the phone | your server, through Apple and Google |
| Works in Expo Go | **Yes** | **No** (needs a development build) |
| Examples | reminders, timers, "come back" nudges | chat messages, likes, news alerts |

The docs state that **remote push is unavailable in Expo Go from SDK 53**, while local notifications still work there. So in this module we build everything with local notifications and learn the remote flow conceptually. You do real push in Module 11 with a development build.

### 7.2 The pieces

```tsx
import * as Notifications from "expo-notifications";

// 1. What to do when a notification arrives while the app is open
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowBanner: true,
    shouldShowList: true,
    shouldPlaySound: false,
    shouldSetBadge: false,
  }),
});

// 2. Permission
const settings = await Notifications.requestPermissionsAsync();

// 3. Schedule one (trigger null = show right now)
await Notifications.scheduleNotificationAsync({
  content: { title: "Hi", body: "From the app", data: { url: "/post/3" } },
  trigger: {
    type: Notifications.SchedulableTriggerInputTypes.TIME_INTERVAL,
    seconds: 5,
  },
});

// 4. React when the user taps one
Notifications.addNotificationResponseReceivedListener((response) => { ... });
```

- **The handler** only decides what to show while the app is **in the foreground**. Without it, foreground notifications may not appear as you expect.
- **Android channels:** since Android 8 every notification belongs to a channel. On Android 13 and later, the permission prompt doesn't appear until at least one channel exists, so create one before asking.
- **Triggers:** `TIME_INTERVAL` (in N seconds), `DATE` (at a date), `DAILY` (every day at a time), `WEEKLY`, and more.
- **`data`** is a hidden payload. We put a `url` in it so tapping a notification can open the right screen.
- Remember the identifier that `scheduleNotificationAsync` returns if you want to cancel it later with `cancelScheduledNotificationAsync(id)`.

### 7.3 Opening a screen from a notification

Expo Router already maps URLs to screens, so a notification only needs to carry a URL. In the root layout we listen for taps and call `router.push(url)` (Build 10).

### 7.4 How remote push works (for later)

1. The app asks permission and gets a **push token** (`getExpoPushTokenAsync`), a string that identifies this phone and app.
2. The app sends that token to **your server**, which stores it with the user.
3. When something happens (a new like), your server sends a request to **Expo's push service** (or directly to Apple/Google) with the token and a message.
4. The service delivers it to the phone, even when the app is closed.

You need a development build, push credentials, and a server, which is why it comes after Modules 8–11.

---

## 8. Build 1: install and root layout

In `practice/mobile`:

```bash
npx expo install react-native-reanimated react-native-worklets react-native-gesture-handler expo-image-picker expo-camera expo-location expo-notifications expo-haptics
mkdir -p lessons/module-06
```

(Some of these are already in the starter. Installing again is harmless and makes sure the versions match your SDK.)

Then restart with a clean cache: `npx expo start --clear`.

**Edit `app/_layout.tsx`** (from Module 5). Add the import, and wrap the **whole returned tree** in `GestureHandlerRootView`:

```tsx
import { GestureHandlerRootView } from "react-native-gesture-handler";

// ...

export default function RootLayout() {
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

`GestureHandlerRootView` fills the screen by default (it has `flex: 1`). We update this file once more in Build 10 for notifications.

---

## 9. Build 2: permission helper

**File:** `lib/permissions.ts`

```ts
import { Alert, Linking } from "react-native";

type PermissionLike = {
  granted: boolean;
  canAskAgain: boolean;
};

function showSettingsAlert(name: string) {
  Alert.alert(
    `${name} permission needed`,
    `Please allow ${name.toLowerCase()} access for this app in Settings.`,
    [
      { text: "Cancel", style: "cancel" },
      { text: "Open Settings", onPress: () => Linking.openSettings() },
    ]
  );
}

export async function ensurePermission(
  current: PermissionLike | null,
  request: () => Promise<PermissionLike>,
  name: string
): Promise<boolean> {
  if (current?.granted) {
    return true;
  }

  if (current && !current.canAskAgain) {
    showSettingsAlert(name);
    return false;
  }

  const result = await request();
  if (result.granted) {
    return true;
  }

  if (!result.canAskAgain) {
    showSettingsAlert(name);
  }
  return false;
}
```

**Explanation**

- `PermissionLike` is just "the two fields we need". Every Expo permission response has both, so one helper works for camera, location and notifications.
- `ensurePermission(current, request, name)` follows the flow from Part 3.2:
  1. Already granted? Return `true`.
  2. Denied and can't ask again? Send the user to Settings.
  3. Otherwise show the system prompt. If they refuse for good, send them to Settings.
- `current` is `null` when the library hasn't checked yet (like `useCameraPermissions` on first render). Then we go straight to requesting.
- `request` is a **function** (not a call), so we only trigger the prompt when needed.
- `Linking.openSettings()` opens your app's page in the phone's Settings.

---

## 10. Build 3: animated like button

**File:** `components/AnimatedLikeButton.tsx`

```tsx
import { Pressable } from "react-native";
import Animated, {
  useAnimatedStyle,
  useSharedValue,
  withSequence,
  withSpring,
} from "react-native-reanimated";
import { Ionicons } from "@expo/vector-icons";
import * as Haptics from "expo-haptics";

type AnimatedLikeButtonProps = {
  liked: boolean;
  onToggle: () => void;
  size?: number;
};

export default function AnimatedLikeButton({
  liked,
  onToggle,
  size = 28,
}: AnimatedLikeButtonProps) {
  const scale = useSharedValue(1);

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ scale: scale.get() }],
  }));

  function handlePress() {
    Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);
    scale.set(withSequence(withSpring(1.4, { damping: 6 }), withSpring(1)));
    onToggle();
  }

  return (
    <Pressable onPress={handlePress} hitSlop={10}>
      <Animated.View style={animatedStyle}>
        <Ionicons
          name={liked ? "heart" : "heart-outline"}
          size={size}
          color={liked ? "#ef4444" : "#9ca3af"}
        />
      </Animated.View>
    </Pressable>
  );
}
```

**Explanation**

- `scale` is a shared value starting at 1 (normal size).
- `animatedStyle` reads `scale.get()` and applies it as a transform. Whenever `scale` changes, only this style updates, with no React redraw.
- `handlePress`:
  1. `Haptics.impactAsync(...)` gives a light vibration, which makes a tap feel real.
  2. `withSequence(withSpring(1.4, { damping: 6 }), withSpring(1))` pops up to 140% with a bouncy spring (low `damping` means more bounce), then settles to 100%.
  3. `onToggle()` tells the parent to change the liked state. The button doesn't own that state.
- The icon is wrapped in `Animated.View`, because the transform has to be on an animated component.

**Use it in `components/PostRow.tsx`.** Replace the inner heart `Pressable` with the new component.

Add the import:

```tsx
import AnimatedLikeButton from "./AnimatedLikeButton";
```

Replace this block:

```tsx
        <Pressable onPress={() => toggle(post.id)} hitSlop={10}>
          <Ionicons
            name={isFavorite ? "heart" : "heart-outline"}
            size={24}
            color={isFavorite ? "#ef4444" : "#9ca3af"}
          />
        </Pressable>
```

with:

```tsx
        <AnimatedLikeButton
          liked={isFavorite}
          onToggle={() => toggle(post.id)}
          size={24}
        />
```

The `Ionicons` import in `PostRow.tsx` becomes unused, so remove it. Tap hearts on the Home feed and feel the pop and the vibration.

---

## 11. Build 4: animations playground

**File:** `lessons/module-06/AnimationsDemo.tsx`

```tsx
import { useState } from "react";
import { ScrollView, Text, View, useColorScheme } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import Animated, {
  FadeInDown,
  FadeOutRight,
  LinearTransition,
  interpolateColor,
  useAnimatedStyle,
  useSharedValue,
  withRepeat,
  withSequence,
  withSpring,
  withTiming,
} from "react-native-reanimated";
import AppButton from "../../components/AppButton";
import AnimatedLikeButton from "../../components/AnimatedLikeButton";

function Section({ title, children }: { title: string; children: React.ReactNode }) {
  return (
    <View className="gap-3 rounded-2xl bg-white p-4 dark:bg-neutral-900">
      <Text className="text-lg font-bold text-black dark:text-white">{title}</Text>
      {children}
    </View>
  );
}

export default function AnimationsDemo() {
  const isDark = useColorScheme() === "dark";

  // 1. Spring
  const [right, setRight] = useState(false);
  const x = useSharedValue(0);
  const boxStyle = useAnimatedStyle(() => ({
    transform: [{ translateX: x.get() }],
  }));

  function moveBox() {
    const next = !right;
    setRight(next);
    x.set(withSpring(next ? 140 : 0, { damping: 12, stiffness: 120 }));
  }

  // 2. Shake
  const shakeX = useSharedValue(0);
  const shakeStyle = useAnimatedStyle(() => ({
    transform: [{ translateX: shakeX.get() }],
  }));

  function shake() {
    shakeX.set(
      withSequence(
        withTiming(-12, { duration: 50 }),
        withRepeat(withTiming(12, { duration: 100 }), 5, true),
        withTiming(0, { duration: 50 })
      )
    );
  }

  // 3. Progress with color
  const progress = useSharedValue(0);
  const barStyle = useAnimatedStyle(() => ({
    width: `${progress.get() * 100}%`,
    backgroundColor: interpolateColor(
      progress.get(),
      [0, 1],
      ["#ef4444", "#22c55e"]
    ),
  }));

  // 4. List with entering, exiting, layout
  const [items, setItems] = useState<number[]>([1, 2, 3]);
  const [nextId, setNextId] = useState(4);

  function addItem() {
    setItems((prev) => [nextId, ...prev]);
    setNextId((n) => n + 1);
  }

  // 5. Like button
  const [liked, setLiked] = useState(false);

  return (
    <SafeAreaView className="flex-1 bg-gray-100 dark:bg-black">
      <ScrollView contentContainerClassName="gap-4 p-4">
        <Text className="text-3xl font-bold text-black dark:text-white">
          Animations
        </Text>

        <Section title="1. Spring">
          <View className="h-14 justify-center">
            <Animated.View
              style={[
                { width: 56, height: 56, borderRadius: 12, backgroundColor: "#2563eb" },
                boxStyle,
              ]}
            />
          </View>
          <AppButton title="Move" onPress={moveBox} />
        </Section>

        <Section title="2. Sequence and repeat (shake)">
          <Animated.View
            style={[
              { height: 48, borderRadius: 12, backgroundColor: "#f97316" },
              shakeStyle,
            ]}
          />
          <AppButton title="Shake" variant="outline" onPress={shake} />
        </Section>

        <Section title="3. Interpolated color and width">
          <View
            style={{
              height: 16,
              borderRadius: 8,
              overflow: "hidden",
              backgroundColor: isDark ? "#262626" : "#e5e7eb",
            }}
          >
            <Animated.View style={[{ height: 16 }, barStyle]} />
          </View>
          <View className="flex-row gap-2">
            <View className="flex-1">
              <AppButton
                title="0%"
                variant="outline"
                onPress={() => progress.set(withTiming(0, { duration: 600 }))}
              />
            </View>
            <View className="flex-1">
              <AppButton
                title="50%"
                variant="outline"
                onPress={() => progress.set(withTiming(0.5, { duration: 600 }))}
              />
            </View>
            <View className="flex-1">
              <AppButton
                title="100%"
                variant="outline"
                onPress={() => progress.set(withTiming(1, { duration: 600 }))}
              />
            </View>
          </View>
        </Section>

        <Section title="4. Entering, exiting, layout">
          <AppButton title="Add item" onPress={addItem} />
          {items.map((n) => (
            <Animated.View
              key={n}
              entering={FadeInDown}
              exiting={FadeOutRight}
              layout={LinearTransition}
              style={{
                padding: 14,
                borderRadius: 12,
                backgroundColor: isDark ? "#262626" : "#f3f4f6",
              }}
            >
              <View className="flex-row items-center justify-between">
                <Text className="text-black dark:text-white">Item {n}</Text>
                <Text
                  className="text-red-500"
                  onPress={() => setItems((prev) => prev.filter((i) => i !== n))}
                >
                  Delete
                </Text>
              </View>
            </Animated.View>
          ))}
        </Section>

        <Section title="5. Like button">
          <View className="flex-row items-center gap-3">
            <AnimatedLikeButton
              liked={liked}
              onToggle={() => setLiked((l) => !l)}
              size={36}
            />
            <Text className="text-gray-500 dark:text-gray-400">
              {liked ? "Liked" : "Tap the heart"}
            </Text>
          </View>
        </Section>
      </ScrollView>
    </SafeAreaView>
  );
}
```

**Explanation**

*1. Spring.* `x` is a shared value. `moveBox` flips a boolean in React state (so we know which way to go) and starts a spring toward `140` or `0`. The box moves with no React redraw for each frame.

*2. Shake.* `withSequence` chains three animations: a quick jump to -12, then `withRepeat(..., 5, true)` swings to +12 and back 5 times (the `true` means it reverses each time), then back to 0.

*3. Progress.* One shared value (`progress`, 0 to 1) drives **two** style properties: the width (as a percentage string) and the color, through `interpolateColor`. Change the value once, both animate.

*4. List.* Each item is an `Animated.View` with all three props. When you add an item it fades in and slides down, when you delete one it fades out to the right, and the items below it glide up smoothly because of `layout={LinearTransition}`. The `key` must be stable (the item's id), as always.

*5. Like button* is the component you just built, used with plain `useState`.

*Style note:* animated views here use inline `style` (with `isDark` for colors) instead of `className`, because colors on animated components need to be plain values.

**Try:** change `damping` in the spring and watch the bounce change. Turn on **Reduce Motion** in your phone's accessibility settings. (Challenge 4 makes the app respect it.)

---

## 12. Build 5: swipe to delete

**File:** `lessons/module-06/SwipeToDelete.tsx`

```tsx
import { useState } from "react";
import { Text, View, useColorScheme, useWindowDimensions } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { GestureDetector, ScrollView, usePanGesture } from "react-native-gesture-handler";
import Animated, {
  FadeOut,
  LinearTransition,
  useAnimatedStyle,
  useSharedValue,
  withSpring,
  withTiming,
} from "react-native-reanimated";
import { scheduleOnRN } from "react-native-worklets";

type SwipeRowProps = {
  title: string;
  onDelete: () => void;
};

function SwipeRow({ title, onDelete }: SwipeRowProps) {
  const { width } = useWindowDimensions();
  const isDark = useColorScheme() === "dark";
  const translateX = useSharedValue(0);

  const pan = usePanGesture({
    activeOffsetX: [-20, 20],
    failOffsetY: [-10, 10],
    onUpdate: (event) => {
      translateX.set(Math.min(0, translateX.get() + event.changeX));
    },
    onDeactivate: () => {
      if (translateX.get() < -width * 0.35) {
        translateX.set(
          withTiming(-width, { duration: 180 }, (finished) => {
            if (finished) {
              scheduleOnRN(onDelete);
            }
          })
        );
      } else {
        translateX.set(withSpring(0));
      }
    },
  });

  const rowStyle = useAnimatedStyle(() => ({
    transform: [{ translateX: translateX.get() }],
  }));

  return (
    <Animated.View
      layout={LinearTransition}
      exiting={FadeOut}
      style={{ backgroundColor: "#ef4444", borderRadius: 12, overflow: "hidden" }}
    >
      <View
        style={{
          position: "absolute",
          top: 0,
          bottom: 0,
          right: 16,
          justifyContent: "center",
        }}
      >
        <Text className="font-bold text-white">Delete</Text>
      </View>

      <GestureDetector gesture={pan}>
        <Animated.View
          style={[
            { padding: 18, backgroundColor: isDark ? "#171717" : "#ffffff" },
            rowStyle,
          ]}
        >
          <Text className="text-base text-black dark:text-white">{title}</Text>
        </Animated.View>
      </GestureDetector>
    </Animated.View>
  );
}

export default function SwipeToDelete() {
  const [items, setItems] = useState(() =>
    Array.from({ length: 8 }, (_, i) => ({
      id: String(i + 1),
      title: `Swipe me left ${i + 1}`,
    }))
  );

  return (
    <SafeAreaView className="flex-1 bg-gray-100 dark:bg-black">
      <Text className="p-4 text-3xl font-bold text-black dark:text-white">
        Swipe to delete
      </Text>
      <ScrollView contentContainerStyle={{ gap: 8, paddingHorizontal: 16, paddingBottom: 32 }}>
        {items.map((item) => (
          <SwipeRow
            key={item.id}
            title={item.title}
            onDelete={() =>
              setItems((prev) => prev.filter((i) => i.id !== item.id))
            }
          />
        ))}
        {items.length === 0 ? (
          <Text className="mt-10 text-center text-gray-500 dark:text-gray-400">
            All gone. Leave and come back to reset.
          </Text>
        ) : null}
      </ScrollView>
    </SafeAreaView>
  );
}
```

**Explanation**

*The layers.* Each row is two layers: a red background with "Delete" text underneath, and the white row on top that slides left, revealing the red.

*The gesture:*

- `activeOffsetX: [-20, 20]` and `failOffsetY: [-10, 10]` mean "start only after 20 points of sideways movement, and give up if the finger moves 10 points up or down first". That is how vertical scrolling and horizontal swiping share the same area.
- `onUpdate`: add the finger's `changeX` to the position, but `Math.min(0, ...)` stops the row from moving **right** of its starting point. This runs on the UI thread, so it follows your finger with no lag.
- `onDeactivate` (finger lifted):
  - If the row was dragged **past 35% of the screen width**, slide it fully off-screen with `withTiming`. In the completion callback, `if (finished)` guards against interrupted animations, and `scheduleOnRN(onDelete)` calls your React function on the JS thread so it can remove the item from state.
  - Otherwise spring back to 0.

*Why `scheduleOnRN`.* The gesture callbacks run as worklets on the UI thread. `onDelete` calls `setItems`, which is a React function. It must run on the JavaScript thread, and `scheduleOnRN` is the bridge.

*Removal animation.* When the item leaves the array, `exiting={FadeOut}` fades the row, and `layout={LinearTransition}` makes the rows below slide up instead of jumping.

*The list.* We import `ScrollView` from `react-native-gesture-handler`, **not** from `react-native`. As explained in Part 2.3, that version cooperates with the row gestures.

---

## 13. Build 6: bottom sheet

A sheet that slides up, follows your finger, and closes when dragged far enough. We build it ourselves so you understand how the popular libraries work.

**File:** `components/BottomSheet.tsx`

```tsx
import { ReactNode, useEffect, useState } from "react";
import { Pressable, StyleSheet, View, useColorScheme } from "react-native";
import { GestureDetector, usePanGesture } from "react-native-gesture-handler";
import Animated, {
  interpolate,
  useAnimatedStyle,
  useSharedValue,
  withSpring,
  withTiming,
} from "react-native-reanimated";
import { useSafeAreaInsets } from "react-native-safe-area-context";
import { scheduleOnRN } from "react-native-worklets";

type BottomSheetProps = {
  visible: boolean;
  onClose: () => void;
  height?: number;
  children: ReactNode;
};

export default function BottomSheet({
  visible,
  onClose,
  height = 320,
  children,
}: BottomSheetProps) {
  const insets = useSafeAreaInsets();
  const isDark = useColorScheme() === "dark";
  const sheetHeight = height + insets.bottom;

  const [mounted, setMounted] = useState(visible);
  const translateY = useSharedValue(sheetHeight);

  useEffect(() => {
    if (visible) {
      setMounted(true);
      translateY.set(withSpring(0, { damping: 20 }));
    } else {
      translateY.set(
        withTiming(sheetHeight, { duration: 220 }, (finished) => {
          if (finished) {
            scheduleOnRN(setMounted, false);
          }
        })
      );
    }
  }, [visible, sheetHeight, translateY]);

  const pan = usePanGesture({
    onUpdate: (event) => {
      translateY.set(Math.max(0, translateY.get() + event.changeY));
    },
    onDeactivate: () => {
      if (translateY.get() > sheetHeight * 0.35) {
        scheduleOnRN(onClose);
      } else {
        translateY.set(withSpring(0));
      }
    },
  });

  const sheetStyle = useAnimatedStyle(() => ({
    transform: [{ translateY: translateY.get() }],
  }));

  const backdropStyle = useAnimatedStyle(() => ({
    opacity: interpolate(translateY.get(), [0, sheetHeight], [0.5, 0]),
  }));

  if (!mounted) {
    return null;
  }

  return (
    <View style={[StyleSheet.absoluteFill, { pointerEvents: "box-none" }]}>
      <Animated.View
        style={[StyleSheet.absoluteFill, { backgroundColor: "#000000" }, backdropStyle]}
      >
        <Pressable style={StyleSheet.absoluteFill} onPress={onClose} />
      </Animated.View>

      <GestureDetector gesture={pan}>
        <Animated.View
          style={[
            {
              position: "absolute",
              left: 0,
              right: 0,
              bottom: 0,
              height: sheetHeight,
              borderTopLeftRadius: 24,
              borderTopRightRadius: 24,
              paddingBottom: insets.bottom,
              backgroundColor: isDark ? "#171717" : "#ffffff",
            },
            sheetStyle,
          ]}
        >
          <View className="items-center py-3">
            <View className="h-1.5 w-12 rounded-full bg-gray-300 dark:bg-neutral-600" />
          </View>
          <View className="flex-1 px-4">{children}</View>
        </Animated.View>
      </GestureDetector>
    </View>
  );
}
```

**Explanation**

*Props.* The parent controls `visible` and gives an `onClose`. The sheet never closes itself directly. It **asks** the parent to close, and the parent flips `visible`. This "controlled component" pattern is the same as a controlled input.

*Position.* `translateY` is how far down the sheet is pushed. `0` means fully open, `sheetHeight` means fully hidden below the screen. `insets.bottom` (from `useSafeAreaInsets`) adds room for the home indicator.

*Mounting.* We can't just remove the sheet when `visible` becomes false, or there'd be no closing animation. So:

- `mounted` state keeps it in the tree until the closing animation finishes.
- Opening: set `mounted` to true, then spring `translateY` to 0.
- Closing: animate `translateY` down, and when `finished`, call `scheduleOnRN(setMounted, false)` to remove it. (Note `scheduleOnRN(fn, argument)`: it can pass arguments.)

*Dragging.* `onUpdate` moves the sheet with the finger but never above its open position (`Math.max(0, ...)`). When released (`onDeactivate`), if it's been dragged more than 35% down, we call `onClose` (through `scheduleOnRN`), which flips `visible`, so the effect animates it away from its current position. Otherwise it springs back to open.

*Backdrop.* The dark layer's opacity is **interpolated from the sheet's position**: fully open means 50% black, hidden means 0. Drag the sheet and the backdrop fades in step with it. Tapping the backdrop closes the sheet.

*Overlay.* The container is `absoluteFill` with `pointerEvents: "box-none"`, meaning the container itself ignores touches but its children (backdrop and sheet) still receive them.

**File:** `lessons/module-06/BottomSheetDemo.tsx`

```tsx
import { useState } from "react";
import { Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import AppButton from "../../components/AppButton";
import BottomSheet from "../../components/BottomSheet";

const OPTIONS = ["Share", "Copy link", "Save", "Report"];

export default function BottomSheetDemo() {
  const [open, setOpen] = useState(false);
  const [last, setLast] = useState("nothing yet");

  return (
    <SafeAreaView className="flex-1 bg-white dark:bg-black">
      <View className="flex-1 justify-center gap-4 p-6">
        <Text className="text-3xl font-bold text-black dark:text-white">
          Bottom sheet
        </Text>
        <Text className="text-gray-500 dark:text-gray-400">
          You chose: {last}
        </Text>
        <AppButton title="Open sheet" onPress={() => setOpen(true)} />
      </View>

      <BottomSheet visible={open} onClose={() => setOpen(false)} height={300}>
        <Text className="mb-3 text-xl font-bold text-black dark:text-white">
          Post options
        </Text>
        {OPTIONS.map((option) => (
          <Text
            key={option}
            onPress={() => {
              setLast(option);
              setOpen(false);
            }}
            className="border-b border-gray-200 py-3 text-lg text-black dark:border-neutral-800 dark:text-white"
          >
            {option}
          </Text>
        ))}
      </BottomSheet>
    </SafeAreaView>
  );
}
```

**Explanation:** the sheet is rendered as the **last child** of the screen, so it sits on top. Choosing an option or tapping the backdrop flips `open` to `false`.

**Other ways:** the popular library `@gorhom/bottom-sheet` offers snap points, scrollable content and keyboard handling. Before you install any third-party animation library, check that its current version supports Reanimated 4 and your SDK.

---

## 14. Build 7: image picker demo

**File:** `lessons/module-06/ImagePickerDemo.tsx`

```tsx
import { useState } from "react";
import { Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { Image } from "expo-image";
import * as ImagePicker from "expo-image-picker";
import AppButton from "../../components/AppButton";
import { ensurePermission } from "../../lib/permissions";

export default function ImagePickerDemo() {
  const [uri, setUri] = useState<string | null>(null);
  const [info, setInfo] = useState("");
  const [cameraPermission, requestCameraPermission] = ImagePicker.useCameraPermissions();

  function handleResult(result: ImagePicker.ImagePickerResult) {
    if (result.canceled) {
      return;
    }
    const asset = result.assets[0];
    setUri(asset.uri);
    setInfo(`${asset.width} x ${asset.height}`);
  }

  async function pickFromLibrary() {
    const result = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ["images"],
      allowsEditing: true,
      aspect: [4, 3],
      quality: 0.8,
    });
    handleResult(result);
  }

  async function takePhoto() {
    const allowed = await ensurePermission(
      cameraPermission,
      requestCameraPermission,
      "Camera"
    );
    if (!allowed) {
      return;
    }

    const result = await ImagePicker.launchCameraAsync({
      allowsEditing: true,
      aspect: [4, 3],
      quality: 0.8,
    });
    handleResult(result);
  }

  return (
    <SafeAreaView className="flex-1 bg-white dark:bg-black">
      <View className="flex-1 gap-4 p-4">
        <Text className="text-3xl font-bold text-black dark:text-white">
          Image picker
        </Text>

        {uri ? (
          <View className="gap-2">
            <Image
              source={{ uri }}
              style={{ width: "100%", aspectRatio: 4 / 3, borderRadius: 16 }}
              contentFit="cover"
            />
            <Text className="text-gray-500 dark:text-gray-400">{info}</Text>
            <AppButton
              title="Remove"
              variant="outline"
              onPress={() => {
                setUri(null);
                setInfo("");
              }}
            />
          </View>
        ) : (
          <View className="h-48 items-center justify-center rounded-2xl bg-gray-100 dark:bg-neutral-900">
            <Text className="text-gray-500 dark:text-gray-400">No image yet</Text>
          </View>
        )}

        <AppButton title="Choose from library" onPress={pickFromLibrary} />
        <AppButton title="Take a photo" variant="outline" onPress={takePhoto} />
      </View>
    </SafeAreaView>
  );
}
```

**Explanation**

- **Library:** no permission step. We call `launchImageLibraryAsync` with `mediaTypes: ["images"]`, an editing crop, and `quality: 0.8` to keep files smaller.
- **Camera:** `ImagePicker.useCameraPermissions()` gives `[permission, request]`. We pass both into our `ensurePermission` helper, which runs the full permission flow.
- `handleResult` is shared. It ignores cancellations (`result.canceled`), and reads the first asset's `uri`, `width` and `height`.
- The preview `Image` uses `width: "100%"` and `aspectRatio: 4 / 3`. Giving an image one dimension plus an aspect ratio is a clean way to size it.
- `ImagePicker.ImagePickerResult` is the library's result type.

**Test the permission flow:** tap "Take a photo" and **deny**. Tap it again. On iOS the second tap goes straight to the Settings alert, because `canAskAgain` is now `false`.

---

## 15. Build 8: camera demo

**File:** `lessons/module-06/CameraDemo.tsx`

```tsx
import { useRef, useState } from "react";
import { Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { Image } from "expo-image";
import { CameraType, CameraView, useCameraPermissions } from "expo-camera";
import AppButton from "../../components/AppButton";
import { ensurePermission } from "../../lib/permissions";

export default function CameraDemo() {
  const [permission, requestPermission] = useCameraPermissions();
  const [facing, setFacing] = useState<CameraType>("back");
  const [photoUri, setPhotoUri] = useState<string | null>(null);
  const [busy, setBusy] = useState(false);
  const cameraRef = useRef<CameraView>(null);

  if (!permission) {
    return <View className="flex-1 bg-white dark:bg-black" />;
  }

  if (!permission.granted) {
    return (
      <SafeAreaView className="flex-1 justify-center gap-4 bg-white p-6 dark:bg-black">
        <Text className="text-2xl font-bold text-black dark:text-white">
          Camera access
        </Text>
        <Text className="text-gray-500 dark:text-gray-400">
          We use the camera so you can take photos for your posts. Nothing is
          uploaded without your say-so.
        </Text>
        <AppButton
          title="Allow camera"
          onPress={() => ensurePermission(permission, requestPermission, "Camera")}
        />
      </SafeAreaView>
    );
  }

  async function capture() {
    if (busy) return;
    setBusy(true);
    try {
      const photo = await cameraRef.current?.takePictureAsync({ quality: 0.7 });
      if (photo) {
        setPhotoUri(photo.uri);
      }
    } finally {
      setBusy(false);
    }
  }

  if (photoUri) {
    return (
      <SafeAreaView className="flex-1 gap-4 bg-white p-4 dark:bg-black">
        <Image
          source={{ uri: photoUri }}
          style={{ flex: 1, borderRadius: 16 }}
          contentFit="cover"
        />
        <AppButton title="Retake" onPress={() => setPhotoUri(null)} />
      </SafeAreaView>
    );
  }

  return (
    <View className="flex-1 bg-black">
      <CameraView ref={cameraRef} style={{ flex: 1 }} facing={facing} />
      <SafeAreaView
        edges={["bottom"]}
        className="absolute bottom-0 left-0 right-0 flex-row gap-3 p-4"
      >
        <View className="flex-1">
          <AppButton
            title="Flip"
            variant="outline"
            onPress={() => setFacing((f) => (f === "back" ? "front" : "back"))}
          />
        </View>
        <View className="flex-1">
          <AppButton
            title={busy ? "..." : "Capture"}
            onPress={capture}
            disabled={busy}
          />
        </View>
      </SafeAreaView>
    </View>
  );
}
```

**Explanation**

- **Three states from one permission object**, handled with early returns:
  1. `permission` is `null` (still checking): show an empty screen.
  2. Not granted: explain **why** and offer a button. The button runs the whole flow (prompt or Settings).
  3. Granted: show the camera.
- `facing` state toggles `"back"` and `"front"`. `CameraType` is the library's type for those two strings.
- `cameraRef` points to the `CameraView`. `takePictureAsync({ quality: 0.7 })` captures a photo and returns an object with `uri`.
- `busy` stops double-taps while the photo is being taken, and `finally` always resets it.
- After a capture, `photoUri` is set and the screen shows a preview with a "Retake" button.
- The control buttons are laid over the camera with `absolute` positioning. The outline-style Flip button text is blue, which stays readable on most backgrounds. You can restyle it in a challenge.

**Test on a real phone.** Simulators have no camera.

---

## 16. Build 9: location demo

**File:** `lessons/module-06/LocationDemo.tsx`

```tsx
import { useEffect, useState } from "react";
import { Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import * as Location from "expo-location";
import AppButton from "../../components/AppButton";
import { ensurePermission } from "../../lib/permissions";

type Coords = { latitude: number; longitude: number };

export default function LocationDemo() {
  const [coords, setCoords] = useState<Coords | null>(null);
  const [place, setPlace] = useState("");
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");
  const [watching, setWatching] = useState(false);

  async function ensureLocationPermission() {
    const current = await Location.getForegroundPermissionsAsync();
    return ensurePermission(
      current,
      Location.requestForegroundPermissionsAsync,
      "Location"
    );
  }

  async function getLocation() {
    setError("");
    setLoading(true);
    try {
      if (!(await ensureLocationPermission())) {
        return;
      }

      const position = await Location.getCurrentPositionAsync({
        accuracy: Location.Accuracy.Balanced,
      });
      const next = {
        latitude: position.coords.latitude,
        longitude: position.coords.longitude,
      };
      setCoords(next);

      try {
        const [address] = await Location.reverseGeocodeAsync(next);
        setPlace([address?.city, address?.country].filter(Boolean).join(", "));
      } catch {
        setPlace("");
      }
    } catch {
      setError("Couldn't get your location. Check that location services are on.");
    } finally {
      setLoading(false);
    }
  }

  async function toggleWatching() {
    if (watching) {
      setWatching(false);
      return;
    }
    if (await ensureLocationPermission()) {
      setWatching(true);
    }
  }

  useEffect(() => {
    if (!watching) return;

    let cancelled = false;
    let subscription: Location.LocationSubscription | undefined;

    Location.watchPositionAsync(
      { accuracy: Location.Accuracy.Balanced, distanceInterval: 10 },
      (location) => {
        setCoords({
          latitude: location.coords.latitude,
          longitude: location.coords.longitude,
        });
      }
    ).then((sub) => {
      if (cancelled) {
        sub.remove();
      } else {
        subscription = sub;
      }
    });

    return () => {
      cancelled = true;
      subscription?.remove();
    };
  }, [watching]);

  return (
    <SafeAreaView className="flex-1 bg-white dark:bg-black">
      <View className="flex-1 gap-4 p-4">
        <Text className="text-3xl font-bold text-black dark:text-white">
          Location
        </Text>

        <View className="gap-1 rounded-2xl bg-gray-100 p-4 dark:bg-neutral-900">
          <Text className="text-black dark:text-white">
            Latitude: {coords ? coords.latitude.toFixed(5) : "-"}
          </Text>
          <Text className="text-black dark:text-white">
            Longitude: {coords ? coords.longitude.toFixed(5) : "-"}
          </Text>
          <Text className="text-black dark:text-white">
            Place: {place || "-"}
          </Text>
        </View>

        {error ? <Text className="text-red-500">{error}</Text> : null}

        <AppButton
          title={loading ? "Getting location..." : "Get my location"}
          onPress={getLocation}
          disabled={loading}
        />
        <AppButton
          title={watching ? "Stop watching" : "Watch my location"}
          variant="outline"
          onPress={toggleWatching}
        />
        <Text className="text-sm text-gray-500 dark:text-gray-400">
          Watching updates every time you move about 10 meters. Walk around to
          see it change.
        </Text>
      </View>
    </SafeAreaView>
  );
}
```

**Explanation**

- Location has no permission hook here, so `ensureLocationPermission` first **checks** the current status with `getForegroundPermissionsAsync()`, then calls our helper with the request function.
- `getLocation` (one-time reading):
  - `try / catch / finally` around the whole thing, so errors show a message and `loading` always resets.
  - The early `return` inside `try` still runs `finally`.
  - **Reverse geocoding is a separate `try`**, because it can fail on its own (no internet) while the coordinates are still valid. A failure there only leaves `place` empty.
  - `.filter(Boolean)` removes missing parts before `.join(", ")`, so you never get "undefined, Bangladesh".
- **Watching** (continuous updates):
  - It lives in an effect that depends on `watching`.
  - `watchPositionAsync` returns a Promise of a subscription. If the screen closes **before** that Promise resolves, `cancelled` is already `true`, and we remove the subscription as soon as it arrives. Otherwise we keep it and remove it in cleanup. This is the same race-safe cleanup pattern as the post detail screen in Module 4.
  - `distanceInterval: 10` means updates only after moving about 10 meters, which saves battery.
- Coordinates show 5 decimals (`toFixed(5)`), about 1 meter of precision.

**Test:** run it indoors and outdoors. Turn off Location Services in your phone settings and tap the button to see the error path.

---

## 17. Build 10: notifications

First a helper file, then the root layout, then the demo screen.

**File:** `lib/notifications.ts`

```ts
import { Platform } from "react-native";
import * as Notifications from "expo-notifications";
import { ensurePermission } from "./permissions";

Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowBanner: true,
    shouldShowList: true,
    shouldPlaySound: false,
    shouldSetBadge: false,
  }),
});

export async function ensureNotificationPermission() {
  if (Platform.OS === "android") {
    await Notifications.setNotificationChannelAsync("default", {
      name: "Default",
      importance: Notifications.AndroidImportance.DEFAULT,
    });
  }

  const current = await Notifications.getPermissionsAsync();
  return ensurePermission(
    current,
    Notifications.requestPermissionsAsync,
    "Notifications"
  );
}

export async function scheduleInSeconds(
  title: string,
  body: string,
  seconds: number,
  url?: string
) {
  return Notifications.scheduleNotificationAsync({
    content: { title, body, data: url ? { url } : {} },
    trigger: {
      type: Notifications.SchedulableTriggerInputTypes.TIME_INTERVAL,
      seconds,
    },
  });
}

export async function showNow(title: string, body: string, url?: string) {
  return Notifications.scheduleNotificationAsync({
    content: { title, body, data: url ? { url } : {} },
    trigger: null,
  });
}

export async function scheduleDaily(title: string, body: string, hour: number, minute: number) {
  return Notifications.scheduleNotificationAsync({
    content: { title, body },
    trigger: {
      type: Notifications.SchedulableTriggerInputTypes.DAILY,
      hour,
      minute,
    },
  });
}
```

**Explanation**

- `setNotificationHandler` at the **top level of the file** runs once when the file is first imported. It makes foreground notifications show a banner and appear in the list, with no sound.
- `ensureNotificationPermission`:
  - On Android it first creates a channel named `default`. On Android 13+ the permission prompt only appears once a channel exists.
  - Then it checks the current permission and uses our `ensurePermission` helper.
- `scheduleInSeconds` is a one-time notification after N seconds, with an optional `url` stored in `data`.
- `showNow` uses `trigger: null`, which means "immediately".
- `scheduleDaily` repeats every day at a given time.
- Each schedule function **returns the identifier**, so callers can cancel it.

**Edit `app/_layout.tsx` again.** Add these imports at the top:

```tsx
import * as Notifications from "expo-notifications";
import { Href, router } from "expo-router";
import "../lib/notifications";
```

(`Stack` and `SplashScreen` are already imported from `expo-router`. Just add `Href` and `router` to the same import line if you prefer.)

Add this hook above `RootLayout`:

```tsx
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
```

and call it as the first line inside `RootLayout`:

```tsx
export default function RootLayout() {
  useNotificationObserver();

  useEffect(() => {
    // ...AppState listener from Module 5
  }, []);
  // ...
}
```

**Explanation of the hook**

- When the user **taps a notification**, we read the `url` from its hidden `data` and navigate there with `router.push`. This is Expo Router's deep linking at work: a URL is all it needs.
- `getLastNotificationResponse()` handles the case where the app was **closed** and the tap **launched** it. The listener handles taps while the app is running or in the background.
- `clearLastNotificationResponse()` stops the same tap from redirecting again later.
- `url as Href` tells TypeScript to trust the string. The URL comes from data at runtime, so TypeScript can't verify it against your routes.
- If the user is signed out, the protected-route guards decide where they actually end up.

**File:** `lessons/module-06/NotificationsDemo.tsx`

```tsx
import { useState } from "react";
import { Alert, ScrollView, Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import * as Notifications from "expo-notifications";
import AppButton from "../../components/AppButton";
import {
  ensureNotificationPermission,
  scheduleDaily,
  scheduleInSeconds,
  showNow,
} from "../../lib/notifications";

export default function NotificationsDemo() {
  const [scheduled, setScheduled] = useState<Notifications.NotificationRequest[]>([]);

  async function refresh() {
    setScheduled(await Notifications.getAllScheduledNotificationsAsync());
  }

  async function withPermission(action: () => Promise<unknown>) {
    if (!(await ensureNotificationPermission())) {
      return;
    }
    await action();
    await refresh();
  }

  return (
    <SafeAreaView className="flex-1 bg-white dark:bg-black">
      <ScrollView contentContainerClassName="gap-3 p-4">
        <Text className="text-3xl font-bold text-black dark:text-white">
          Notifications
        </Text>
        <Text className="text-gray-500 dark:text-gray-400">
          These are local notifications, so they work in Expo Go. After you
          schedule one, press the home button so the app is in the background,
          then wait. Tap the notification to open post 3.
        </Text>

        <AppButton
          title="Show one now"
          onPress={() =>
            withPermission(() => showNow("Hello", "Shown immediately"))
          }
        />
        <AppButton
          title="In 5 seconds (opens post 3)"
          onPress={() =>
            withPermission(() =>
              scheduleInSeconds("Post of the day", "Tap to read post 3", 5, "/post/3")
            )
          }
        />
        <AppButton
          title="Every day at 9:00"
          variant="outline"
          onPress={() =>
            withPermission(async () => {
              await scheduleDaily("Good morning", "Check what's new", 9, 0);
              Alert.alert("Scheduled", "A daily reminder at 9:00 was added.");
            })
          }
        />
        <AppButton
          title="Cancel all scheduled"
          variant="outline"
          onPress={async () => {
            await Notifications.cancelAllScheduledNotificationsAsync();
            await refresh();
          }}
        />
        <AppButton title="Refresh list" variant="outline" onPress={refresh} />

        <View className="gap-2 rounded-2xl bg-gray-100 p-4 dark:bg-neutral-900">
          <Text className="font-bold text-black dark:text-white">
            Scheduled ({scheduled.length})
          </Text>
          {scheduled.map((request) => (
            <Text key={request.identifier} className="text-gray-600 dark:text-gray-300">
              {request.content.title ?? "(no title)"}
            </Text>
          ))}
        </View>
      </ScrollView>
    </SafeAreaView>
  );
}
```

**Explanation**

- `withPermission(action)` wraps every button: ask for permission first, then run the action, then refresh the list of scheduled notifications. One place for the permission logic.
- `Notifications.getAllScheduledNotificationsAsync()` lists what's waiting. Each has an `identifier` (used as the React `key`) and its `content`.
- "In 5 seconds" stores `url: "/post/3"` in the data. The observer in the root layout turns a tap into `router.push("/post/3")`.
- The daily reminder stays scheduled until you cancel it, even across restarts. **Cancel it** when you're done testing.
- **Foreground behavior:** if you leave the app open, the banner still appears because of our handler. To test the tap-to-open path, put the app in the background first.

**Remote push (not yet):** to try real push notifications you need a development build. You do that in Module 11, after the server exists.

---

## 18. Build 11: upgrade the New post modal

We add a photo and a location tag to the modal from Module 5. They're **previewed only**. In Module 8 you build the upload so they're saved with the post.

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
import { createPost } from "../lib/postsApi";
import { ApiPost } from "../lib/types";

export default function NewPost() {
  const queryClient = useQueryClient();
  const [title, setTitle] = useState("");
  const [body, setBody] = useState("");
  const [photoUri, setPhotoUri] = useState<string | null>(null);
  const [place, setPlace] = useState<string | null>(null);
  const [locating, setLocating] = useState(false);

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

  async function pickPhoto() {
    const result = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ["images"],
      allowsEditing: true,
      aspect: [4, 3],
      quality: 0.8,
    });
    if (!result.canceled) {
      setPhotoUri(result.assets[0].uri);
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
    mutation.mutate({ title: title.trim(), body: body.trim(), userId: 1 });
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

      {photoUri ? (
        <View>
          <Image
            source={{ uri: photoUri }}
            style={{ width: "100%", aspectRatio: 4 / 3, borderRadius: 12 }}
            contentFit="cover"
          />
          <Pressable
            onPress={() => setPhotoUri(null)}
            className="absolute right-2 top-2 rounded-full bg-black/60 px-3 py-1"
          >
            <Text className="text-white">Remove</Text>
          </Pressable>
        </View>
      ) : null}

      <View className="flex-row gap-3">
        <View className="flex-1">
          <AppButton
            title={photoUri ? "Change photo" : "Add photo"}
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

      <Text className="text-sm text-gray-500 dark:text-gray-400">
        The photo and location are only previewed for now. In Module 8 we upload
        them to your own server.
      </Text>
    </ScrollView>
  );
}
```

**Explanation**

- Everything from Module 5 (mutation, cache update, error text, disabled states) is unchanged. The additions are `photoUri`, `place`, `locating`, `pickPhoto` and `tagLocation`.
- The modal is now a `ScrollView` so the content scrolls when the keyboard is open. `keyboardShouldPersistTaps="handled"` lets buttons work while it is.
- The photo preview has a "Remove" chip positioned over its corner (`absolute right-2 top-2`). The wrapper `View` is the positioning parent.
- `tagLocation` reuses `ensurePermission`. `Location.reverseGeocodeAsync(position.coords)` accepts the coordinates object directly.
- The location button shows the place name once it's known, so it doubles as a status label.
- We deliberately **don't send** the photo or place anywhere yet. The `NewPostInput` type is unchanged.

---

## 19. Build 12: update the practice hub

From your source root:

```bash
cd app/practice
echo 'export { default } from "../../lessons/module-06/AnimationsDemo";' > m6-animations.tsx
echo 'export { default } from "../../lessons/module-06/SwipeToDelete";' > m6-swipe.tsx
echo 'export { default } from "../../lessons/module-06/BottomSheetDemo";' > m6-sheet.tsx
echo 'export { default } from "../../lessons/module-06/ImagePickerDemo";' > m6-images.tsx
echo 'export { default } from "../../lessons/module-06/CameraDemo";' > m6-camera.tsx
echo 'export { default } from "../../lessons/module-06/LocationDemo";' > m6-location.tsx
echo 'export { default } from "../../lessons/module-06/NotificationsDemo";' > m6-notifications.tsx
cd ../..
```

Add to the `LESSONS` array in `app/practice/index.tsx`:

```tsx
  { href: "/practice/m6-animations", title: "Module 6 · Animations" },
  { href: "/practice/m6-swipe", title: "Module 6 · Swipe to delete" },
  { href: "/practice/m6-sheet", title: "Module 6 · Bottom sheet" },
  { href: "/practice/m6-images", title: "Module 6 · Image picker" },
  { href: "/practice/m6-camera", title: "Module 6 · Camera" },
  { href: "/practice/m6-location", title: "Module 6 · Location" },
  { href: "/practice/m6-notifications", title: "Module 6 · Notifications" },
```

Restart `npx expo start --clear`.

Remember the practice stack shows a header, so the camera screen has an extra bar at the top. That's fine for testing.

---

## 20. Test script

**On a real phone, in Expo Go.**

1. **Home feed:** tap a heart. It pops with a bounce and a small vibration. Reload the app: favorites persist (Module 5).
2. **Animations:** use all five sections. Add and delete list items and watch the others slide.
3. **Swipe to delete:** swipe a row halfway and release (it springs back). Swipe it far and release (it leaves, the rest slide up). Scroll the list vertically while swiping diagonally to feel the offsets at work.
4. **Bottom sheet:** open it. Drag it down a little and release (springs back). Drag it far (closes). Tap the backdrop (closes). Choose an option (closes and updates the text).
5. **Image picker:** choose from the library. Take a photo (grant permission). Deny the camera once, then tap again and use the Settings alert.
6. **Camera:** grant permission, flip, capture, retake.
7. **Location:** tap "Get my location". Toggle "Watch my location" and walk a little. Leave the screen while watching, then come back and check the app still behaves (the cleanup ran).
8. **Notifications:** "Show one now", then "In 5 seconds", put the app in the background, wait, tap the notification: it opens **post 3**. Cancel all scheduled when done.
9. **New post modal:** add a photo and a location, post. The post appears at the top of Home.
10. **Dark mode:** check the sheet and cards.

---

## 21. Challenges

1. **Pull-down sheet handle only:** make the bottom sheet draggable **only by its handle**, so content inside can scroll. (Move the `GestureDetector` to the handle `View`.)
2. **Snap points:** give the sheet two open positions (half and full) and snap to the nearest on release.
3. **Double-tap like:** on the post detail image, add a double-tap gesture (`useTapGesture({ numberOfTaps: 2 })`) that likes the post and flashes a big heart with an animation.
4. **Reduce Motion:** read `useReducedMotion()` from Reanimated and make the like button skip the bounce when it's `true`.
5. **Pinch to zoom:** add `usePinchGesture` to an image with `useSimultaneousGestures` and a pan, like the Expo tutorial's sticker.
6. **Skeleton shimmer:** make a loading placeholder that pulses its opacity forever with `withRepeat(withTiming(...), -1, true)`, and use it in the Home feed while loading.
7. **Camera overlay:** add a circular capture button and a flash toggle (look up the `flash` prop in the `expo-camera` docs).
8. **Reminder settings:** add a Profile switch "Daily reminder at 9:00" that schedules or cancels the daily notification. Save the notification **identifier** with Zustand `persist` so you can cancel it later.
9. **Location in the feed:** when the user adds a place to a post, display it under the title on the detail screen (it will really be stored in Module 8).
10. **Haptics everywhere:** add a selection haptic to the tab bar and a success haptic when a post is created (look at `Haptics.notificationAsync`).

---

## 22. Common errors

| Symptom | Cause and fix |
|---|---|
| Gestures do nothing | `GestureHandlerRootView` is missing at the root, or you imported `ScrollView` from the wrong package. |
| "Cannot find module 'react-native-worklets'" or worklet errors | Install it: `npx expo install react-native-worklets`, then restart with `--clear`. |
| Animation doesn't run on a `View` | Use `Animated.View`, not `View`, for animated styles. |
| "Tried to synchronously call a non-worklet function on the UI thread" | You called a JS function (like `setState`) inside a gesture or animation callback. Wrap it with `scheduleOnRN`. |
| `runOnJS` is deprecated | Use `scheduleOnRN` from `react-native-worklets`. |
| `Gesture.Pan is not a function` or tutorials that don't match | Old Gesture Handler 2 tutorials. Use hooks: `usePanGesture`. |
| Shared value change doesn't redraw React | By design. Shared values don't re-render components. Read them in `useAnimatedStyle`. |
| Swipe row blocks scrolling (or scroll blocks swiping) | Set `activeOffsetX` and `failOffsetY`, and use Gesture Handler's `ScrollView`. |
| Reading `sharedValue.value` warns with the React Compiler | Use `.get()` and `.set()`. |
| Camera screen is black | Permission not granted, or you're on a simulator. |
| Notifications never appear | Permission denied, the app is in the foreground with the handler missing, or on Android no channel was created. |
| Remote push token fails in Expo Go | Remote push isn't supported in Expo Go. Use a development build (Module 11). |
| Tapping a notification doesn't navigate | `data.url` missing, observer not mounted in the root layout, or the user is signed out. |
| Location prompt never appears after denying | `canAskAgain` is `false`. Use the Settings alert. |
| `reverseGeocodeAsync` throws | No internet, or the system geocoder is unavailable. Wrap it in `try/catch`. |
| Watch-position keeps running after leaving | Missing `subscription.remove()` in cleanup. |
| Photo picker returns but `uri` image doesn't show | You forgot the width and height on the `Image`. |
| TypeScript: `Href` error on `router.push(url)` | Cast with `url as Href` when the string comes from data. |

---

## 23. Self-check questions and answers

**Questions**

1. Why do shared values not cause React redraws, and why is that good for animation?
2. What is a worklet, and why can't it call `setState` directly?
3. When do you pick `withSpring` instead of `withTiming`?
4. What do `activeOffsetX` and `failOffsetY` do together?
5. Why use `ScrollView` from `react-native-gesture-handler` for rows with gestures?
6. What is the difference between `onDeactivate` and `onFinalize`?
7. Why does the bottom sheet keep a `mounted` state instead of rendering only when `visible`?
8. In the permission flow, what does `canAskAgain === false` mean, and what should you do?
9. Why ask for a permission when the user taps a feature instead of at launch?
10. Which notification type works in Expo Go and which doesn't?
11. Why do we need to remove the location subscription in cleanup?
12. How does tapping a notification open a specific screen?

**Answers**

1. Shared values live outside React's state, so changing them just updates the animated style on the UI thread. That avoids re-rendering through the JS thread for every frame, which keeps animations smooth even when JS is busy.
2. A worklet is a function that can run on the UI thread. That thread has no access to your normal JavaScript functions and React state, so you must schedule the call back to the JS thread with `scheduleOnRN`.
3. `withSpring` for physical, interactive movement (buttons, dragged things, sheets) where the end time isn't fixed. `withTiming` for simple fades and color changes with a set duration.
4. The pan only activates after moving 20 points sideways, and fails if the finger moves 10 points vertically first. So vertical scroll and horizontal swipe can share the same area.
5. That `ScrollView` takes part in gesture recognition, so the list scroll and the row's pan negotiate properly instead of fighting.
6. `onDeactivate` runs when an *active* gesture ends. `onFinalize` runs when the gesture is completely over, including cases where it never activated.
7. Removing it the instant `visible` becomes false would cut off the closing animation. `mounted` keeps it in the tree until the animation finishes.
8. The system won't show the prompt again. You should explain why you need it and send the user to Settings with `Linking.openSettings()`.
9. In context, the reason is obvious, so users accept more often. A prompt at launch with no explanation is usually denied.
10. Local (scheduled) notifications work. Remote push notifications don't, so you need a development build.
11. Otherwise the location listener keeps running after the screen is gone, wasting battery and updating state on an unmounted component.
12. The notification carries a `url` in its data. A listener in the root layout reads it and calls `router.push(url)`. Because every screen has a URL in Expo Router, a URL is all that's needed.

---

## 24. Checklist and Git

- [ ] Module 5 committed before starting, and I checked my folder layout (Part 0)
- [ ] `GestureHandlerRootView` wraps the app
- [ ] The animated like button works on Home and in the playground
- [ ] The animations playground runs all five sections
- [ ] Swipe to delete works and doesn't break scrolling
- [ ] The bottom sheet opens, drags, closes and fades its backdrop
- [ ] Image picker works from the library and the camera
- [ ] I tested the "denied, then Settings" permission path
- [ ] The camera demo captures and flips
- [ ] Location one-shot and watch both work, and watching stops when I leave
- [ ] A local notification appears, and tapping it opens post 3
- [ ] The New post modal can add a photo and a place
- [ ] I can explain shared values, worklets and `scheduleOnRN`
- [ ] I can explain how remote push works, and why it needs a development build
- [ ] Committed and pushed to GitHub

### Git

```bash
git add .
git commit -m "module-06: reanimated, gestures, bottom sheet, camera, location, notifications"
git tag module-06-complete
git push
git push --tags
```

**Next:** Module 7, Express (`module-07.md`): your own server with routes, middleware, validation, error handling and environment variables.
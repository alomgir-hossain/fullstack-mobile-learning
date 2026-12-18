# Module 1: Setup, Core Components, Styling and NativeWind

**Save this file as:** `notes/module-01.md`
**Your practice code goes in:** `practice/mobile/lessons/module-01/`

**Start from the beginning.** This file assumes you have not coded anything yet. Do the parts in order. Type the code yourself instead of pasting it, because typing is how you learn it. Take as long as you need. Move to Module 2 only when the checklist at the end is complete.

**What you will build:** four screens: a **profile card**, a **settings list**, a **login screen** (design only), and a **flexbox demo**.

**Versions this guide was checked against (December 2026):** Expo SDK 58 is the newest release. NativeWind v4 is stable and v5 is a release candidate (`5.0.0-rc.0`) built on Tailwind CSS v4. Library versions change fast. If a command fails, read the error first, then send it to me.

## Contents

1. What React Native and Expo are
2. Create the repo and the app
3. Run the app on your phone
4. Project structure
5. NativeWind setup
6. NativeWind vs web Tailwind
7. Core components
8. Flexbox in React Native
9. Three ways to style
10. Safe areas, platform, screen size
11. Dark mode
12. Build 1: Hello (NativeWind test)
13. Build 2: ProfileCard
14. Build 3: SettingsList
15. Build 4: LoginScreen
16. Build 5: FlexboxDemo
17. Challenges
18. Common errors
19. Self-check questions and answers
20. Checklist and Git

---

## 1. What React Native and Expo are

**React Native** lets you write React and get real native iOS and Android views. There is no browser, no HTML and no CSS file. Your JavaScript runs on the phone and tells native UI what to show.

**Expo** is a toolkit on top of React Native: a project template, a dev server, ready-made device features (camera, location, notifications), and a build service. You can run an app on your phone in minutes without installing Xcode or Android Studio.

**Expo Go** is an app on your phone that loads your project from your Mac over the network. It is perfect for learning. Later, if you need a library that Expo Go doesn't include, you create a *development build*.

### Web to native map

| Web (what you know) | React Native |
|---|---|
| `div` | `View` |
| `p`, `span`, `h1` | `Text` |
| `img` | `Image` |
| `button` | `Pressable` |
| `input` | `TextInput` |
| scrolling page | `ScrollView` / `FlatList` |
| CSS files | `StyleSheet` or NativeWind classes |
| browser | your phone, running Expo Go |

### Two rules to remember from day one

1. **Every string must be inside `<Text>`.** A bare string inside a `View` crashes the app.
2. **There is no cascade.** A color on a `View` does not pass down to child `Text`. Only `Text` nested inside `Text` inherits.

---

## 2. Create the repo and the app

### 2.1 Create the repo first

Run `git init` at the **root** before creating the app. If you skip this, `create-expo-app` may create a separate Git repo inside `mobile/`, which breaks pushing everything to GitHub as one repo.

```bash
mkdir fullstack-mobile-learning
cd fullstack-mobile-learning
git init
mkdir practice notes projects
```

**What each line does**

- `mkdir` makes a folder. `cd` moves into it. `git init` turns the folder into a Git repository.
- `practice` is for the lessons, `notes` for these `.md` guides, `projects` for real apps later.

Put this file in `notes/`.

### 2.2 Check your tools

```bash
node -v
npm -v
```

Both should print a version number. If `node` is not found, install the **LTS** version from nodejs.org.

### 2.3 Create the Expo app

```bash
cd practice
npx create-expo-app@latest mobile
cd mobile
```

- `npx` runs a package without installing it permanently.
- `create-expo-app@latest` downloads the newest starter template (TypeScript and Expo Router included).
- `mobile` is the folder name.

Check there is no nested Git repo:

```bash
ls -a
```

If you see a `.git` folder inside `mobile`, delete it:

```bash
rm -rf .git
```

**Other ways:** `npx create-expo-app@latest mobile --template blank-typescript` gives a smaller starter with no example screens and no Expo Router. We use the default template because Expo Router is how we do navigation in Module 4.

### 2.4 Make your practice folder

```bash
mkdir -p lessons/module-01
```

---

## 3. Run the app on your phone

Install **Expo Go** on your phone from the App Store or Play Store (on iPhone, create a free Expo account and sign in if it asks).

```bash
npx expo start
```

Metro, Expo's bundler, starts and shows a QR code.

- **iPhone:** scan with the Camera app.
- **Android:** scan inside Expo Go.

Your phone and Mac must be on the **same Wi-Fi network**.

### Terminal shortcuts

| Key | Action |
|---|---|
| `r` | reload the app |
| `m` | toggle the developer menu |
| `j` | open the debugger |
| `i` / `a` | open iOS simulator / Android emulator (needs Xcode / Android Studio) |
| `Ctrl + C` | stop the server |

### Good to know

- **Fast Refresh:** when you save a file, the app updates in about a second. If it looks stuck, press `r`.
- **`console.log`:** output appears in your **terminal**, not on the phone.
- **Version mismatch:** Expo Go must support the same SDK as your project. If it says the project is incompatible, copy the exact message and send it to me.
- `npx expo start --tunnel` helps when your network blocks local connections. It is slower.

---

## 4. Project structure

The template may vary slightly between versions. Roughly:

```
mobile/
├── app/              ← screens and routes (Expo Router)
│   ├── _layout.tsx   ← root layout, wraps every screen
│   └── (tabs)/       ← tab screens from the starter
├── assets/           ← images and fonts
├── components/       ← reusable components
├── lessons/          ← YOUR practice code (you added this)
├── package.json      ← dependencies and scripts
├── app.json          ← app name, icon, splash, settings
└── tsconfig.json     ← TypeScript settings
```

- **`package.json`** lists your libraries. `npm install` reads it.
- **`app.json`** holds the app name, icon, splash screen and the dark-mode setting.
- **`app/_layout.tsx`** runs for every screen. Global imports (like CSS) go here.

### How you will view a practice file

Your home screen file (in the default template, `app/(tabs)/index.tsx`) renders one practice component at a time:

```tsx
import ProfileCard from "../../lessons/module-01/ProfileCard";

export default function HomeScreen() {
  return <ProfileCard />;
}
```

To switch topics, change the import and the component name. Old files stay in `lessons/`. Module 4 explains routing properly. This is only how we view practice for now.

---

## 5. NativeWind setup

You are following the **NativeWind v5 release candidate** instructions from the official installation page. The docs call v5 a pre-release that is not intended for production, and **v4 is still the stable version**. For learning, v5 is fine.

**Compatibility warning:** the NativeWind docs say v5 RC0 was tested with Expo 57 (React Native 0.86). Your project is probably on SDK 58, which is not officially confirmed. The test in Step 7 tells you quickly whether it works. If it does not, send me the error. The fallback is NativeWind v4.

Run all commands inside `practice/mobile`.

### Step 1: Install NativeWind

```bash
npm install --save-exact nativewind@5.0.0-rc.0 react-native-css@3.1.0-rc.0
```

Install the two as a pair. Do not mix the RC with a different `react-native-css`.

```bash
npx expo install react-native-reanimated react-native-worklets react-native-safe-area-context expo-system-ui
```

`expo install` picks versions that match your SDK.

### Step 2: Install Tailwind CSS

```bash
npm install --save-dev --save-exact tailwindcss@4.1.12 @tailwindcss/postcss@4.1.12 postcss lightningcss@1.30.1
```

### Step 3: PostCSS config

Create `postcss.config.mjs` in the project root (next to `package.json`):

```js
export default {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

Name it `.mjs` or `.js`. Do not name it `.cjs`.

### Step 4: Create `global.css`

In the project root, create `global.css`:

```css
@import "tailwindcss/theme.css" layer(theme);
@import "tailwindcss/preflight.css" layer(base);
@import "tailwindcss/utilities.css";

@import "nativewind/theme";
```

Keep these as separate imports. The docs warn that a single `@import "tailwindcss"` can break the style order.

### Step 5: Metro config

```bash
npx expo customize metro.config.js
```

Make the file look like this:

```js
const { getDefaultConfig } = require("expo/metro-config");
const { withNativewind } = require("nativewind/metro");

/** @type {import('expo/metro-config').MetroConfig} */
const config = getDefaultConfig(__dirname);

module.exports = withNativewind(config);
```

Metro is the bundler. `withNativewind` teaches it to process your CSS.

### Step 6: Import the CSS and pin lightningcss

In `app/_layout.tsx`, add this line at the **top**:

```tsx
import "../global.css";
```

In `package.json`, add an `overrides` block at the top level (next to `dependencies`):

```json
"overrides": {
  "lightningcss": "1.30.1"
}
```

Then run:

```bash
npm install
```

The docs say that without pinning you may see deserialization errors about `global.css`.

Also open `app.json` and confirm this line exists inside the `expo` object. Add it if it is missing:

```json
"userInterfaceStyle": "automatic"
```

### Step 7: TypeScript types and test

Start the server with a cleared cache:

```bash
npx expo start --clear
```

This should generate a file called `nativewind-env.d.ts`. If it does not appear, create it yourself in the project root with:

```ts
/// <reference types="react-native-css/types" />
```

Do not name it `nativewind.d.ts`. If TypeScript complains about importing a `.css` file, add a line `declare module "*.css";` in a `.d.ts` file your project includes.

Now do the test in **Build 1** (Part 12). If you see blue bold text centered on a white screen, NativeWind works.

### Troubleshooting

| Symptom | Likely cause |
|---|---|
| `className` does nothing | `global.css` not imported in `_layout.tsx`, or old cache. Run `npx expo start --clear`. |
| Error mentioning `lightningcss` | Version not pinned. Check the `overrides` block, then run `npm install`. |
| TypeScript says `className` doesn't exist | `nativewind-env.d.ts` is missing or misnamed. |
| Native module error | Stop the server completely and start it again. |

---

## 6. NativeWind vs web Tailwind

You know Tailwind, so here are only the differences.

- **No cascade.** Text styles don't pass from `View` to child `Text`. Put text classes on `Text`.
- **Column by default.** Use `flex-row` to make a row, the opposite of web.
- **No `hover:`.** Use `active:` for the pressed state on `Pressable`.
- **`dark:`** follows the phone's light/dark setting.
- **Platform variants:** `ios:` and `android:` apply to one platform.
- **Not all CSS exists.** Some web-only utilities do nothing on native. If a class seems ignored, check the NativeWind docs.
- **`className` instead of `class`**, and only on React Native components.
- **Values that must be props.** Some things aren't style classes, like an icon's `color` or `placeholderTextColor`. You pass those as plain values.

---

## 7. Core components

### 7.1 View
A container. A flex column by default.

```tsx
<View className="flex-1 items-center justify-center">
  <Text>Hello</Text>
</View>
```

### 7.2 Text
The only way to show text.

```tsx
<Text className="text-xl font-bold" numberOfLines={1}>
  A long title that gets cut off with an ellipsis
</Text>
```

- `numberOfLines` limits the lines.
- Nested `Text` inherits: `<Text>Hello <Text className="font-bold">world</Text></Text>`.

### 7.3 Image
Use `expo-image`. It caches and loads better than React Native's built-in `Image`. If the template lacks it, run `npx expo install expo-image`.

```tsx
import { Image } from "expo-image";

<Image
  source={{ uri: "https://picsum.photos/200" }}
  style={{ width: 80, height: 80, borderRadius: 40 }}
  contentFit="cover"
/>
```

- Remote images **need an explicit width and height**.
- Local images: `source={require("../../assets/images/photo.png")}`.
- `contentFit` is like CSS `object-fit`.

### 7.4 Pressable
Replaces `button`.

```tsx
<Pressable
  onPress={() => console.log("tapped")}
  className="rounded-xl bg-blue-600 px-4 py-3 active:opacity-70"
>
  <Text className="text-center font-semibold text-white">Save</Text>
</Pressable>
```

Useful props: `onPress`, `onLongPress`, `disabled`, `hitSlop` (a bigger touch area), `android_ripple`.

### 7.5 TextInput
Replaces `input`. It gives you the text directly, not an event.

```tsx
<TextInput
  className="rounded-lg border border-gray-300 px-3 py-2"
  placeholder="Email"
  keyboardType="email-address"
  autoCapitalize="none"
/>
```

| Prop | Use |
|---|---|
| `value`, `onChangeText` | controlled input (Module 2) |
| `secureTextEntry` | password dots |
| `keyboardType` | `email-address`, `numeric`, `phone-pad` |
| `autoCapitalize` | `none` for emails and usernames |
| `multiline` | text area |
| `returnKeyType` | label on the keyboard's return key |

### 7.6 ScrollView
Scrolls its content. Fine for short, fixed content. For long lists use `FlatList` (Module 3).

```tsx
<ScrollView contentContainerClassName="gap-3 p-4">
  {/* content */}
</ScrollView>
```

Padding goes on `contentContainerClassName`, not `className`, so it scrolls with the content.

### 7.7 SafeAreaView
Keeps content out of the notch and home indicator. Import it from `react-native-safe-area-context`, not from `react-native`.

```tsx
import { SafeAreaView } from "react-native-safe-area-context";
```

### 7.8 StatusBar
From `expo-status-bar`. Controls the color of the clock and battery. `<StatusBar style="auto" />`.

### 7.9 ActivityIndicator
A loading spinner. `<ActivityIndicator size="large" />`.

### 7.10 Modal
A pop-up layer. It needs state to open and close, so we use it from Module 2 on.

### 7.11 Icons
`@expo/vector-icons` comes with the starter.

```tsx
import { Ionicons } from "@expo/vector-icons";
<Ionicons name="chevron-forward" size={20} color="#888" />
```

---

## 8. Flexbox in React Native

You know flexbox, so only the differences:

- Default `flexDirection` is **column**.
- Sizes have **no units**. `width: 100` means density-independent pixels. Percent strings like `"50%"` work.
- `flex: 1` means "take all available space". The root of a screen almost always needs it.
- `gap` works.

| Goal | NativeWind classes |
|---|---|
| Center everything | `flex-1 items-center justify-center` |
| Row, space between | `flex-row justify-between items-center` |
| Equal columns | `flex-row` with `flex-1` on each child |
| Space between children | `gap-3` |
| Push one item to the end | `ml-auto` on that item |
| Overlay one view on another | parent `relative`, child `absolute` |

**Common trap:** if your screen is blank or collapsed, the parent probably lacks `flex-1`.

---

## 9. Three ways to style

### 9.1 NativeWind (our main way)

```tsx
<View className="rounded-2xl bg-white p-4" />
```

### 9.2 StyleSheet
You'll see this in docs and tutorials, so read it fluently:

```tsx
import { StyleSheet, View, Text } from "react-native";

export default function Box() {
  return (
    <View style={styles.box}>
      <Text style={styles.label}>Hi</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  box: { padding: 16, backgroundColor: "#fff", borderRadius: 12 },
  label: { fontSize: 18, fontWeight: "600" },
});
```

Style names are camelCase (`backgroundColor`). Numbers have no `px`. There are no shorthands like `margin: 0 auto`.

### 9.3 Inline style
`style={{ width: 80, height: 80 }}` is good for one-off or dynamic values. Mixing it with `className` is fine.

**Shadows** differ between iOS and Android. NativeWind's `shadow-md` classes cover both, but check on a real device.

---

## 10. Safe areas, platform, screen size

**Platform**

```tsx
import { Platform } from "react-native";

const paddingTop = Platform.OS === "ios" ? 20 : 0;
```

In NativeWind, `ios:` and `android:` classes do the same job.

**Screen size**

```tsx
import { useWindowDimensions } from "react-native";

const { width, height } = useWindowDimensions();
```

It updates when the phone rotates.

**Keyboard covering inputs** is a real phone problem. We solve it in Module 2.

---

## 11. Dark mode

1. `"userInterfaceStyle": "automatic"` in `app.json` makes the app follow the phone setting.
2. Use `dark:` classes:

```tsx
<View className="bg-white dark:bg-black">
  <Text className="text-black dark:text-white">Hello</Text>
</View>
```

3. To read the scheme in code, use `useColorScheme()` from `react-native`. It returns `"light"`, `"dark"` or `null`.

If dark mode doesn't change when you toggle your phone's setting, restart the dev server.

---

## 12. Build 1: Hello (NativeWind test)

**File:** `lessons/module-01/Hello.tsx`

```tsx
import { Text, View } from "react-native";

export default function Hello() {
  return (
    <View className="flex-1 items-center justify-center bg-white">
      <Text className="text-xl font-bold text-blue-500">
        Welcome to NativeWind!
      </Text>
    </View>
  );
}
```

Render it from your home screen (see Part 4).

**Explanation**

- `import { Text, View } from "react-native"` brings in the two core building blocks.
- A component is a function that returns what to show. `export default` lets other files import it without braces.
- `flex-1` makes the View fill the screen. `items-center justify-center` centers its child on both axes. Because the default direction is column, `justify-center` centers vertically and `items-center` centers horizontally.
- The text is inside `<Text>`, as required.

**Success:** blue bold text centered on a white screen.

---

## 13. Build 2: ProfileCard

**File:** `lessons/module-01/ProfileCard.tsx`

```tsx
import { Pressable, Text, View } from "react-native";
import { Image } from "expo-image";
import { SafeAreaView } from "react-native-safe-area-context";

type StatProps = {
  label: string;
  value: string;
};

function Stat({ label, value }: StatProps) {
  return (
    <View className="items-center">
      <Text className="text-lg font-bold text-black dark:text-white">
        {value}
      </Text>
      <Text className="text-sm text-gray-500 dark:text-gray-400">{label}</Text>
    </View>
  );
}

export default function ProfileCard() {
  return (
    <SafeAreaView className="flex-1 items-center justify-center bg-gray-100 p-4 dark:bg-black">
      <View className="w-full items-center gap-3 rounded-3xl bg-white p-6 shadow-md dark:bg-neutral-900">
        <Image
          source={{ uri: "https://picsum.photos/200" }}
          style={{ width: 96, height: 96, borderRadius: 48 }}
          contentFit="cover"
        />

        <Text className="text-2xl font-bold text-black dark:text-white">
          Alomgir Hossain
        </Text>
        <Text className="text-gray-500 dark:text-gray-400">
          Mobile Developer
        </Text>

        <View className="mt-2 w-full flex-row justify-around">
          <Stat label="Posts" value="24" />
          <Stat label="Followers" value="1.2k" />
          <Stat label="Following" value="180" />
        </View>

        <Pressable
          onPress={() => console.log("Follow pressed")}
          className="mt-4 w-full rounded-xl bg-blue-600 py-3 active:opacity-70"
        >
          <Text className="text-center font-semibold text-white">Follow</Text>
        </Pressable>
      </View>
    </SafeAreaView>
  );
}
```

**Explanation**

*Imports*

- `Image` comes from `expo-image`, not `react-native`.
- `SafeAreaView` comes from `react-native-safe-area-context` so content stays clear of the notch.

*The `Stat` component*

- `type StatProps` describes the props. TypeScript complains if you forget `label` or `value`.
- `function Stat({ label, value }: StatProps)` receives the props by destructuring.
- It is **not exported**. It's a private helper used only in this file.
- Two `Text` elements stacked in a column, centered with `items-center`.
- `dark:text-white` applies only when the phone is in dark mode.

*The screen*

- The outer `SafeAreaView` fills the screen (`flex-1`), centers the card, adds padding, and switches background in dark mode.
- The card `View`: `w-full` fills the width, `gap-3` spaces the children, `rounded-3xl` rounds the corners, `shadow-md` adds a shadow.
- The `Image` uses `style` instead of `className`. Remote images need an explicit width and height. `borderRadius: 48` (half of 96) makes a circle.
- The stats row: `flex-row` puts the three stats side by side, `justify-around` spaces them evenly. Each `<Stat ... />` shows props in action.
- `Pressable`: `onPress` runs when tapped (check your terminal for the log). `active:opacity-70` dims it while pressed, the mobile replacement for `hover:`.
- The button label is a `Text` inside the `Pressable`, so the text styling goes on that `Text`.

**Try:** change the name, change the avatar URL, add a fourth stat, then toggle your phone to dark mode.

---

## 14. Build 3: SettingsList

**File:** `lessons/module-01/SettingsList.tsx`

```tsx
import { ComponentProps } from "react";
import { Pressable, Text, View, useColorScheme } from "react-native";
import { Ionicons } from "@expo/vector-icons";
import { SafeAreaView } from "react-native-safe-area-context";

type IconName = ComponentProps<typeof Ionicons>["name"];

type RowProps = {
  icon: IconName;
  label: string;
  isLast?: boolean;
  onPress?: () => void;
};

function Row({ icon, label, isLast = false, onPress }: RowProps) {
  const scheme = useColorScheme();
  const iconColor = scheme === "dark" ? "#e5e7eb" : "#374151";
  const chevronColor = scheme === "dark" ? "#6b7280" : "#9ca3af";

  return (
    <Pressable
      onPress={onPress}
      className={`flex-row items-center gap-3 px-4 py-4 active:bg-gray-100 dark:active:bg-neutral-800 ${
        isLast ? "" : "border-b border-gray-200 dark:border-neutral-800"
      }`}
    >
      <Ionicons name={icon} size={22} color={iconColor} />
      <Text className="flex-1 text-base text-black dark:text-white">
        {label}
      </Text>
      <Ionicons name="chevron-forward" size={20} color={chevronColor} />
    </Pressable>
  );
}

export default function SettingsList() {
  return (
    <SafeAreaView className="flex-1 bg-gray-100 dark:bg-black">
      <Text className="px-4 pb-3 pt-6 text-3xl font-bold text-black dark:text-white">
        Settings
      </Text>

      <View className="mx-4 overflow-hidden rounded-2xl bg-white dark:bg-neutral-900">
        <Row icon="person-outline" label="Account" />
        <Row icon="notifications-outline" label="Notifications" />
        <Row icon="lock-closed-outline" label="Privacy" />
        <Row icon="moon-outline" label="Appearance" />
        <Row
          icon="help-circle-outline"
          label="Help"
          isLast
          onPress={() => console.log("Help")}
        />
      </View>
    </SafeAreaView>
  );
}
```

**Explanation**

*Types*

- `ComponentProps<typeof Ionicons>["name"]` borrows the exact list of valid icon names from the library. A wrong name becomes a TypeScript error.
- `isLast?` and `onPress?` are optional (the `?`). `isLast = false` sets a default.

*The `Row` component*

- `useColorScheme()` is needed because an icon's `color` is a value, not a class, so `dark:` classes can't reach it.
- The whole row is a `Pressable`, so the entire row is tappable.
- `flex-row items-center gap-3` puts icon, label and chevron on one line, vertically centered.
- `flex-1` on the label takes the leftover space, which pushes the chevron to the far right.
- `active:bg-gray-100` is the pressed highlight, with a dark variant.
- The template string adds the bottom border only when the row is **not** the last.
- Always write complete class names. Don't build them from pieces like `` `bg-${color}-500` ``, because the compiler must see each full class.

*The screen*

- The list container uses `overflow-hidden rounded-2xl` so row highlights stay inside the rounded corners.
- Rows are written out by hand. In Module 3 you generate them from data.

**Try:** add a "Language" row, make every row log its own label when pressed, and swap the icons.

---

## 15. Build 4: LoginScreen

**File:** `lessons/module-01/LoginScreen.tsx`

```tsx
import { Pressable, Text, TextInput, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";

export default function LoginScreen() {
  return (
    <SafeAreaView className="flex-1 bg-white dark:bg-black">
      <View className="flex-1 justify-center gap-4 px-6">
        <View className="mb-6 items-center">
          <View className="h-20 w-20 items-center justify-center rounded-2xl bg-blue-600">
            <Text className="text-3xl font-bold text-white">A</Text>
          </View>
          <Text className="mt-4 text-3xl font-bold text-black dark:text-white">
            Welcome back
          </Text>
          <Text className="mt-1 text-gray-500 dark:text-gray-400">
            Log in to continue
          </Text>
        </View>

        <TextInput
          className="rounded-xl border border-gray-300 px-4 py-3 text-base text-black dark:border-neutral-700 dark:text-white"
          placeholder="Email"
          placeholderTextColor="#9ca3af"
          keyboardType="email-address"
          autoCapitalize="none"
          autoCorrect={false}
          returnKeyType="next"
        />

        <TextInput
          className="rounded-xl border border-gray-300 px-4 py-3 text-base text-black dark:border-neutral-700 dark:text-white"
          placeholder="Password"
          placeholderTextColor="#9ca3af"
          secureTextEntry
          autoCapitalize="none"
          returnKeyType="done"
        />

        <Pressable
          onPress={() => console.log("Login pressed")}
          className="mt-2 rounded-xl bg-blue-600 py-3 active:opacity-70"
        >
          <Text className="text-center text-base font-semibold text-white">
            Log in
          </Text>
        </Pressable>

        <Pressable onPress={() => console.log("Forgot password")}>
          <Text className="text-center text-blue-600">Forgot password?</Text>
        </Pressable>
      </View>
    </SafeAreaView>
  );
}
```

**Explanation**

- The outer `View` with `flex-1 justify-center` pushes the form to the vertical middle. `gap-4` spaces every child, `px-6` adds side padding.
- The logo is a fixed-size blue square (`h-20 w-20`) with a letter centered inside. Later you'll use a real image.
- `TextInput` props:
  - `keyboardType="email-address"` shows the keyboard with `@`.
  - `autoCapitalize="none"` and `autoCorrect={false}` stop the phone changing emails.
  - `secureTextEntry` hides password characters.
  - `returnKeyType` changes the label of the keyboard's return key.
  - `placeholderTextColor` is a prop, not a class, so it needs a plain color value.
- "Forgot password?" is a `Pressable` with no styling of its own. Its `Text` child is styled.
- **Nothing is stored yet.** Typing works, but the text isn't saved. Making it work (state, validation, keyboard handling) is Module 2.

**Try:** test in light and dark mode, then tap each field and watch the keyboard type change.

---

## 16. Build 5: FlexboxDemo

**File:** `lessons/module-01/FlexboxDemo.tsx`

```tsx
import { ReactNode } from "react";
import { ScrollView, Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";

type SectionProps = {
  title: string;
  children: ReactNode;
};

function Section({ title, children }: SectionProps) {
  return (
    <View className="gap-2">
      <Text className="text-lg font-bold text-black dark:text-white">
        {title}
      </Text>
      <View className="rounded-xl bg-gray-200 p-3 dark:bg-neutral-800">
        {children}
      </View>
    </View>
  );
}

type BoxProps = {
  color: string;
  label?: string;
};

function Box({ color, label }: BoxProps) {
  return (
    <View className={`h-12 w-12 items-center justify-center rounded-lg ${color}`}>
      {label ? <Text className="font-bold text-white">{label}</Text> : null}
    </View>
  );
}

export default function FlexboxDemo() {
  return (
    <SafeAreaView className="flex-1 bg-white dark:bg-black">
      <ScrollView contentContainerClassName="gap-5 p-4">
        <Section title="1. Column (default)">
          <View className="gap-2">
            <Box color="bg-blue-500" label="1" />
            <Box color="bg-green-500" label="2" />
            <Box color="bg-red-500" label="3" />
          </View>
        </Section>

        <Section title="2. Row">
          <View className="flex-row gap-2">
            <Box color="bg-blue-500" label="1" />
            <Box color="bg-green-500" label="2" />
            <Box color="bg-red-500" label="3" />
          </View>
        </Section>

        <Section title="3. Row, space-between">
          <View className="flex-row items-center justify-between">
            <Box color="bg-blue-500" label="1" />
            <Box color="bg-green-500" label="2" />
            <Box color="bg-red-500" label="3" />
          </View>
        </Section>

        <Section title="4. Centered">
          <View className="h-32 items-center justify-center">
            <Box color="bg-blue-500" label="C" />
          </View>
        </Section>

        <Section title="5. Equal columns (flex-1)">
          <View className="flex-row gap-2">
            <View className="h-12 flex-1 rounded-lg bg-blue-500" />
            <View className="h-12 flex-1 rounded-lg bg-green-500" />
            <View className="h-12 flex-1 rounded-lg bg-red-500" />
          </View>
        </Section>

        <Section title="6. Push one item to the end (ml-auto)">
          <View className="flex-row items-center gap-2">
            <Box color="bg-blue-500" label="1" />
            <Box color="bg-green-500" label="2" />
            <View className="ml-auto">
              <Box color="bg-red-500" label="3" />
            </View>
          </View>
        </Section>

        <Section title="7. Wrap">
          <View className="flex-row flex-wrap gap-2">
            <Box color="bg-blue-500" label="1" />
            <Box color="bg-green-500" label="2" />
            <Box color="bg-red-500" label="3" />
            <Box color="bg-purple-500" label="4" />
            <Box color="bg-orange-500" label="5" />
            <Box color="bg-pink-500" label="6" />
            <Box color="bg-teal-500" label="7" />
            <Box color="bg-yellow-500" label="8" />
            <Box color="bg-indigo-500" label="9" />
            <Box color="bg-gray-500" label="10" />
          </View>
        </Section>

        <Section title="8. Absolute position (badge)">
          <View className="h-24 items-center justify-center">
            <View className="relative">
              <Box color="bg-blue-500" label="M" />
              <View className="absolute -right-2 -top-2 h-5 w-5 items-center justify-center rounded-full bg-red-600">
                <Text className="text-xs font-bold text-white">3</Text>
              </View>
            </View>
          </View>
        </Section>
      </ScrollView>
    </SafeAreaView>
  );
}
```

**Explanation**

*Helper components*

- `Section` and `Box` are tiny reusable pieces so we don't repeat markup.
- `children: ReactNode` means "whatever you put between my opening and closing tags". This is how container components work.
- `label?` is optional. `{label ? <Text>…</Text> : null}` shows the text only if a label exists. `null` renders nothing.

*The eight patterns*

1. **Column:** the default. Boxes stack vertically.
2. **Row:** `flex-row` flips the direction.
3. **Space between:** `justify-between` pushes the first and last items to the edges. `justify-*` works along the main axis, `items-*` along the cross axis.
4. **Centered:** needs a fixed height (`h-32`), otherwise there's no free space to center inside.
5. **Equal columns:** `flex-1` on each child makes them share the width. Use this for tabs and button rows.
6. **`ml-auto`:** an automatic left margin absorbs all free space, pushing that item to the end.
7. **Wrap:** `flex-wrap` lets items drop to the next line when the row is full.
8. **Absolute:** `relative` on the parent, `absolute` on the child, then `-right-2 -top-2` moves the badge to the corner. Badges on icons are everywhere in apps.

*The screen*

- `ScrollView` is used because the content is taller than the screen. `contentContainerClassName="gap-5 p-4"` spaces the scrolling content itself.

**Try:** change `justify-between` to `justify-around` and `justify-evenly`. Switch pattern 2 to `flex-row-reverse`. Add `items-end` to pattern 3.

---

## 17. Challenges

### 17.1 ProfileCard with StyleSheet (no NativeWind)

**File:** `lessons/module-01/ProfileCardStyleSheet.tsx`

```tsx
import { Pressable, StyleSheet, Text, View } from "react-native";
import { Image } from "expo-image";
import { SafeAreaView } from "react-native-safe-area-context";

export default function ProfileCardStyleSheet() {
  return (
    <SafeAreaView style={styles.screen}>
      <View style={styles.card}>
        <Image
          source={{ uri: "https://picsum.photos/200" }}
          style={styles.avatar}
          contentFit="cover"
        />
        <Text style={styles.name}>Alomgir Hossain</Text>
        <Text style={styles.role}>Mobile Developer</Text>

        <Pressable
          onPress={() => console.log("Follow pressed")}
          style={({ pressed }) => [styles.button, pressed && { opacity: 0.7 }]}
        >
          <Text style={styles.buttonText}>Follow</Text>
        </Pressable>
      </View>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  screen: {
    flex: 1,
    alignItems: "center",
    justifyContent: "center",
    backgroundColor: "#f3f4f6",
    padding: 16,
  },
  card: {
    width: "100%",
    alignItems: "center",
    gap: 12,
    backgroundColor: "#fff",
    borderRadius: 24,
    padding: 24,
  },
  avatar: { width: 96, height: 96, borderRadius: 48 },
  name: { fontSize: 24, fontWeight: "700" },
  role: { color: "#6b7280" },
  button: {
    marginTop: 16,
    width: "100%",
    backgroundColor: "#2563eb",
    borderRadius: 12,
    paddingVertical: 12,
  },
  buttonText: { color: "#fff", textAlign: "center", fontWeight: "600" },
});
```

**What to notice**

- Every Tailwind class maps to a style key: `p-4` is `padding: 16`, `rounded-3xl` is `borderRadius: 24`, `gap-3` is `gap: 12`.
- Without NativeWind, the pressed state is a **function** on `style`: `({ pressed }) => ...`.
- Dark mode would need `useColorScheme()` and conditional styles. That is the work NativeWind saves you.

### 17.2 Responsive ProfileCard

In `ProfileCard.tsx`, add this import and these lines inside the component, then change the card's `className`:

```tsx
import { useWindowDimensions } from "react-native";

// inside ProfileCard(), before the return:
const { width } = useWindowDimensions();
const isWide = width >= 600;

// the card View:
<View
  className={`w-full rounded-3xl bg-white p-6 shadow-md dark:bg-neutral-900 ${
    isWide ? "flex-row items-center gap-6" : "items-center gap-3"
  }`}
>
```

**What to notice**

- `useWindowDimensions` returns the current width and updates on rotation.
- The layout decision is plain JavaScript that picks between two complete class strings.

### 17.3 Light and dark check for LoginScreen

Toggle your phone's dark mode and tick each item:

- [ ] Screen background changes
- [ ] Input text is readable in both modes
- [ ] Input borders are visible in both modes
- [ ] Placeholder text is visible in both modes

---

## 18. Common errors

| Symptom | Fix |
|---|---|
| "Text strings must be rendered within a `<Text>`" | Wrap the string in `<Text>`. |
| Image doesn't show | Give it a width and height. |
| `className` has no effect | NativeWind isn't set up, or `global.css` isn't imported in `_layout.tsx`. Run `npx expo start --clear`. |
| Layout is blank | Add `flex-1` to the parent. |
| Content hidden behind the notch | Use `SafeAreaView`. |
| Phone can't connect | Same Wi-Fi? Try `--tunnel`. |
| Changes don't appear | Press `r`, or restart with `--clear`. |
| Project incompatible with Expo Go | SDK mismatch. Check which SDK your Expo Go supports. |

---

## 19. Self-check questions and answers

**Questions**

1. Why does a bare string inside a `View` crash the app?
2. What is the default flex direction, and how does it differ from web?
3. Why use `contentContainerClassName` on a `ScrollView` for padding?
4. What replaces `hover:` on mobile?
5. Why must remote images have a width and height?
6. Which `SafeAreaView` should you import, and from where?
7. What does `flex-1` do, and why does a screen's root view need it?

**Answers**

1. Native views can't hold raw text. Only the native text component can, so React Native requires `<Text>`.
2. Column. On the web the default is row.
3. Padding on `className` pads the outer frame and stays fixed. `contentContainerClassName` pads the scrolling content, so it scrolls with it.
4. `active:` on a `Pressable`, because touch screens have no hover.
5. A remote image has no known size until it downloads, so React Native needs a width and height to reserve space.
6. `SafeAreaView` from `react-native-safe-area-context`, not the one in `react-native`.
7. It grows the view to fill the available space. Without it, the root shrinks to fit its content, so centering and backgrounds don't fill the screen.

---

## 20. Checklist and Git

- [ ] Repo created with `git init` before the app
- [ ] App runs on my phone
- [ ] I can explain the web-to-native table
- [ ] I know why text must be inside `<Text>`
- [ ] NativeWind works (the Hello test shows styled text)
- [ ] I can name three differences between NativeWind and web Tailwind
- [ ] Flexbox: I can center, make a row, and space items
- [ ] ProfileCard, SettingsList, LoginScreen and FlexboxDemo are built
- [ ] Dark mode works on at least one screen
- [ ] I can read a `StyleSheet` file
- [ ] Committed and pushed to GitHub

### Git

Commit small and often:

```bash
git add .
git commit -m "module-01: profile card"
```

When the module is done:

```bash
git add .
git commit -m "module-01: complete"
git tag module-01-complete
git push
git push --tags
```

To create the GitHub repo, make an empty repository on GitHub, then from the repo root:

```bash
git remote add origin <your-repo-url>
git branch -M main
git push -u origin main
```

Never commit `.env` files or secrets. Those start in Module 7.

**Next:** `module-02.md`, React inside React Native.
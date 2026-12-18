# Module 2: React Inside React Native

**Save this file as:** `notes/module-02.md`
**Your practice code goes in:** `practice/mobile/lessons/module-02/`
**Shared components go in:** `practice/mobile/components/`

**Before you start:** finish Module 1. You need a running Expo app with NativeWind working, because every example here uses `className`.

**What you will learn:** props and typed components, `useState`, events, controlled inputs, conditional rendering, rendering lists, `useEffect`, `useRef`, forms with validation, keyboard handling, and custom hooks.

**What you will build:** a reusable button, a counter, a stopwatch, a to-do app, and a login form with validation.

## Contents

1. Components and props (recap, typed)
2. State with `useState`
3. Events in React Native
4. Controlled inputs
5. Conditional rendering (and the `0` trap)
6. Rendering lists with `map` and `key`
7. `useEffect`
8. `useRef`
9. Handling the keyboard
10. Custom hooks
11. Build 1: AppButton (reusable component)
12. Build 2: Counter
13. Build 3: Stopwatch
14. Build 4: TodoApp
15. Build 5: LoginForm with validation
16. Challenges
17. Common errors
18. Self-check questions and answers
19. Checklist and Git

---

## 1. Components and props (recap, typed)

You already know React, so here is only what matters in React Native with TypeScript.

A component is a function that returns UI. **Props** are its inputs. Describe them with a `type`:

```tsx
type GreetingProps = {
  name: string;          // required
  excited?: boolean;     // optional
};

function Greeting({ name, excited = false }: GreetingProps) {
  return <Text>Hello {name}{excited ? "!" : "."}</Text>;
}
```

- `?` makes a prop optional. `= false` gives it a default.
- `children` holds whatever you put between the tags. Its type is `ReactNode`.
- A component name **must start with a capital letter**.
- Functions as props are typed like `onPress: () => void`.

---

## 2. State with `useState`

State is data that, when changed, makes the component draw itself again.

```tsx
import { useState } from "react";

const [count, setCount] = useState(0);
```

- `count` is the current value. `setCount` changes it and triggers a redraw.
- You never assign `count = 5`. You call `setCount(5)`.

### Typing state

TypeScript guesses simple types. Spell it out when it can't:

```tsx
const [name, setName] = useState("");                 // string, guessed
const [user, setUser] = useState<User | null>(null);  // needs a type
const [todos, setTodos] = useState<Todo[]>([]);       // empty array needs a type
```

### The functional update

If the new value depends on the old one, pass a function:

```tsx
setCount((c) => c + 1);   // safe
setCount(count + 1);      // can use a stale value
```

Why: state updates are scheduled, not instant. Calling `setCount(count + 1)` twice in one handler adds 1 total, because both calls read the same old `count`. Calling `setCount((c) => c + 1)` twice adds 2.

### Never change state directly

```tsx
// wrong: mutates the array
todos.push(newTodo);
setTodos(todos);

// right: makes a new array
setTodos([...todos, newTodo]);
setTodos((prev) => [...prev, newTodo]);
```

React only redraws when it sees a **new** value. Same array object means no redraw.

### Rules of hooks

1. Call hooks only at the **top level** of a component or custom hook. Never inside `if`, loops or nested functions.
2. Call hooks only from components or custom hooks.

---

## 3. Events in React Native

| Web | React Native |
|---|---|
| `onClick` | `onPress` |
| `onChange` (gives an event) | `onChangeText` (gives the string) |
| `onSubmit` on a form | `onSubmitEditing` on a `TextInput`, or a button's `onPress` |
| `onFocus` / `onBlur` | same names on `TextInput` |
| long press | `onLongPress` |

There is no `<form>` element. A "form" is just inputs, state, and a button.

```tsx
<TextInput onChangeText={(text) => console.log(text)} />
```

---

## 4. Controlled inputs

A controlled input shows what is in state and writes every keystroke back to state:

```tsx
const [email, setEmail] = useState("");

<TextInput value={email} onChangeText={setEmail} />
```

- `value={email}` means the screen always shows state.
- `onChangeText={setEmail}` works because `setEmail` takes a string, and `onChangeText` gives a string. Passing the setter directly is common and fine.
- To clear the input, call `setEmail("")`.

---

## 5. Conditional rendering (and the `0` trap)

Three ways:

```tsx
{isLoading ? <ActivityIndicator /> : <Text>Done</Text>}   // either/or
{isLoggedIn && <Text>Welcome</Text>}                      // show or nothing
if (!user) return <LoginScreen />;                        // early return
```

### The `0` trap, which is specific to React Native

```tsx
// DANGEROUS
{items.length && <Text>You have items</Text>}
```

When `items.length` is `0`, this renders the number `0`. In React Native a bare `0` outside `<Text>` crashes with "Text strings must be rendered within a `<Text>` component".

Safe versions:

```tsx
{items.length > 0 && <Text>You have items</Text>}
{items.length ? <Text>You have items</Text> : null}
```

Rule: put a **boolean** on the left of `&&`, never a number or a string.

---

## 6. Rendering lists with `map` and `key`

```tsx
{todos.map((todo) => (
  <Text key={todo.id}>{todo.title}</Text>
))}
```

- Every item needs a **stable, unique `key`**, usually the data's id. React uses it to know which item is which when the list changes.
- Don't use the array index as the key if items can be added, removed or reordered.
- This is fine for **short** lists. For long lists use `FlatList`, which only renders what's on screen. That is Module 3.

---

## 7. `useEffect`

An effect runs code **after** the screen is drawn. Use it for things outside rendering: timers, subscriptions, logging, and (in Module 5) fetching data.

```tsx
import { useEffect } from "react";

useEffect(() => {
  // runs after render
  return () => {
    // cleanup: runs before the next run, or when the component goes away
  };
}, [dependencies]);
```

**The dependency array controls when it runs**

| Array | Runs |
|---|---|
| `[]` | once, when the component first appears |
| `[running]` | first time, and every time `running` changes |
| missing | after every render (almost never what you want) |

**Cleanup matters.** If you start a timer and don't stop it, it keeps running after the screen is gone, and updates state of something that no longer exists.

**You don't need an effect to compute values from state.** Calculate them in the body of the component instead:

```tsx
const remaining = todos.filter((t) => !t.done).length;  // no effect needed
```

---

## 8. `useRef`

A ref holds a value that **survives redraws but doesn't cause one**. In React Native, the most common use is reaching a `TextInput` to focus it:

```tsx
import { useRef } from "react";
import { TextInput } from "react-native";

const passwordRef = useRef<TextInput>(null);

<TextInput onSubmitEditing={() => passwordRef.current?.focus()} />
<TextInput ref={passwordRef} />
```

- `useRef<TextInput>(null)` starts empty and React fills it in.
- `passwordRef.current?.focus()` uses `?.` because `current` can be `null`.

---

## 9. Handling the keyboard

On a phone, the keyboard covers half the screen. Three tools handle it.

**KeyboardAvoidingView** moves content up when the keyboard opens:

```tsx
import { KeyboardAvoidingView, Platform } from "react-native";

<KeyboardAvoidingView
  className="flex-1"
  behavior={Platform.OS === "ios" ? "padding" : "height"}
>
  {/* screen */}
</KeyboardAvoidingView>
```

**ScrollView** lets the user scroll to a hidden field. Add:

```tsx
<ScrollView keyboardShouldPersistTaps="handled">
```

Without `"handled"`, the first tap on a button only closes the keyboard and doesn't press the button.

**Dismiss the keyboard** with `Keyboard.dismiss()` (import `Keyboard` from `react-native`).

**Other ways:** the community library `react-native-keyboard-controller` gives smoother behavior than `KeyboardAvoidingView`. The built-in tool is enough for learning.

Keyboard behavior varies by device and Android version, so test on your phone. If the keyboard still covers a field, tell me your phone and what you see.

---

## 10. Custom hooks

A custom hook is a function whose name starts with `use` that calls other hooks. It lets you share **logic** (not UI) between components.

```ts
import { useState } from "react";

export function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = () => setValue((v) => !v);
  return [value, toggle] as const;
}
```

- `as const` tells TypeScript the return is a fixed pair `[boolean, () => void]` and not a general array.
- Usage: `const [show, toggleShow] = useToggle(false);`

---

## 11. Build 1: AppButton (reusable component)

**File:** `components/AppButton.tsx` (in the `components` folder, not in `lessons`)

```tsx
import { Pressable, Text } from "react-native";

type AppButtonProps = {
  title: string;
  onPress: () => void;
  variant?: "primary" | "outline";
  disabled?: boolean;
};

export default function AppButton({
  title,
  onPress,
  variant = "primary",
  disabled = false,
}: AppButtonProps) {
  const containerStyle =
    variant === "primary"
      ? "bg-blue-600"
      : "border border-blue-600 bg-transparent";
  const textStyle = variant === "primary" ? "text-white" : "text-blue-600";

  return (
    <Pressable
      onPress={onPress}
      disabled={disabled}
      className={`rounded-xl px-4 py-3 active:opacity-70 ${containerStyle} ${
        disabled ? "opacity-50" : ""
      }`}
    >
      <Text className={`text-center text-base font-semibold ${textStyle}`}>
        {title}
      </Text>
    </Pressable>
  );
}
```

**Explanation**

- `variant?: "primary" | "outline"` is a **union type**: only those two strings are allowed. TypeScript catches typos like `"primry"`.
- Default values (`variant = "primary"`) mean you can write `<AppButton title="Go" onPress={...} />` and it still works.
- `containerStyle` and `textStyle` pick **complete class strings** based on the variant. Complete strings matter because the compiler must see each full class name.
- `disabled` turns off taps and adds `opacity-50`.
- It's in `components/` because we'll reuse it in every build and every later module.

---

## 12. Build 2: Counter

**File:** `lessons/module-02/Counter.tsx`

```tsx
import { useState } from "react";
import { Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import AppButton from "../../components/AppButton";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <SafeAreaView className="flex-1 items-center justify-center gap-6 bg-white dark:bg-black">
      <Text className="text-7xl font-bold text-black dark:text-white">
        {count}
      </Text>

      <View className="w-full flex-row gap-3 px-6">
        <View className="flex-1">
          <AppButton title="-" onPress={() => setCount((c) => c - 1)} />
        </View>
        <View className="flex-1">
          <AppButton
            title="Reset"
            variant="outline"
            onPress={() => setCount(0)}
            disabled={count === 0}
          />
        </View>
        <View className="flex-1">
          <AppButton title="+" onPress={() => setCount((c) => c + 1)} />
        </View>
      </View>

      <View className="w-full px-6">
        <AppButton
          title="+2 (two functional updates)"
          variant="outline"
          onPress={() => {
            setCount((c) => c + 1);
            setCount((c) => c + 1);
          }}
        />
      </View>

      {count >= 10 && (
        <Text className="text-lg text-green-600">Double digits!</Text>
      )}
    </SafeAreaView>
  );
}
```

**Explanation**

- `useState(0)` starts the count at 0. TypeScript infers `number`.
- `{count}` inside `Text` renders the number. It's a child of `<Text>`, so it's allowed.
- `setCount((c) => c - 1)` uses the functional update.
- Reset is `disabled` when `count === 0`: the button's look and behavior come straight from state.
- The "+2" button calls the functional update twice. It adds 2, as promised in Part 2.
- `{count >= 10 && ...}`: the left side is a **boolean** (`>=` gives true or false), so it's safe. Compare with the `0` trap in Part 5.
- Each `flex-1` wrapper makes the three buttons equal width.

**Experiment:** change the "+2" handler to `setCount(count + 1)` twice. It adds only 1. That is the stale-value problem from Part 2.

---

## 13. Build 3: Stopwatch

**File:** `lessons/module-02/Stopwatch.tsx`

```tsx
import { useEffect, useState } from "react";
import { Text, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import AppButton from "../../components/AppButton";

function format(totalSeconds: number) {
  const minutes = Math.floor(totalSeconds / 60);
  const seconds = totalSeconds % 60;
  return `${String(minutes).padStart(2, "0")}:${String(seconds).padStart(2, "0")}`;
}

export default function Stopwatch() {
  const [seconds, setSeconds] = useState(0);
  const [running, setRunning] = useState(false);

  useEffect(() => {
    if (!running) return;

    const id = setInterval(() => {
      setSeconds((s) => s + 1);
    }, 1000);

    return () => clearInterval(id);
  }, [running]);

  return (
    <SafeAreaView className="flex-1 items-center justify-center gap-8 bg-white dark:bg-black">
      <Text className="text-7xl font-bold text-black dark:text-white">
        {format(seconds)}
      </Text>

      <View className="w-full flex-row gap-3 px-6">
        <View className="flex-1">
          <AppButton
            title={running ? "Pause" : "Start"}
            onPress={() => setRunning((r) => !r)}
          />
        </View>
        <View className="flex-1">
          <AppButton
            title="Reset"
            variant="outline"
            onPress={() => {
              setRunning(false);
              setSeconds(0);
            }}
          />
        </View>
      </View>
    </SafeAreaView>
  );
}
```

**Explanation**

- `format` is a plain function outside the component. It turns `75` into `"01:15"`. `padStart(2, "0")` adds a leading zero.
- Two pieces of state: `seconds` (the count) and `running` (on or off).
- The effect has `[running]` as its dependency, so it re-runs whenever `running` changes.
  - If `running` is false, `return;` exits early and no timer starts.
  - If `running` is true, `setInterval` calls the function every 1000 ms.
  - `setSeconds((s) => s + 1)` uses the functional update. This matters: the timer's function captured an old `seconds` when it was created. The functional form always uses the latest value.
  - `return () => clearInterval(id)` is the **cleanup**. It stops the timer when `running` becomes false, and when the screen goes away.
- The Start/Pause button flips `running` with `setRunning((r) => !r)`.

**Experiment:** delete the `return () => clearInterval(id)` line, press Start, Pause, Start again, and watch the time speed up. Multiple timers are running. That's what missing cleanup does. Put the line back afterwards.

---

## 14. Build 4: TodoApp

**File:** `lessons/module-02/TodoApp.tsx`

```tsx
import { useState } from "react";
import { Pressable, ScrollView, Text, TextInput, View } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { Ionicons } from "@expo/vector-icons";
import AppButton from "../../components/AppButton";

type Todo = {
  id: string;
  title: string;
  done: boolean;
};

export default function TodoApp() {
  const [text, setText] = useState("");
  const [todos, setTodos] = useState<Todo[]>([]);

  const remaining = todos.filter((t) => !t.done).length;

  function addTodo() {
    const title = text.trim();
    if (!title) return;

    setTodos((prev) => [
      { id: Date.now().toString(), title, done: false },
      ...prev,
    ]);
    setText("");
  }

  function toggleTodo(id: string) {
    setTodos((prev) =>
      prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t))
    );
  }

  function deleteTodo(id: string) {
    setTodos((prev) => prev.filter((t) => t.id !== id));
  }

  return (
    <SafeAreaView className="flex-1 bg-gray-100 dark:bg-black">
      <View className="gap-3 p-4">
        <Text className="text-3xl font-bold text-black dark:text-white">
          My Todos
        </Text>

        <View className="flex-row items-center gap-2">
          <TextInput
            className="flex-1 rounded-xl border border-gray-300 bg-white px-4 py-3 text-base text-black dark:border-neutral-700 dark:bg-neutral-900 dark:text-white"
            placeholder="What needs doing?"
            placeholderTextColor="#9ca3af"
            value={text}
            onChangeText={setText}
            onSubmitEditing={addTodo}
            returnKeyType="done"
          />
          <AppButton title="Add" onPress={addTodo} disabled={!text.trim()} />
        </View>

        <Text className="text-gray-500 dark:text-gray-400">
          {remaining} remaining of {todos.length}
        </Text>
      </View>

      <ScrollView
        contentContainerClassName="gap-2 px-4 pb-8"
        keyboardShouldPersistTaps="handled"
      >
        {todos.length === 0 ? (
          <Text className="mt-10 text-center text-gray-500 dark:text-gray-400">
            Nothing here yet. Add your first todo.
          </Text>
        ) : (
          todos.map((todo) => (
            <View
              key={todo.id}
              className="flex-row items-center gap-3 rounded-xl bg-white p-4 dark:bg-neutral-900"
            >
              <Pressable
                onPress={() => toggleTodo(todo.id)}
                className="flex-1 flex-row items-center gap-3"
              >
                <Ionicons
                  name={todo.done ? "checkmark-circle" : "ellipse-outline"}
                  size={24}
                  color={todo.done ? "#16a34a" : "#9ca3af"}
                />
                <Text
                  className={`flex-1 text-base ${
                    todo.done
                      ? "text-gray-400 line-through"
                      : "text-black dark:text-white"
                  }`}
                >
                  {todo.title}
                </Text>
              </Pressable>

              <Pressable onPress={() => deleteTodo(todo.id)} hitSlop={10}>
                <Ionicons name="trash-outline" size={22} color="#ef4444" />
              </Pressable>
            </View>
          ))
        )}
      </ScrollView>
    </SafeAreaView>
  );
}
```

**Explanation**

*Data and state*

- `type Todo` describes one item: `id`, `title`, `done`.
- `text` is the input's value. `todos` is the list. Both are state.
- `remaining` is **computed** from `todos` each render. No extra state, no effect.

*The three operations*

- **`addTodo`**:
  - `text.trim()` removes spaces at the ends. `if (!title) return;` ignores empty input.
  - It builds a **new** array with `[newItem, ...prev]`, putting the newest first.
  - `Date.now().toString()` makes a simple unique id. Later, the database gives us real ids.
  - `setText("")` clears the input.
- **`toggleTodo`** uses `map`. For the matching id it returns a **copy** with `done` flipped (`{ ...t, done: !t.done }`). Other items are returned unchanged.
- **`deleteTodo`** uses `filter` to keep everything except the matching id.

These three patterns (new array with spread, `map` to change one, `filter` to remove one) are how you update lists in state, all your career.

*The input*

- `value` and `onChangeText` make it controlled.
- `onSubmitEditing={addTodo}` runs when the user taps the keyboard's return key.
- The Add button is `disabled` when the trimmed text is empty.

*The list*

- A ternary shows an **empty state** when there are no todos, or the list otherwise.
- `todos.map(...)` makes a row for each item with `key={todo.id}`.
- The row has two separate `Pressable`s: one for toggling (the icon and title), one for deleting (the trash icon).
- The icon, its color and the text style all depend on `todo.done`.
- `hitSlop={10}` makes the small trash icon easier to tap.
- `keyboardShouldPersistTaps="handled"` lets a tap on a row work while the keyboard is open.

**Try:** add a "Clear completed" button that removes all done items (hint: `filter` for `!t.done`).

---

## 15. Build 5: LoginForm with validation

First create the hook.

**File:** `lessons/module-02/useToggle.ts`

```ts
import { useState } from "react";

export function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = () => setValue((v) => !v);
  return [value, toggle] as const;
}
```

**File:** `lessons/module-02/LoginForm.tsx`

```tsx
import { useRef, useState } from "react";
import {
  Alert,
  Keyboard,
  KeyboardAvoidingView,
  Platform,
  Pressable,
  ScrollView,
  Text,
  TextInput,
  View,
} from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { Ionicons } from "@expo/vector-icons";
import AppButton from "../../components/AppButton";
import { useToggle } from "./useToggle";

const EMAIL_PATTERN = /^\S+@\S+\.\S+$/;

export default function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [submitted, setSubmitted] = useState(false);
  const [showPassword, toggleShowPassword] = useToggle(false);

  const passwordRef = useRef<TextInput>(null);

  // Derived values: computed from state, not stored in state.
  const trimmedEmail = email.trim();
  const emailError = !trimmedEmail
    ? "Email is required"
    : !EMAIL_PATTERN.test(trimmedEmail)
      ? "Enter a valid email"
      : "";
  const passwordError =
    password.length < 6 ? "Password must be at least 6 characters" : "";

  function handleSubmit() {
    Keyboard.dismiss();
    setSubmitted(true);
    if (emailError || passwordError) return;

    Alert.alert("Logged in", `Welcome, ${trimmedEmail}`);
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
          <Text className="text-3xl font-bold text-black dark:text-white">
            Welcome back
          </Text>
          <Text className="mb-2 text-gray-500 dark:text-gray-400">
            Log in to continue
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
                returnKeyType="done"
                onSubmitEditing={handleSubmit}
              />
              <Pressable onPress={toggleShowPassword} hitSlop={10}>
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

          <AppButton title="Log in" onPress={handleSubmit} />
        </ScrollView>
      </KeyboardAvoidingView>
    </SafeAreaView>
  );
}
```

**Explanation**

*State*

- `email`, `password`: the two controlled inputs.
- `submitted`: becomes `true` after the first press of "Log in". We only show errors after that, so the form doesn't scream at the user before they've typed anything.
- `showPassword` and `toggleShowPassword` come from our custom hook.

*Derived values*

- `emailError` and `passwordError` are **computed on every render** from `email` and `password`. They are not state, so they can never be out of sync.
- The nested ternary reads: empty → "required"; not matching the pattern → "valid email"; otherwise no error (`""`).
- `EMAIL_PATTERN` is a regular expression. `^\S+@\S+\.\S+$` means: some non-space characters, an `@`, more non-space characters, a dot, more non-space characters. It is a basic check, not a perfect one. The real check is the server in Module 9.

*Submitting*

- `Keyboard.dismiss()` closes the keyboard.
- `setSubmitted(true)` turns the error messages on.
- `if (emailError || passwordError) return;` stops when something is wrong. Empty strings are falsy, so no error means we continue.
- `Alert.alert` shows a native pop-up. In Module 9 this becomes a real API call.

*Refs and focus*

- `passwordRef` points to the password `TextInput`. Pressing return on the email field calls `passwordRef.current?.focus()` and jumps to the next field. `returnKeyType="next"` and `"done"` make the keyboard's return key say the right thing.

*Showing errors*

- `submitted && emailError ? <Text/> : null`: `submitted` is a boolean and `emailError` is a string, but the **ternary** with `null` is used, so we avoid the "string/number on the left of `&&`" trap. An empty string `""` can't leak onto the screen.

*Password toggle*

- The input and the eye icon sit in one `flex-row` box. The `TextInput` has `flex-1` so the icon stays at the right.
- `secureTextEntry={!showPassword}` hides the characters unless the toggle is on.

*Keyboard layout*

- `KeyboardAvoidingView` moves content when the keyboard opens. `Platform.OS` picks the right `behavior` for each system.
- `ScrollView` with `grow justify-center` centers the form when it's short, and lets it scroll when the keyboard shrinks the space.
- `keyboardShouldPersistTaps="handled"` lets the first tap on "Log in" work while the keyboard is open.

**Try these tests**

1. Press "Log in" with empty fields. Both errors appear.
2. Type `abc` as the email. "Enter a valid email" appears.
3. Type a valid email and a 3-character password. Only the password error shows.
4. Fix both. The alert appears.
5. Tap the eye icon. The password shows and hides.
6. On the email field, press return. The cursor jumps to the password field.

---

## 16. Challenges

1. **Counter:** add a "step" input so the user chooses how much `+` and `-` change the count. Remember inputs give strings, so use `Number(...)`.
2. **TodoApp:** add a "Clear completed" button. Show it only when at least one todo is done.
3. **TodoApp:** add an edit mode. Long-pressing a row (`onLongPress`) puts its title into the input, and Add becomes Save.
4. **LoginForm:** make it a **Sign up** form with a "Confirm password" field. Show an error when the two passwords differ.
5. **Custom hook:** write `useCounter(initial)` that returns `{ count, increment, decrement, reset }`, then rewrite Counter to use it.
6. **Stopwatch:** add tenths of a second. Think about the interval time and how you display it.

---

## 17. Common errors

| Symptom | Cause and fix |
|---|---|
| "Text strings must be rendered within a `<Text>`" after adding `&&` | A number or string on the left of `&&`. Use `> 0` or a ternary with `null`. |
| Screen doesn't update after changing a list | You mutated the array (`push`). Make a new array instead. |
| Counter adds 1 when it should add 2 | Stale value. Use `setCount((c) => c + 1)`. |
| Timer speeds up or keeps running | Missing cleanup in `useEffect`. |
| Warning: "Each child in a list should have a unique key" | Add `key={item.id}` to the outer element inside `map`. |
| "Rendered more hooks than during the previous render" | A hook is inside an `if` or loop. Move it to the top level. |
| Typing is laggy or resets | The input is controlled but its `onChangeText` isn't updating state. |
| First tap on a button just closes the keyboard | Add `keyboardShouldPersistTaps="handled"` to the `ScrollView`. |
| Keyboard covers the input | Check `KeyboardAvoidingView` is wrapping the content, and test the `behavior` value for your phone. |
| TypeScript: "Object is possibly null" on a ref | Use `ref.current?.focus()`. |

---

## 18. Self-check questions and answers

**Questions**

1. Why is `setCount(count + 1)` twice in a row different from using the functional form?
2. Why can't you `push` into a state array?
3. What goes wrong with `{items.length && <Text>…</Text>}`?
4. What does each dependency array do: `[]`, `[running]`, none?
5. Why do you need to return a cleanup function from an effect that starts a timer?
6. What is a controlled input?
7. Why is `emailError` computed in the component body instead of stored in state?
8. Why do list items need a `key`?
9. What does `keyboardShouldPersistTaps="handled"` fix?
10. What makes a function a custom hook?

**Answers**

1. Both calls read the same old `count`, so the total is +1. The functional form gives each call the latest value, so the total is +2.
2. React redraws only when it sees a new value. The same array object means no redraw.
3. If `items.length` is `0`, the `0` is rendered outside `<Text>`, and React Native crashes. Use `items.length > 0 && …`.
4. `[]` runs once after the first render. `[running]` runs after the first render and whenever `running` changes. No array runs after every render.
5. Without cleanup, the timer keeps running after the screen changes or the effect re-runs, so you get several timers and updates on a component that no longer exists.
6. An input whose displayed value comes from state (`value`) and whose changes write back to state (`onChangeText`).
7. A value that can be calculated from existing state should be calculated, because stored copies can drift out of sync.
8. `key` lets React match items between renders, so it updates, adds and removes the right ones.
9. Without it, the first tap while the keyboard is open only closes the keyboard and doesn't reach the button.
10. Its name starts with `use`, and it calls other hooks to share stateful logic.

---

## 19. Checklist and Git

- [ ] Module 1 is complete and the app still runs
- [ ] `AppButton` is built and used in more than one place
- [ ] Counter works, and I understand the functional update
- [ ] Stopwatch works, and I saw what missing cleanup does
- [ ] TodoApp adds, toggles and deletes
- [ ] I can write `map`, `filter` and spread updates without looking
- [ ] LoginForm shows the right errors and the password toggle works
- [ ] Pressing return on email jumps to password
- [ ] The keyboard doesn't hide the fields on my phone
- [ ] I can explain the `0` trap
- [ ] I wrote `useToggle` and understand custom hooks
- [ ] Committed and pushed to GitHub

### Git

```bash
git add .
git commit -m "module-02: AppButton, counter, stopwatch, todo, login form"
git tag module-02-complete
git push
git push --tags
```

**Next:** Module 3, Lists and performance (`FlatList`, `SectionList`, pull to refresh, infinite scroll, loading and empty states).
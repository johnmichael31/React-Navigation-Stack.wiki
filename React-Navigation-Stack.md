Here's a step-by-step guide to installing and setting up stacks using React Navigation, including creating screens and styling them. I'll also include an image in the profile screen and add some common UI components.

---

## **Step 1: Create a New React Native Project**
If you don’t have an existing project, start with:

```bash
npx create-expo-app@latest --template react-navigation/template myNavigationApp
cd myNavigationApp
```

If you already have a project, you can skip this step and move on to the installation.

---

## **Step 2: Install Required Dependencies**
React Navigation requires some dependencies for proper functioning. Install them with:

```bash
npm install @react-navigation/native
```

Next, install the dependencies required by most navigators:

```bash
npx expo install react-native-screens react-native-safe-area-context
```

---

## **Step 3: Install the Native Stack Navigator**
Now, install the native stack navigator:

```bash
npm install @react-navigation/native-stack
```

Install additional components from `@react-navigation/elements`:

```bash
npm install @react-navigation/elements
```

---


## **Step 4: Run the App**
In your terminal, start the app:

```bash
npx expo start
```
# **Activity: Enhancing React Native Screens**  

## **Objective**  
In this activity, you will modify the contents of existing screens in a React Native project while keeping their filenames unchanged. You will update text, add an image, and modify button labels while ensuring the navigation remains functional.  

---

## **Instructions**  

### **Modification Guidelines:**  
1. **DO NOT rename any files.** Keep the filenames the same:  
   - `Home.tsx`  
   - `NotFound.tsx`  
   - `Profile.tsx`  
   - `Settings.tsx`  
   - `Updates.tsx`  
   
2. Modify the content inside each file as instructed below.  
3. Ensure that navigation between screens remains functional.  
4. After making the changes, run the app using `npx expo start` to verify your updates.  
5. **Submit screenshots** of each modified screen as proof of completion.  

---

## **Task Breakdown**  

### **1. Home Screen (`Home.tsx`)**  
✅ Change the welcome text.  
✅ Modify the button text.  

import { Button, Text } from '@react-navigation/elements';
import { StyleSheet, View } from 'react-native';

export function Home() {
  return (
    <View style={styles.container}>
      <Text>Home Screen</Text>
      {/* TODO: Change the Home Screen message */}
      <Text>Open up 'src/App.tsx' to start working on your app!</Text>
      {/* TODO: Modify the button text */}
      <Button screen="Profile" params={{ user: 'jane' }}>
        Go to Profile
      </Button>
      <Button screen="Settings">Go to Settings</Button>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    gap: 10,
  },
});

---

### **2. Not Found Screen (`NotFound.tsx`)**  
✅ Change the error message text.  
✅ Modify the "Go Back" button label.  

import { Text, Button } from '@react-navigation/elements';
import { StyleSheet, View } from 'react-native';

export function NotFound() {
  return (
    <View style={styles.container}>
      {/* TODO: Change the not found message */}
      <Text>404</Text>
      <Button screen="HomeTabs">Go to Home</Button>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    gap: 10,
  },
});

---

### **3. Profile Screen (`Profile.tsx`)**  
✅ Add a profile image.  
✅ Change the update text.  
✅ Modify the settings button label.  

```tsx
import { Text } from '@react-navigation/elements';
import { StaticScreenProps } from '@react-navigation/native';
import { StyleSheet, View } from 'react-native';

type Props = StaticScreenProps<{
  user: string;
}>;

export function Profile({ route }: Props) {
  return (
    <View style={styles.container}>
      {/* TODO: Add a profile image */}
      <Text>{route.params.user}'s Profile</Text>
      {/* TODO: Add text description */}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    gap: 10,
  },
});

```

---

### **4. Settings Screen (`Settings.tsx`)**  
✅ Change the description text.  
✅ Modify the "Save" button text.  

```tsx

import { Text } from '@react-navigation/elements';
import { StyleSheet, View } from 'react-native';

export function Settings() {
  return (
    <View style={styles.container}>
     {/* TODO: Modify the description text and add a styles*/}
      <Text>Settings Screen</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    gap: 10,
  },
  row: {
    flexDirection: 'row',
    gap: 10,
  },
});
```

---

### **5. Updates Screen (`Updates.tsx`)**  
✅ Change the title.  
✅ Modify the update list text.  

```tsx
import { Text } from '@react-navigation/elements';
import { StyleSheet, View } from 'react-native';

export function Updates() {
  return (
    <View style={styles.container}>
      {/* TODO: Modify the title */}
      <Text>Updates Screen</Text>
      {/* TODO: Add the update list */}
      <Text>✔️ Feature A has been added!</Text>
      <Text>✔️ Bug fixes and improvements.</Text>
      <Text>✔️ Dark mode is now available.</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    gap: 10,
  },
});
```

---

## **Submission Guidelines**  

📌 **Submit the following:**  
1. Screenshots of all modified screens rename them base on their filename:  
   - `Home.tsx`  
   - `NotFound.tsx`  
   - `Profile.tsx`  
   - `Settings.tsx`  
   - `Updates.tsx`  
2. Ensure that the profile image, updated text, and button modifications are clearly visible in the screenshots.  
3. Verify that navigation between screens works as expected.  




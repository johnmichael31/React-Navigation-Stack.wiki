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

```tsx
import React from 'react';
import { View, Text, Button, StyleSheet } from 'react-native';

const Home = ({ navigation }) => {
  return (
    <View style={styles.container}>
      {/* TODO: Change the welcome message */}
      <Text style={styles.title}>Welcome to Your Custom App!</Text>

      {/* TODO: Modify the button text */}
      <Button 
        title="Start Exploring" // Change this text
        onPress={() => navigation.navigate('Updates')}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    backgroundColor: '#fff',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 20,
  },
});

export default Home;
```

---

### **2. Not Found Screen (`NotFound.tsx`)**  
✅ Change the error message text.  
✅ Modify the "Go Back" button label.  

```tsx
import React from 'react';
import { View, Text, Button, StyleSheet } from 'react-native';

const NotFound = ({ navigation }) => {
  return (
    <View style={styles.container}>
      {/* TODO: Change the error message */}
      <Text style={styles.title}>Oops! This page does not exist.</Text>

      {/* TODO: Modify the button text */}
      <Button 
        title="Return Home" // Change this label
        onPress={() => navigation.navigate('Home')}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    backgroundColor: '#fff',
  },
  title: {
    fontSize: 22,
    fontWeight: 'bold',
    color: 'red',
    marginBottom: 15,
  },
});

export default NotFound;
```

---

### **3. Profile Screen (`Profile.tsx`)**  
✅ Add a profile image.  
✅ Change the update text.  
✅ Modify the settings button label.  

```tsx
import React from 'react';
import { View, Text, Button, Image, StyleSheet } from 'react-native';

const Profile = ({ navigation }) => {
  return (
    <View style={styles.container}>
      {/* TODO: Add a profile image */}
      <Image 
        source={{ uri: 'https://your-image-url.com/profile.jpg' }} // Replace with an actual image URL
        style={styles.profileImage}
      />

      <Text style={styles.title}>User Profile</Text>

      {/* TODO: Modify the update text */}
      <Text style={styles.updateText}>
        Your latest updates are available here. Check them out!
      </Text>

      {/* TODO: Modify the button text */}
      <Button 
        title="Edit Preferences" // Change this label
        color="blue"
        onPress={() => navigation.navigate('Settings')}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    backgroundColor: '#fff',
  },
  profileImage: {
    width: 100,
    height: 100,
    borderRadius: 50,
    marginBottom: 20,
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 10,
  },
  updateText: {
    fontSize: 16,
    textAlign: 'center',
    marginBottom: 20,
    paddingHorizontal: 20,
  },
});

export default Profile;
```

---

### **4. Settings Screen (`Settings.tsx`)**  
✅ Change the description text.  
✅ Modify the "Save" button text.  

```tsx
import React from 'react';
import { View, Text, Button, StyleSheet } from 'react-native';

const Settings = () => {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Settings</Text>

      {/* TODO: Modify the description text */}
      <Text style={styles.description}>
        Adjust your preferences to personalize your experience.
      </Text>

      {/* TODO: Modify the button text */}
      <Button 
        title="Apply Changes" // Change "Save" to "Apply Changes"
        color="green"
        onPress={() => alert('Settings Applied!')}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    backgroundColor: '#f0f0f0',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 20,
  },
  description: {
    fontSize: 16,
    textAlign: 'center',
    marginBottom: 20,
    paddingHorizontal: 20,
  },
});

export default Settings;
```

---

### **5. Updates Screen (`Updates.tsx`)**  
✅ Change the title.  
✅ Modify the update list text.  

```tsx
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

const Updates = () => {
  return (
    <View style={styles.container}>
      {/* TODO: Modify the title */}
      <Text style={styles.title}>Latest Updates</Text>

      {/* TODO: Modify the update list */}
      <Text style={styles.updateText}>✔️ Feature A has been added!</Text>
      <Text style={styles.updateText}>✔️ Bug fixes and improvements.</Text>
      <Text style={styles.updateText}>✔️ Dark mode is now available.</Text>
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    backgroundColor: '#fff',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 10,
  },
  updateText: {
    fontSize: 16,
    marginBottom: 5,
  },
});

export default Updates;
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
4. Submit your screenshots as a `.zip` file or individual images.  

🚀 **Once completed, submit your work before the deadline!**


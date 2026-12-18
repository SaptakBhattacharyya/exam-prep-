# Sample Question Paper – Solved (Expo SDK 54)

---

## Section A – 3 Marks Questions

*(Each answer is structured into crisp, point-wise lines and concise code blocks so that writing one line and leaving one blank line fills approximately **1 full examination page**.)*

---

### **Q1.** What is the purpose of the `expo-network` package in React Native? Write any two methods provided by this package.

**Answer:**

**Purpose of `expo-network`:**
* `expo-network` is an Expo SDK package used to access information about the device's current network state and connectivity.
* It helps developers check whether the device is connected to the internet, identify the connection type (Wi-Fi, Cellular, Ethernet, or None), and retrieve network details such as the IP address.
* It is commonly used to handle offline states, prevent failed API requests, show "No Internet Connection" banners, and pause heavy downloads on cellular networks.
* In Expo SDK 54, it also provides reactive hooks like `useNetworkState()` alongside asynchronous methods.

**Two Methods Provided by `expo-network`:**
1. **`Network.getNetworkStateAsync()`**:
   * Returns a Promise resolving to a `NetworkState` object containing `type` (e.g., `WIFI`, `CELLULAR`), `isConnected` (boolean), and `isInternetReachable` (boolean).
   * Used to verify active internet availability before making network calls.
2. **`Network.getIpAddressAsync()`**:
   * Returns a Promise resolving to the device's current local IPv4 address as a string (e.g., `"192.168.1.10"`).
   * Useful for debugging, local server communication, and network diagnostics.

*(Additional method for reference: `Network.isAirplaneModeEnabledAsync()` checks whether airplane mode is turned on for Android devices.)*

---

### **Q2.** Differentiate between `ScrollView` and `FlatList` in React Native. Write at least two differences.

**Answer:**

Both `ScrollView` and `FlatList` are used to display scrollable content in React Native, but they differ significantly in how they render items and manage memory.

| Feature | `ScrollView` | `FlatList` |
| :--- | :--- | :--- |
| **Rendering Mechanism** | Renders **all** child components at once immediately when mounted. | Uses **lazy loading** (virtualization) and renders only the items currently visible on screen. |
| **Performance & Memory** | Consumes high memory and slows down when displaying large lists. | Highly optimized for performance and uses minimal memory even with thousands of items. |
| **Best Use Case** | Best for short, static content like forms, settings screens, or small pages. | Best for large, dynamic data lists such as chat messages, product feeds, or contacts. |
| **Data Handling** | Accepts child components directly inside `<ScrollView>...</ScrollView>`. | Accepts a `data` array prop, `renderItem` function, and `keyExtractor` prop. |
| **Built-in Features** | Lacks built-in list utilities like separators or infinite scroll triggers. | Provides built-in support for `ItemSeparatorComponent`, `ListHeaderComponent`, pull-to-refresh, and `onEndReached`. |

---

### **Q3.** What is Expo? Write any three advantages of using Expo in React Native development.

**Answer:**

**What is Expo?**
* Expo is an open-source framework and platform built around React Native that simplifies developing, building, testing, and deploying universal apps for Android, iOS, and Web from a single JavaScript/TypeScript codebase.
* It provides a managed workflow, a rich set of pre-built native SDK modules (such as Camera, Location, and Notifications), and cloud services via EAS (Expo Application Services).

**Three Advantages of Using Expo:**
1. **Zero Native Setup & Fast Start:**
   * Developers do not need to configure Xcode or Android Studio initially to start building and running apps.
   * Apps can be previewed instantly on a physical phone using the **Expo Go** app or development builds.
2. **Rich Built-in Expo SDK:**
   * Expo includes well-maintained, cross-platform libraries (`expo-camera`, `expo-location`, `expo-file-system`, `expo-notifications`, etc.) that work out of the box without manual native linking.
3. **Simplified Builds and Over-the-Air (OTA) Updates:**
   * Using **EAS Build**, developers can compile Android (`.apk`/`.aab`) and iOS (`.ipa`) binaries in the cloud without needing a Mac for iOS builds.
   * **EAS Update** allows pushing JavaScript and asset bug fixes directly to users without waiting for App Store or Play Store review.

---

### **Q4.** Write the names of any three methods used in Expo Clipboard.

**Answer:**

The `expo-clipboard` package allows a React Native application to interact with the device's system clipboard for reading and writing text, images, or URLs.

**Three Methods Used in Expo Clipboard:**
1. **`Clipboard.setStringAsync(text)`**:
   * Copies the specified string into the device's system clipboard asynchronously.
   * Example: Copying a referral code or OTP when a user taps a "Copy" button.
2. **`Clipboard.getStringAsync()`**:
   * Retrieves the current text content stored in the device's clipboard as a Promise resolving to a string.
   * Example: Pasting a copied link or verification code into an input field.
3. **`Clipboard.hasStringAsync()`**:
   * Checks whether the device clipboard currently contains any text content and returns a Promise resolving to a boolean (`true` or `false`).
   * Example: Enabling or disabling a "Paste" button based on clipboard availability.

*(Other valid methods: `Clipboard.setImageAsync()`, `Clipboard.getImageAsync()`, and `Clipboard.hasImageAsync()`.)*

---

### **Q5.** What is the difference between `View` and `SafeAreaView` in React Native? Write at least two differences.

**Answer:**

In React Native (and Expo SDK 54 using `react-native-safe-area-context`), both `View` and `SafeAreaView` act as layout containers, but they handle device screen boundaries differently.

| Feature | `View` | `SafeAreaView` |
| :--- | :--- | :--- |
| **Primary Purpose** | Fundamental building block for creating UI layouts, grouping components, and applying Flexbox styling. | Specialized container that renders content strictly within the visible, unobstructed "safe" area of the screen. |
| **Handling System Overlays** | Does **not** automatically account for notches, Dynamic Island, status bars, or bottom home indicators. | Automatically applies top, bottom, left, and right padding to prevent UI elements from overlapping system bars or notches. |
| **Usage Scope** | Used everywhere inside screens to structure cards, rows, columns, and buttons. | Typically used as the root wrapper of a screen (recommended from `react-native-safe-area-context` in Expo SDK 54 for consistent Android and iOS support). |
| **Padding Behavior** | Uses only the explicit padding/margins defined by the developer in styles. | Dynamically adjusts padding based on the specific device's hardware insets and screen orientation. |

---

### **Q6.** What is the purpose of Permissions in Expo? Give two examples of features that require permissions.

**Answer:**

**Purpose of Permissions in Expo:**
* Permissions are a security and privacy mechanism enforced by Android and iOS to protect sensitive user data and device hardware.
* In Expo, permission APIs allow an app to check whether access has already been granted and to display a native system dialog requesting explicit user consent before accessing protected resources.
* If permission is denied, the app can handle it gracefully by displaying an informative message instead of crashing.
* Expo provides dedicated methods (e.g., `requestPermissionsAsync()`, `requestForegroundPermissionsAsync()`) and React hooks (e.g., `useCameraPermissions()`) to manage permission states cleanly.

**Two Examples of Features Requiring Permissions:**
1. **Camera Access (`expo-camera`):**
   * Requires user permission (`useCameraPermissions()` or `Camera.requestCameraPermissionsAsync()`) before opening the live camera preview, taking photos, or scanning QR/barcodes.
2. **Location Services (`expo-location`):**
   * Requires foreground or background location permission (`Location.requestForegroundPermissionsAsync()`) before reading the device's GPS latitude and longitude for maps or navigation.

*(Other valid examples: Contacts via `expo-contacts`, Media Library via `expo-image-picker`, and Push/Local Notifications via `expo-notifications`.)*

---

### **Q7.** Write the names of any three methods used to perform file operations in Expo File System.

**Answer:**

The `expo-file-system` package provides access to the local file system stored on the user's device for reading, writing, copying, and managing files.

**Three Methods for File Operations in Expo File System:**

*(In Expo SDK 54, `expo-file-system` provides the modern class-based `File`/`Directory` API, while the classic async functions are available under `expo-file-system/legacy`.)*

1. **`file.write(content)`** *(Legacy: `FileSystem.writeAsStringAsync(fileUri, contents)`)*:
   * Writes text or binary data into a file at the specified path, creating the file if it does not already exist.
2. **`file.text()`** *(Legacy: `FileSystem.readAsStringAsync(fileUri)`)*:
   * Reads the entire contents of a file from local storage and returns it as a UTF-8 string.
3. **`file.delete()`** *(Legacy: `FileSystem.deleteAsync(fileUri)`)*:
   * Permanently deletes a specified file or directory from the device's local storage.

*(Other valid methods: `file.copy()` / `copyAsync()`, `file.move()` / `moveAsync()`, `File.downloadFileAsync()` / `downloadAsync()`, and `directory.create()` / `makeDirectoryAsync()`.)*

---

### **Q8.** What is the purpose of the `expo-location` package in React Native? Write any three commonly used methods.

**Answer:**

**Purpose of `expo-location`:**
* `expo-location` is an Expo SDK module that enables React Native apps to access the device's geolocation services (GPS, Wi-Fi, and cellular positioning).
* It allows apps to fetch the user's current coordinates, continuously track location updates in real time, monitor geofences, and convert between addresses and geographic coordinates (geocoding).

**Three Commonly Used Methods:**
1. **`Location.requestForegroundPermissionsAsync()`**:
   * Prompts the user to grant permission to access location data while the app is open in the foreground.
2. **`Location.getCurrentPositionAsync(options)`**:
   * Fetches a one-time reading of the device's current geographic coordinates (latitude, longitude, altitude, and accuracy).
3. **`Location.watchPositionAsync(options, callback)`**:
   * Subscribes to continuous location updates and invokes the callback function whenever the user's position changes based on time or distance intervals.

*(Other valid methods: `getLastKnownPositionAsync()`, `geocodeAsync()`, and `reverseGeocodeAsync()`.)*

---

### **Q9.** What is the purpose of `watchPositionAsync()`? Explain its use with one real-life example.

**Answer:**

**Purpose of `watchPositionAsync()`:**
* `watchPositionAsync(options, callback)` is a method in `expo-location` used to continuously track the user's live geographic location over time rather than fetching it just once.
* Developers can configure tracking sensitivity using options such as `accuracy` (e.g., `Location.Accuracy.High`), `timeInterval` (minimum milliseconds between updates), and `distanceInterval` (minimum meters moved before triggering an update).
* Whenever the device moves past the defined threshold, the provided callback function executes automatically with the updated `location` object.
* It returns a subscription object whose `.remove()` method should be called on component unmount to save battery and prevent memory leaks.

**Real-Life Example:**
* **Ride-Sharing or Food Delivery Apps (e.g., Uber, Zomato, Swiggy):**
  * While a delivery partner is riding toward a customer's address, the app uses `watchPositionAsync()` to continuously capture updated GPS coordinates every few meters.
  * These live coordinates are sent to the server so the customer can watch the rider's icon move smoothly in real time on the map and receive an accurate Estimated Time of Arrival (ETA).

---

### **Q10.** Given the following array of fruits, write a React Native program using the `FlatList` component to display all the fruits on the screen.

**Answer:**

```jsx
import React from 'react';
import { StyleSheet, Text, View, FlatList } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';

const fruits = [
  { id: "1", name: "Apple" },
  { id: "2", name: "Banana" },
  { id: "3", name: "Mango" },
  { id: "4", name: "Orange" },
  { id: "5", name: "Grapes" }
];

export default function App() {
  const renderFruitItem = ({ item }) => (
    <View style={styles.itemBox}>
      <Text style={styles.itemText}>{item.name}</Text>
    </View>
  );

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.heading}>Fruit List</Text>
      <FlatList
        data={fruits}
        keyExtractor={(item) => item.id}
        renderItem={renderFruitItem}
      />
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 20, backgroundColor: '#f5f5f5' },
  heading: { fontSize: 22, fontWeight: 'bold', marginBottom: 15 },
  itemBox: {
    backgroundColor: '#ffffff',
    padding: 15,
    marginBottom: 10,
    borderRadius: 8,
  },
  itemText: { fontSize: 18, color: '#333' },
});
```

**Key Points:**
* `data={fruits}` supplies the array to `FlatList`.
* `keyExtractor={(item) => item.id}` assigns a unique key to each list item.
* `renderItem` wraps each fruit's `name` inside a `View` and `Text` component.

---

### **Q11.** Write a React Native program using the `expo-network` package to display the device's current IP address and network connection status on the screen.

**Answer:**

```jsx
import React, { useEffect, useState } from 'react';
import { StyleSheet, Text, View, Button } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';
import * as Network from 'expo-network';

export default function App() {
  const [ipAddress, setIpAddress] = useState('Fetching...');
  const [isConnected, setIsConnected] = useState(null);
  const [networkType, setNetworkType] = useState('Unknown');

  const fetchNetworkDetails = async () => {
    try {
      const ip = await Network.getIpAddressAsync();
      const state = await Network.getNetworkStateAsync();

      setIpAddress(ip);
      setIsConnected(state.isConnected);
      setNetworkType(state.type);
    } catch (error) {
      setIpAddress('Error fetching IP');
    }
  };

  useEffect(() => {
    fetchNetworkDetails();
  }, []);

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.title}>Network Information</Text>
      <View style={styles.card}>
        <Text style={styles.info}>IP Address: {ipAddress}</Text>
        <Text style={styles.info}>
          Status: {isConnected ? 'Connected' : 'Disconnected'}
        </Text>
        <Text style={styles.info}>Connection Type: {networkType}</Text>
      </View>
      <Button title="Refresh Status" onPress={fetchNetworkDetails} />
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', padding: 20 },
  title: { fontSize: 22, fontWeight: 'bold', textAlign: 'center', marginBottom: 20 },
  card: { backgroundColor: '#eef2f5', padding: 20, borderRadius: 10, marginBottom: 20 },
  info: { fontSize: 16, marginBottom: 8 },
});
```

---

### **Q12.** What is AsyncStorage in React Native? Write any two commonly used methods of AsyncStorage.

**Answer:**

**What is AsyncStorage?**
* `AsyncStorage` (from `@react-native-async-storage/async-storage`) is an asynchronous, unencrypted, persistent **key-value storage system** in React Native.
* It stores data locally on the user's device in string format so that data persists even after the app is closed or the device is restarted.
* It is commonly used to save user preferences (like dark mode), onboarding flags, cached JSON data, and basic session details.
* Because it is unencrypted, sensitive data like passwords or secret tokens should be stored in `expo-secure-store` instead.

**Two Commonly Used Methods:**
1. **`AsyncStorage.setItem(key, value)`**:
   * Saves a string `value` associated with a specific `key` in local storage.
   * For objects or arrays, the value must first be converted using `JSON.stringify()`.
2. **`AsyncStorage.getItem(key)`**:
   * Retrieves the stored string value for the given `key`, or returns `null` if the key does not exist.
   * Stored JSON strings can be converted back into JavaScript objects using `JSON.parse()`.

*(Other valid methods: `removeItem(key)`, `clear()`, and `getAllKeys()`.)*

---

### **Q13.** What is the difference between local notifications and push notifications?

**Answer:**

Both local and push notifications alert users with banners, sounds, or badges, but they differ in how and where they originate.

| Feature | Local Notifications | Push Notifications |
| :--- | :--- | :--- |
| **Origin / Source** | Generated and scheduled directly on the **user's device** by the app itself. | Sent from a **remote backend server** through services like Expo Push Service, FCM (Android), or APNs (iOS). |
| **Internet Requirement** | Works completely **offline** once scheduled on the device. | Requires an active **internet connection** to receive messages from the server. |
| **Setup Complexity** | Simple to implement; only requires notification permissions and a local trigger. | More complex; requires generating a device **Expo Push Token**, storing it on a server, and sending HTTP requests. |
| **Common Use Cases** | Daily alarms, medicine reminders, workout timers, and calendar alerts. | Chat messages, order delivery updates, breaking news, and promotional offers. |

---

### **Q14.** What is Expo Router? Write any three advantages of using Expo Router.

**Answer:**

**What is Expo Router?**
* Expo Router is a **file-based routing framework** for React Native and web applications built on top of React Navigation.
* Instead of manually defining route configurations in JavaScript files, every file created inside the `app/` directory automatically becomes a navigable screen or route (similar to Next.js).

**Three Advantages of Using Expo Router:**
1. **Automatic File-Based Routing:**
   * Creating a file like `app/profile.tsx` automatically creates the `/profile` route, eliminating boilerplate navigation setup and making project structure clean and predictable.
2. **Built-in Deep Linking & Universal Support:**
   * Every screen automatically gets a shareable URL that works seamlessly across Android, iOS, and Web without manually configuring deep-link mapping tables.
3. **Easy Layouts & Shared Navigation (`_layout.tsx`):**
   * Developers can easily configure Stack, Tab, or Drawer navigators for entire folders simply by adding a `_layout.tsx` file, enabling clean nested navigation and typed routes.

---

### **Q15.** Explain the purpose of the `getCurrentPositionAsync()` method in Expo Location.

**Answer:**

**Purpose of `getCurrentPositionAsync()`:**
* `Location.getCurrentPositionAsync(options)` is an asynchronous method in the `expo-location` package used to fetch the device's **current, real-time geographic position** once.
* Unlike `watchPositionAsync()`, it does not keep tracking continuously; it obtains a single fresh GPS fix and resolves a Promise with a `LocationObject`.

**Key Details & Behavior:**
* **Prerequisite:** The app must first request and obtain foreground location permission using `Location.requestForegroundPermissionsAsync()`.
* **Returned Data:** The resolved object contains a `coords` property (`latitude`, `longitude`, `altitude`, `accuracy`, `speed`, `heading`) and a `timestamp`.
* **Accuracy Option:** Developers can pass an accuracy level such as `Location.Accuracy.Balanced` or `Location.Accuracy.High` to balance precision against battery usage and response time.
* **Common Use Case:** Detecting a user's current city on app launch, tagging a photo with location, or finding nearby restaurants/ATMs.

---

### **Q16.** What is biometric authentication? Name any two biometric authentication types supported by mobile devices.

**Answer:**

**What is Biometric Authentication?**
* Biometric authentication is a security mechanism that verifies a user's identity using unique physical or biological characteristics rather than traditional passwords or PINs.
* In React Native (Expo), biometric checks are performed locally on the device using the `expo-local-authentication` package, leveraging the operating system's secure hardware (such as Android BiometricPrompt or iOS Secure Enclave).
* It provides both high security and fast, frictionless user experience for unlocking banking apps, confirming payments, or accessing private notes.

**Two Biometric Authentication Types Supported by Mobile Devices:**
1. **Fingerprint Recognition (`AuthenticationType.FINGERPRINT`):**
   * Scans the unique ridge patterns of a user's finger using an optical, capacitive, or ultrasonic sensor (e.g., Touch ID on iOS, Fingerprint Sensor on Android).
2. **Facial Recognition (`AuthenticationType.FACIAL_RECOGNITION`):**
   * Maps and verifies unique facial geometry using the front camera or depth sensors (e.g., Face ID on iOS, Face Unlock on Android).

*(Third supported type: Iris Recognition — `AuthenticationType.IRIS` on select Android devices.)*

---

### **Q17.** Write any three commonly used methods of the Expo Camera package.

**Answer:**

In Expo SDK 54, the `expo-camera` package uses the `CameraView` component (with a `ref`) and permission hooks to control device cameras.

**Three Commonly Used Methods of `expo-camera`:**
1. **`cameraRef.current.takePictureAsync(options)`**:
   * Captures a still photograph from the active `CameraView` and returns a Promise containing the image `uri`, `width`, `height`, and optional `base64` data.
2. **`cameraRef.current.recordAsync(options)`**:
   * Starts recording a video using the active camera and returns a Promise containing the recorded video's local `uri` once recording stops.
3. **`cameraRef.current.stopRecording()`**:
   * Stops an ongoing video recording session initiated by `recordAsync()`, finalizing and saving the video file.

*(Other valid methods/hooks: `Camera.requestCameraPermissionsAsync()`, `useCameraPermissions()`, and `getAvailablePictureSizesAsync()`.)*

---

### **Q18.** Differentiate between geocoding and reverse geocoding with one example of each.

**Answer:**

Geocoding and reverse geocoding are two opposite location conversion processes supported by `expo-location`.

| Feature | Geocoding | Reverse Geocoding |
| :--- | :--- | :--- |
| **Definition** | Converts a **human-readable address** or place name into **geographic coordinates** (latitude and longitude). | Converts **geographic coordinates** (latitude and longitude) into a **human-readable street address** or place name. |
| **Expo Method** | `Location.geocodeAsync(address)` | `Location.reverseGeocodeAsync({ latitude, longitude })` |
| **Input** | String address (e.g., city, street, landmark). | Numeric object containing `latitude` and `longitude`. |
| **Output** | Array of coordinate objects (`latitude`, `longitude`). | Array of address objects (`street`, `city`, `region`, `postalCode`, `country`). |

**Examples:**
* **Geocoding Example:** Entering `"Taj Mahal, Agra"` returns `{ latitude: 27.1751, longitude: 78.0421 }` to place a pin on a map.
* **Reverse Geocoding Example:** Passing `{ latitude: 23.0225, longitude: 72.5714 }` returns `"Ahmedabad, Gujarat, India"` to auto-fill a delivery address form.

---

### **Q19.** What is the purpose of `getLastKnownPositionAsync()` in Expo Location?

**Answer:**

**Purpose of `getLastKnownPositionAsync()`:**
* `Location.getLastKnownPositionAsync(options)` retrieves the most recent **cached geographic location** already stored by the device's operating system (from this app or another app).
* Its primary goal is to provide an **instant, low-battery location estimate** without turning on the GPS hardware and waiting several seconds for a fresh satellite fix.

**Key Characteristics:**
* **Fast Response:** Returns almost immediately compared to `getCurrentPositionAsync()`.
* **Possible `null` Return:** If the device was recently restarted, location services were turned off, or no cached position exists within the optional `maxAge` limit, it returns `null`.
* **Best Practice:** Apps often call `getLastKnownPositionAsync()` first to show the map immediately, and then call `getCurrentPositionAsync()` in the background to refine the marker to the exact current spot.

---

### **Q20.** What is the purpose of the `expo-clipboard` package in React Native?

**Answer:**

**Purpose of `expo-clipboard`:**
* `expo-clipboard` is an Expo SDK package that provides a cross-platform JavaScript API to read from and write to the device's **system clipboard** on Android, iOS, and Web.
* It allows seamless data transfer between the React Native app and other applications installed on the user's phone.

**Key Capabilities & Use Cases:**
* **Copy & Paste Text:** Apps can copy text (such as coupon codes, meeting links, account numbers, or error logs) with `setStringAsync()` and read copied text with `getStringAsync()`.
* **Media Support:** Supports copying and retrieving images (`setImageAsync()`, `getImageAsync()`) and checking clipboard content type (`hasStringAsync()`, `hasImageAsync()`).
* **Change Listeners:** Supports `addClipboardListener()` to detect when the user copies new content while the app is active.

---

### **Q21.** Differentiate between synchronous and asynchronous operations in React Native with one example.

**Answer:**

Because React Native runs JavaScript on a single thread, understanding synchronous vs. asynchronous execution is essential to keep the UI smooth and responsive.

| Feature | Synchronous Operations | Asynchronous Operations |
| :--- | :--- | :--- |
| **Execution Flow** | Executes line by line in strict order; each task must finish before the next starts. | Starts a task in the background and allows the rest of the code to continue running immediately. |
| **UI Blocking** | Long synchronous tasks **block the JS thread**, causing frozen screens and laggy animations. | **Non-blocking**; keeps the UI responsive while waiting for slow operations (network, storage, GPS). |
| **Syntax Used** | Standard sequential JavaScript statements. | Uses **Promises**, **`async` / `await`**, or callback functions. |

**Examples:**
* **Synchronous Example:** Calculating a total price in memory:
  ```javascript
  const total = price * quantity; // Executes immediately
  ```
* **Asynchronous Example:** Fetching saved user data from `AsyncStorage` or an API:
  ```javascript
  const name = await AsyncStorage.getItem('username'); // Runs without freezing the UI
  ```

---

### **Q22.** What is the purpose of the `Share` API in React Native?

**Answer:**

**Purpose of the `Share` API:**
* The built-in `Share` API (imported from `'react-native'`) allows an application to open the **native operating system sharing sheet** (Android Share Sheet / iOS Activity View Controller).
* It enables users to share text messages, URLs, or content from the app directly to other installed apps such as WhatsApp, Gmail, SMS, Telegram, Instagram, or Notes.

**Key Features:**
* **Primary Method:** `Share.share({ message, url, title })` opens the native share dialog asynchronously.
* **Result Handling:** Returns a Promise indicating whether the user completed the share (`Share.sharedAction`) or dismissed the dialog (`Share.dismissedAction`).
* **Common Use Cases:** Sharing product links, inviting friends with referral codes, or exporting text summaries.

---

### **Q23.** Write any three commonly used methods of Expo File System.

**Answer:**

The `expo-file-system` package provides reliable APIs for managing local files and folders inside an app's private storage directories.

**Three Commonly Used Methods of Expo File System:**

*(Showing Expo SDK 54 modern API alongside `expo-file-system/legacy` equivalents):*

1. **`File.downloadFileAsync(url, destination)`** *(Legacy: `FileSystem.downloadAsync(uri, fileUri)`)*:
   * Downloads a remote file (such as a PDF, image, or JSON file) from a web URL directly into the device's local storage.
2. **`file.copy(destination)`** *(Legacy: `FileSystem.copyAsync({ from, to })`)*:
   * Creates a duplicate copy of a file or directory from one local path to another.
3. **`file.move(destination)`** *(Legacy: `FileSystem.moveAsync({ from, to })`)*:
   * Moves or renames a file or directory to a new destination path in local storage.

*(Other valid methods: `file.write()` / `writeAsStringAsync()`, `file.text()` / `readAsStringAsync()`, `file.delete()` / `deleteAsync()`, and `directory.create()` / `makeDirectoryAsync()`.)*

---
---

## Section B – 6 Marks Questions

*(Each answer is written with thorough explanations, architecture breakdowns, or complete Expo SDK 54 code + step-by-step walkthroughs so that writing one line and leaving one blank line fills approximately **2 full examination pages**.)*

---

### **Q1.** Explain how to implement Contacts functionality in React Native using `expo-contacts`. Describe the process of requesting contact permissions and explain any four important contact properties.

**Answer:**

#### 1. Overview of `expo-contacts`
* `expo-contacts` is an official Expo SDK package that provides direct read and write access to the device's native address book on both Android and iOS.
* It allows applications to fetch contact lists, search for specific people, add new contacts, or display phone numbers and emails inside custom UI components like `FlatList`.
* **Installation:** `npx expo install expo-contacts`

#### 2. Process of Requesting Contact Permissions
Because contacts contain sensitive personal data, both Android and iOS strictly enforce runtime permission checks before exposing any records:
1. **Import the Module:** Import all methods using `import * as Contacts from 'expo-contacts';`.
2. **Request Permission Asynchronously:** Call `const { status } = await Contacts.requestPermissionsAsync();` inside a `useEffect` hook or button handler.
3. **Check the Status:**
   * If `status === 'granted'`, the app is authorized to query contacts.
   * If `status === 'denied'`, the app must not call `getContactsAsync()` and should instead show a polite fallback message explaining why access is needed.
4. **Fetch Contacts:** Once granted, call `Contacts.getContactsAsync({ fields: [...] })` specifying only the required fields to optimize speed and memory.

#### 3. Basic Implementation Example
```jsx
import * as Contacts from 'expo-contacts';

const loadContacts = async () => {
  const { status } = await Contacts.requestPermissionsAsync();
  if (status === 'granted') {
    const { data } = await Contacts.getContactsAsync({
      fields: [
        Contacts.Fields.Name,
        Contacts.Fields.PhoneNumbers,
        Contacts.Fields.Emails,
        Contacts.Fields.Company,
      ],
    });
    if (data.length > 0) {
      console.log('First Contact:', data[0]);
    }
  } else {
    alert('Permission to access contacts was denied.');
  }
};
```

#### 4. Four Important Contact Properties
Each item returned inside the `data` array is a `Contact` object with the following key properties:
1. **`id` (String):**
   * A unique system-generated identifier for each contact record.
   * Essential for uniquely identifying items in `FlatList`'s `keyExtractor` or updating/deleting a specific contact.
2. **`name` (String):**
   * The full display name of the contact (typically a combination of `firstName` and `lastName`, e.g., `"Aarav Patel"`).
   * Used as the primary label in contact lists and search filters.
3. **`phoneNumbers` (Array of Objects):**
   * An array containing all phone numbers saved under that contact (since a person can have multiple numbers like *mobile*, *home*, or *work*).
   * Each object contains `number` (the phone string), `label` (e.g., `"mobile"`), and `id`.
4. **`emails` (Array of Objects):**
   * An array containing all email addresses linked to the contact.
   * Each entry includes `email` (e.g., `"aarav@example.com"`) and `label` (e.g., `"work"` or `"personal"`).

*(Other notable properties include `firstName`, `lastName`, `company`, `jobTitle`, and `addresses`.)*

---

### **Q2.** Write a React Native program using the Share API to share a text message and a URL when the user clicks a button.

**Answer:**

#### 1. Overview
React Native includes a built-in `Share` API that invokes the native Android Share Sheet or iOS Activity View Controller. Passing `message` (and `url` for iOS) lets users distribute content across messaging, email, and social apps.

#### 2. Complete React Native Program
```jsx
import React, { useState } from 'react';
import { StyleSheet, Text, View, Button, Share, Alert } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';

export default function App() {
  const [shareStatus, setShareStatus] = useState('');

  const handleShare = async () => {
    const appUrl = 'https://docs.expo.dev';
    const messageText = `Check out the official Expo documentation to build awesome React Native apps! ${appUrl}`;

    try {
      const result = await Share.share({
        title: 'Learn React Native with Expo',
        message: messageText,
        url: appUrl, // Used primarily on iOS
      });

      if (result.action === Share.sharedAction) {
        if (result.activityType) {
          setShareStatus(`Shared successfully via ${result.activityType}`);
        } else {
          setShareStatus('Content shared successfully!');
        }
      } else if (result.action === Share.dismissedAction) {
        setShareStatus('Share dialog was dismissed.');
      }
    } catch (error) {
      Alert.alert('Share Error', error.message);
    }
  };

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.heading}>React Native Share Demo</Text>
      <Text style={styles.description}>
        Tap the button below to share a message and URL using the native sharing menu.
      </Text>

      <View style={styles.buttonWrapper}>
        <Button title="Share" onPress={handleShare} color="#2563EB" />
      </View>

      {shareStatus !== '' && (
        <Text style={styles.statusText}>{shareStatus}</Text>
      )}
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 24,
    backgroundColor: '#F8FAFC',
  },
  heading: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 12,
    color: '#0F172A',
  },
  description: {
    fontSize: 16,
    textAlign: 'center',
    color: '#475569',
    marginBottom: 24,
  },
  buttonWrapper: {
    width: '60%',
    marginBottom: 20,
  },
  statusText: {
    fontSize: 15,
    fontWeight: '600',
    color: '#16A34A',
    textAlign: 'center',
  },
});
```

#### 3. Explanation of Key Components
* **`Share.share()`:** Opens the platform's native share interface asynchronously. Including the URL inside `message` ensures it appears on Android, while the `url` property provides rich link previews on iOS.
* **`Share.sharedAction` & `Share.dismissedAction`:** Allows the app to verify whether the user actually completed sharing or closed the share sheet.
* **Error Handling:** Wrapping the call in `try...catch` prevents unhandled promise rejections if the share dialog fails to open.

---

### **Q3.** Explain Local Authentication in React Native using Expo Local Authentication. Describe biometric authentication, its types, and the steps involved in implementing it.

**Answer:**

#### 1. What is Expo Local Authentication?
* `expo-local-authentication` is an Expo SDK library that allows React Native apps to verify the user's identity locally using the device's built-in security mechanisms (biometrics or device passcode/PIN).
* No biometric data ever leaves the device; the operating system performs the verification securely and returns a simple `success: true` or `false` result to the app.
* **Installation:** `npx expo install expo-local-authentication`

#### 2. Biometric Authentication & Its Types
Biometric authentication confirms identity through unique biological traits rather than memorized credentials. `expo-local-authentication` supports three biometric types (retrievable via `supportedAuthenticationTypesAsync()`):
1. **Fingerprint (`AuthenticationType.FINGERPRINT`):** Uses Touch ID (iOS) or hardware fingerprint scanners (Android).
2. **Facial Recognition (`AuthenticationType.FACIAL_RECOGNITION`):** Uses Face ID (iOS) or Android Face Unlock.
3. **Iris Recognition (`AuthenticationType.IRIS`):** Uses infrared iris scanning on supported Android devices.

#### 3. Steps Involved in Implementing Local Authentication
1. **Step 1 – Check Hardware Compatibility:**
   * Call `LocalAuthentication.hasHardwareAsync()` to verify whether the device physically has a biometric sensor.
2. **Step 2 – Check Biometric Enrollment:**
   * Call `LocalAuthentication.isEnrolledAsync()` to confirm the user has actually registered at least one fingerprint or face in device settings.
3. **Step 3 – Identify Supported Types (Optional):**
   * Call `LocalAuthentication.supportedAuthenticationTypesAsync()` to customize UI labels (e.g., "Unlock with Face ID" vs. "Unlock with Fingerprint").
4. **Step 4 – Trigger Authentication Prompt:**
   * Call `LocalAuthentication.authenticateAsync(options)` with a clear `promptMessage`, `cancelLabel`, and `fallbackLabel` (to allow device PIN fallback if needed).
5. **Step 5 – Handle the Result:**
   * Inspect `result.success`: grant access to the protected screen if `true`, or display an error/retry option if `false`.

#### 4. Code Implementation Example
```jsx
import * as LocalAuthentication from 'expo-local-authentication';

const authenticateUser = async () => {
  const hasHardware = await LocalAuthentication.hasHardwareAsync();
  if (!hasHardware) {
    alert('Biometric hardware is not supported on this device.');
    return;
  }

  const isEnrolled = await LocalAuthentication.isEnrolledAsync();
  if (!isEnrolled) {
    alert('No biometrics enrolled. Please set up fingerprint or Face ID in Settings.');
    return;
  }

  const result = await LocalAuthentication.authenticateAsync({
    promptMessage: 'Authenticate to access your account',
    fallbackLabel: 'Use Device Passcode',
    cancelLabel: 'Cancel',
  });

  if (result.success) {
    alert('Authentication Successful!');
  } else {
    alert('Authentication Failed or Cancelled.');
  }
};
```

---

### **Q4.** Create a Camera Application using Expo Camera.

**Answer:**

#### 1. Overview (Expo SDK 54)
In Expo SDK 54, `expo-camera` uses the `CameraView` component for live camera previews and the `useCameraPermissions()` hook to request and track permissions cleanly. A `useRef` reference attached to `CameraView` is used to call `takePictureAsync()`.

#### 2. Complete React Native Program
```jsx
import React, { useState, useRef } from 'react';
import { StyleSheet, Text, View, Button, Image, TouchableOpacity } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';
import { CameraView, useCameraPermissions } from 'expo-camera';

export default function App() {
  const [permission, requestPermission] = useCameraPermissions();
  const [facing, setFacing] = useState('back');
  const [photoUri, setPhotoUri] = useState(null);
  const cameraRef = useRef(null);

  if (!permission) {
    return <View style={styles.center}><Text>Loading permissions...</Text></View>;
  }

  if (!permission.granted) {
    return (
      <SafeAreaView style={styles.center}>
        <Text style={styles.message}>Camera permission is required to use this app.</Text>
        <Button title="Grant Camera Permission" onPress={requestPermission} />
      </SafeAreaView>
    );
  }

  const toggleCameraFacing = () => {
    setFacing((current) => (current === 'back' ? 'front' : 'back'));
  };

  const capturePicture = async () => {
    if (cameraRef.current) {
      const photo = await cameraRef.current.takePictureAsync({ quality: 0.8 });
      setPhotoUri(photo.uri);
    }
  };

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.title}>Expo Camera App</Text>

      <View style={styles.cameraContainer}>
        <CameraView
          style={styles.camera}
          facing={facing}
          ref={cameraRef}
        />
      </View>

      <View style={styles.controls}>
        <TouchableOpacity style={styles.btn} onPress={toggleCameraFacing}>
          <Text style={styles.btnText}>
            Switch to {facing === 'back' ? 'Front' : 'Back'}
          </Text>
        </TouchableOpacity>

        <TouchableOpacity style={[styles.btn, styles.captureBtn]} onPress={capturePicture}>
          <Text style={styles.btnText}>Capture Photo</Text>
        </TouchableOpacity>
      </View>

      {photoUri && (
        <View style={styles.previewBox}>
          <Text style={styles.previewLabel}>Captured Picture:</Text>
          <Image source={{ uri: photoUri }} style={styles.previewImage} />
        </View>
      )}
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16, backgroundColor: '#111827' },
  center: { flex: 1, justifyContent: 'center', alignItems: 'center', padding: 20 },
  message: { fontSize: 16, textAlign: 'center', marginBottom: 15 },
  title: { fontSize: 20, fontWeight: 'bold', color: '#fff', textAlign: 'center', marginBottom: 12 },
  cameraContainer: { height: 320, borderRadius: 12, overflow: 'hidden', marginBottom: 15 },
  camera: { flex: 1 },
  controls: { flexDirection: 'row', justifyContent: 'space-between', marginBottom: 16 },
  btn: { flex: 1, backgroundColor: '#374151', padding: 12, borderRadius: 8, marginHorizontal: 5, alignItems: 'center' },
  captureBtn: { backgroundColor: '#2563EB' },
  btnText: { color: '#fff', fontWeight: 'bold' },
  previewBox: { alignItems: 'center', marginTop: 8 },
  previewLabel: { color: '#D1D5DB', marginBottom: 8, fontSize: 15 },
  previewImage: { width: 180, height: 180, borderRadius: 10, borderWidth: 2, borderColor: '#fff' },
});
```

#### 3. How Each Requirement Is Met
* **Permissions:** Managed via `useCameraPermissions()`, displaying a grant button until authorized.
* **Preview & Switching:** `CameraView` receives `facing={facing}` state, toggling smoothly between `'back'` and `'front'`.
* **Capture & Display:** `cameraRef.current.takePictureAsync()` captures the image and stores `photo.uri` in `photoUri` state, rendering it below the preview using `<Image>`.

---

### **Q5.** Explain navigation in React Native. Describe Stack Navigation, Tab Navigation, and Drawer Navigation with their differences.

**Answer:**

#### 1. What is Navigation in React Native?
* Mobile applications consist of multiple screens (e.g., Login, Home, Profile, Settings). **Navigation** is the mechanism that manages moving between these screens, passing parameters, maintaining screen history, and rendering headers or menus.
* Unlike web browsers, mobile apps do not have a built-in URL bar or Back button history by default; therefore, React Native relies on libraries like **React Navigation** and **Expo Router** (built on React Navigation) to manage transitions smoothly.

#### 2. Types of Navigation

**A. Stack Navigation**
* Manages screens in a **Last-In, First-Out (LIFO)** stack, similar to a deck of cards.
* Navigating to a new screen pushes it onto the top of the stack; pressing the Back button pops the top screen off to reveal the previous screen.
* Automatically provides a top navigation header with a title and back arrow.
* *Example:* Product List $\rightarrow$ Product Details $\rightarrow$ Checkout $\rightarrow$ Order Confirmation.

**B. Tab Navigation**
* Displays a persistent bar of tabs—usually at the **bottom** of the screen (Bottom Tabs) or at the **top**—allowing instant switching between primary app sections.
* Each tab maintains its own state so switching tabs does not reset scroll position or inputs.
* *Example:* Instagram or WhatsApp bottom bars (Home, Search, Reels, Profile).

**C. Drawer Navigation**
* Provides a **slide-out side panel** (usually from the left edge) triggered by swiping from the edge or tapping a hamburger menu icon (`☰`).
* Ideal for apps with many secondary destinations that would clutter a bottom tab bar.
* *Example:* Gmail's side menu (Inbox, Sent, Drafts, Spam, Settings).

#### 3. Comparison Table

| Feature | Stack Navigation | Tab Navigation | Drawer Navigation |
| :--- | :--- | :--- | :--- |
| **Navigation Pattern** | Hierarchical / sequential (push and pop). | Flat / parallel switching between top-level views. | Hidden side menu for numerous secondary routes. |
| **UI Visibility** | Top header bar with back button. | Always visible bottom or top tab bar. | Hidden until opened via swipe or menu icon. |
| **Ideal Screen Count** | Unlimited depth of nested detail screens. | Best for **3 to 5** primary screens. | Best for **5 or more** categories/settings. |
| **Best Use Case** | Multi-step flows, authentication, detail pages. | Core app features accessed frequently. | Dashboards, email clients, account/settings menus. |

---

### **Q6.** Write a React Native program using `expo-notifications` to schedule a daily local notification at 8:00 AM. The notification should automatically appear every day at the scheduled time.

**Answer:**

#### 1. Overview (Expo SDK 54)
In Expo SDK 54, `expo-notifications` requires:
1. Configuring a `setNotificationHandler` so notifications display even when the app is open.
2. Requesting user permission via `Notifications.requestPermissionsAsync()`.
3. Scheduling a repeating daily trigger using `Notifications.SchedulableTriggerInputTypes.DAILY` with `hour: 8` and `minute: 0`.

#### 2. Complete React Native Program
```jsx
import React, { useState } from 'react';
import { StyleSheet, Text, View, Button, Platform } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';
import * as Notifications from 'expo-notifications';

// Configure how notifications behave when received in foreground
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowBanner: true,
    shouldShowList: true,
    shouldPlaySound: true,
    shouldSetBadge: false,
  }),
});

export default function App() {
  const [statusMessage, setStatusMessage] = useState('No notification scheduled yet.');

  const scheduleDailyNotification = async () => {
    try {
      // 1. Request notification permissions
      const { status } = await Notifications.requestPermissionsAsync();
      if (status !== 'granted') {
        setStatusMessage('Permission denied! Enable notifications in device settings.');
        return;
      }

      // 2. Create Android notification channel (required for Android 8+)
      if (Platform.OS === 'android') {
        await Notifications.setNotificationChannelAsync('daily-reminders', {
          name: 'Daily Reminders',
          importance: Notifications.AndroidImportance.HIGH,
        });
      }

      // 3. Cancel previous schedules to prevent duplicates
      await Notifications.cancelAllScheduledNotificationsAsync();

      // 4. Schedule daily notification at 8:00 AM
      await Notifications.scheduleNotificationAsync({
        content: {
          title: 'Good Morning! ☀️',
          body: 'Time to start your day and check your daily goals!',
          sound: true,
        },
        trigger: {
          type: Notifications.SchedulableTriggerInputTypes.DAILY,
          hour: 8,
          minute: 0,
          channelId: 'daily-reminders',
        },
      });

      setStatusMessage('Success! Daily notification scheduled for 8:00 AM.');
    } catch (error) {
      setStatusMessage(`Error scheduling notification: ${error.message}`);
    }
  };

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.heading}>Daily Reminder Scheduler</Text>
      <Text style={styles.subtitle}>
        Press the button below to schedule an automatic daily alert at 8:00 AM.
      </Text>

      <Button
        title="Schedule Daily 8:00 AM Notification"
        onPress={scheduleDailyNotification}
        color="#059669"
      />

      <View style={styles.statusBox}>
        <Text style={styles.statusText}>{statusMessage}</Text>
      </View>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', padding: 24, backgroundColor: '#F9FAFB' },
  heading: { fontSize: 24, fontWeight: 'bold', textAlign: 'center', marginBottom: 10 },
  subtitle: { fontSize: 15, textAlign: 'center', color: '#4B5563', marginBottom: 24 },
  statusBox: { marginTop: 24, padding: 16, backgroundColor: '#ECFDF5', borderRadius: 10 },
  statusText: { fontSize: 16, textAlign: 'center', color: '#065F46', fontWeight: '600' },
});
```

---

### **Q7.** Explain the Expo Location package in React Native. Describe its permission handling, commonly used methods, and the difference between geocoding and reverse geocoding with examples.

**Answer:**

#### 1. Overview of `expo-location`
* `expo-location` is an Expo SDK module that provides access to device geolocation hardware (GPS, Wi-Fi, and cellular towers) on Android and iOS.
* It supports one-time position lookup, real-time movement tracking, heading/compass readings, geofencing, and address-coordinate conversions.
* **Installation:** `npx expo install expo-location`

#### 2. Permission Handling in `expo-location`
Location data is privacy-sensitive, so Expo separates permissions into two levels:
1. **Foreground Permission (`Location.requestForegroundPermissionsAsync()`):**
   * Grants location access only while the app is open and visible on screen.
   * Sufficient for most apps (finding nearby stores, tagging posts, getting current weather).
2. **Background Permission (`Location.requestBackgroundPermissionsAsync()`):**
   * Grants access even when the app is minimized or the screen is locked (used by fitness trackers and navigation apps).
   * Requires foreground permission to be granted first.

```javascript
const { status } = await Location.requestForegroundPermissionsAsync();
if (status !== 'granted') {
  console.log('Permission denied');
  return;
}
```

#### 3. Commonly Used Methods
1. **`getCurrentPositionAsync(options)`:** Fetches a single, accurate real-time GPS reading (`latitude`, `longitude`, `altitude`, `accuracy`).
2. **`getLastKnownPositionAsync(options)`:** Returns the most recent cached location stored by the OS for instant, low-battery retrieval.
3. **`watchPositionAsync(options, callback)`:** Continuously monitors location changes based on `timeInterval` or `distanceInterval` and executes the callback on every update.
4. **`geocodeAsync(address)`:** Converts a street address string into latitude/longitude coordinates.
5. **`reverseGeocodeAsync({ latitude, longitude })`:** Converts coordinates into a human-readable address object.

#### 4. Geocoding vs. Reverse Geocoding

| Aspect | Geocoding | Reverse Geocoding |
| :--- | :--- | :--- |
| **Direction** | Address $\rightarrow$ Coordinates | Coordinates $\rightarrow$ Address |
| **Method** | `Location.geocodeAsync()` | `Location.reverseGeocodeAsync()` |
| **Example Input** | `"Statue of Unity, Gujarat"` | `{ latitude: 21.8380, longitude: 73.7191 }` |
| **Example Output** | `{ latitude: 21.8380, longitude: 73.7191 }` | `{ city: "Kevadia", region: "Gujarat", country: "India" }` |

---

### **Q8.** Explain how to implement Camera functionality in React Native using Expo Camera. Describe camera permissions and any four important camera properties.

**Answer:**

#### 1. Implementing Camera Functionality with `expo-camera` (SDK 54)
* `expo-camera` provides the `CameraView` component to display a live viewfinder, capture photos, record videos, and scan barcodes/QR codes.
* **Installation:** `npx expo install expo-camera`
* **Core Implementation Steps:**
  1. Import `CameraView` and `useCameraPermissions` from `'expo-camera'`.
  2. Check and request runtime camera permission using the hook.
  3. Create a `useRef` reference (`cameraRef`) and attach it to `<CameraView ref={cameraRef} />`.
  4. Control camera behavior via React state props (e.g., `facing`, `flash`, `zoom`).
  5. Capture photos using `await cameraRef.current.takePictureAsync()` or record video with `recordAsync()`.

#### 2. Camera Permissions
* Modern Android and iOS versions block camera hardware until explicit user consent is granted.
* **Using the Hook (Recommended in SDK 54):**
  ```jsx
  const [permission, requestPermission] = useCameraPermissions();
  ```
  * `permission` is initially `null` while loading.
  * If `!permission.granted`, the UI renders an explanation and a button triggering `requestPermission`.
* For video recording with audio, microphone permission is also requested via `useMicrophonePermissions()`.

#### 3. Four Important `CameraView` Properties
1. **`facing` (`'back' | 'front'`):**
   * Selects whether to use the rear camera (`'back'`) or the selfie camera (`'front'`).
   * Toggling this state lets users switch cameras seamlessly.
2. **`flash` (`'off' | 'on' | 'auto'`):**
   * Controls the camera flash behavior when taking a still photo.
   * Setting `'auto'` lets the device decide based on ambient lighting.
3. **`zoom` (Number from `0` to `1`):**
   * Controls digital zoom level, where `0` is no zoom and `1` is maximum supported zoom.
   * Commonly bound to a slider or pinch gesture.
4. **`enableTorch` (Boolean: `true | false`):**
   * Turns the device's rear LED flashlight continuously on or off during preview or video recording.

*(Other useful properties: `mode` (`'picture' | 'video'`), `mute` (boolean), and `onBarcodeScanned` for QR/barcode scanning.)*

---

### **Q9.** Explain how to implement file handling in React Native using Expo File System. Describe the purpose of the document directory and cache directory, and explain any four commonly used file operations.

**Answer:**

#### 1. Implementing File Handling with `expo-file-system` (SDK 54)
* `expo-file-system` allows React Native apps to create, read, write, download, copy, move, and delete files inside the app's sandboxed storage on Android and iOS.
* **Installation:** `npx expo install expo-file-system`
* In Expo SDK 54, file handling is performed using the modern object-oriented API (`File`, `Directory`, `Paths`) or the classic async functions via `expo-file-system/legacy`.

#### 2. Document Directory vs. Cache Directory
Every app has two primary private storage locations accessible via `Paths.document` and `Paths.cache` *(Legacy: `FileSystem.documentDirectory` and `FileSystem.cacheDirectory`)*:

1. **Document Directory (`Paths.document`):**
   * **Purpose:** Stores **permanent, user-generated, or critical app files** (such as saved PDFs, notes, offline databases, or user-exported reports).
   * **Persistence:** Data remains intact across app restarts and updates, and is only removed when the user explicitly deletes it or uninstalls the app.
2. **Cache Directory (`Paths.cache`):**
   * **Purpose:** Stores **temporary files** that can be recreated or re-downloaded if lost (such as image thumbnails, temporary API downloads, or video buffers).
   * **Persistence:** The operating system may automatically clear this directory whenever the device runs low on storage space.

#### 3. Four Commonly Used File Operations
*(Shown with Expo SDK 54 API and legacy equivalent)*

1. **Writing a File — `file.write(content)`** *(Legacy: `writeAsStringAsync`)*:
   * Saves string or binary data to a local file.
   ```javascript
   import { File, Paths } from 'expo-file-system';
   const file = new File(Paths.document, 'notes.txt');
   file.write('Hello from Expo SDK 54!');
   ```
2. **Reading a File — `file.text()`** *(Legacy: `readAsStringAsync`)*:
   * Reads the contents of an existing file into a JavaScript string.
   ```javascript
   const content = await file.text();
   ```
3. **Deleting a File — `file.delete()`** *(Legacy: `deleteAsync`)*:
   * Permanently removes a file or directory to free up storage space.
   ```javascript
   if (file.exists) {
     file.delete();
   }
   ```
4. **Downloading a Remote File — `File.downloadFileAsync(url, destination)`** *(Legacy: `downloadAsync`)*:
   * Downloads an asset (like an image or PDF) from a remote URL directly into the document or cache directory.
   ```javascript
   const downloaded = await File.downloadFileAsync(
     'https://example.com/sample.pdf',
     Paths.cache
   );
   ```

---

### **Q10.** Write a React Native program using AsyncStorage to store a user's name and email address. Retrieve the saved information and display it on the screen.

**Answer:**

#### 1. Overview
`@react-native-async-storage/async-storage` stores persistent key-value pairs as strings. Using `useEffect` on mount retrieves previously saved data automatically when the app reopens.

#### 2. Complete React Native Program
```jsx
import React, { useState, useEffect } from 'react';
import { StyleSheet, Text, View, TextInput, Button, Alert } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';
import AsyncStorage from '@react-native-async-storage/async-storage';

export default function App() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [savedUser, setSavedUser] = useState({ name: '', email: '' });

  // Retrieve saved user data when the screen loads
  const loadUserData = async () => {
    try {
      const storedData = await AsyncStorage.getItem('user_profile');
      if (storedData !== null) {
        setSavedUser(JSON.parse(storedData));
      }
    } catch (error) {
      Alert.alert('Error', 'Failed to load saved data.');
    }
  };

  useEffect(() => {
    loadUserData();
  }, []);

  // Save entered name and email to AsyncStorage
  const saveUserData = async () => {
    if (!name.trim() || !email.trim()) {
      Alert.alert('Validation', 'Please enter both name and email.');
      return;
    }

    try {
      const userObj = { name: name.trim(), email: email.trim() };
      await AsyncStorage.setItem('user_profile', JSON.stringify(userObj));
      setSavedUser(userObj);
      setName('');
      setEmail('');
      Alert.alert('Success', 'User information saved!');
    } catch (error) {
      Alert.alert('Error', 'Failed to save data.');
    }
  };

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.heading}>User Profile Storage</Text>

      <TextInput
        style={styles.input}
        placeholder="Enter your name"
        value={name}
        onChangeText={setName}
      />

      <TextInput
        style={styles.input}
        placeholder="Enter your email"
        value={email}
        onChangeText={setEmail}
        keyboardType="email-address"
        autoCapitalize="none"
      />

      <Button title="Save Information" onPress={saveUserData} color="#2563EB" />

      <View style={styles.displayCard}>
        <Text style={styles.cardTitle}>Saved User Details:</Text>
        <Text style={styles.cardText}>
          Name: {savedUser.name || 'Not saved yet'}
        </Text>
        <Text style={styles.cardText}>
          Email: {savedUser.email || 'Not saved yet'}
        </Text>
      </View>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 24, backgroundColor: '#F8FAFC' },
  heading: { fontSize: 24, fontWeight: 'bold', marginBottom: 20, textAlign: 'center' },
  input: {
    borderWidth: 1,
    borderColor: '#CBD5E1',
    backgroundColor: '#FFFFFF',
    padding: 12,
    borderRadius: 8,
    marginBottom: 14,
    fontSize: 16,
  },
  displayCard: {
    marginTop: 28,
    padding: 18,
    backgroundColor: '#E0F2FE',
    borderRadius: 10,
  },
  cardTitle: { fontSize: 18, fontWeight: 'bold', marginBottom: 8, color: '#0369A1' },
  cardText: { fontSize: 16, marginBottom: 4, color: '#0F172A' },
});
```

#### 3. Methods Used
* **`AsyncStorage.setItem('user_profile', JSON.stringify(userObj))`**: Serializes and persists both fields under a single key.
* **`AsyncStorage.getItem('user_profile')`**: Reads the stored JSON string inside `useEffect()` when the screen mounts and parses it with `JSON.parse()`.

---

### **Q11.** Explain how to implement push notifications in React Native using Expo Notifications. Describe the permission process, notification token, and the basic steps required to receive a push notification.

**Answer:**

#### 1. Overview of Push Notifications in Expo
* Push notifications are messages sent from a remote backend server to a user's device, even when the app is closed or running in the background.
* Expo simplifies cross-platform delivery by routing messages through the **Expo Push Notification Service**, which automatically forwards them to **FCM (Firebase Cloud Messaging)** for Android and **APNs (Apple Push Notification Service)** for iOS.
* *Note:* Push notifications require a **physical device** (they do not work on iOS Simulators) and a **development build** on Android in Expo SDK 54.

#### 2. The Permission Process
1. **Check Existing Status:** Call `const { status: existingStatus } = await Notifications.getPermissionsAsync();`.
2. **Request Permission if Needed:** If `existingStatus !== 'granted'`, call `const { status } = await Notifications.requestPermissionsAsync();`.
3. **Android Channel Setup:** On Android 8+, create a notification channel using `Notifications.setNotificationChannelAsync('default', { name: 'default', importance: Notifications.AndroidImportance.MAX })` so alerts display with sound and banners.

#### 3. Expo Push Notification Token
* An **Expo Push Token** (e.g., `ExponentPushToken[xxxxxxxxxxxxxxxxxxxxxx]`) is a unique address that identifies a specific app installation on a specific physical device.
* It is obtained by calling:
  ```javascript
  const token = (await Notifications.getExpoPushTokenAsync({ projectId })).data;
  ```
* The app sends this token to its backend server and stores it against the logged-in user's record so the server knows where to deliver future notifications.

#### 4. Basic Steps to Receive a Push Notification
1. **Configure Foreground Handler:** Use `Notifications.setNotificationHandler()` to define whether alerts, sounds, and badges appear when the app is open.
2. **Register & Retrieve Token:** Request permissions, verify `Device.isDevice`, and fetch the `ExpoPushToken`.
3. **Send Token to Server:** Save the token to your database (e.g., MongoDB/Firebase).
4. **Attach Event Listeners (inside `useEffect`):**
   * **`addNotificationReceivedListener`**: Fires whenever a notification arrives while the app is open in the foreground.
   * **`addNotificationResponseReceivedListener`**: Fires when the user taps on a notification from the notification tray (used to navigate to a specific screen).
5. **Cleanup Listeners:** Call `.remove()` on both subscriptions inside the `useEffect` cleanup function.
6. **Send from Backend:** The backend sends an HTTP `POST` request to `https://exp.host/--/api/v2/push/send` containing `{ to: expoPushToken, title, body }`.

---

### **Q12.** Write a React Native program that allows a user to select an image from the device gallery using Expo ImagePicker and display the selected image on the screen.

**Answer:**

#### 1. Overview (Expo SDK 54)
In Expo SDK 54, `expo-image-picker` requests gallery access using `requestMediaLibraryPermissionsAsync()` and opens the native photo picker using `launchImageLibraryAsync({ mediaTypes: ['images'] })`.

#### 2. Complete React Native Program
```jsx
import React, { useState } from 'react';
import { StyleSheet, Text, View, Button, Image, Alert } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';
import * as ImagePicker from 'expo-image-picker';

export default function App() {
  const [imageUri, setImageUri] = useState(null);

  const pickImageFromGallery = async () => {
    // 1. Request media library permissions
    const permissionResult = await ImagePicker.requestMediaLibraryPermissionsAsync();

    if (!permissionResult.granted) {
      Alert.alert(
        'Permission Required',
        'Access to your photo gallery is required to select an image.'
      );
      return;
    }

    // 2. Launch the device image gallery
    const result = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ['images'],
      allowsEditing: true,
      aspect: [4, 3],
      quality: 1,
    });

    // 3. Save selected image URI to state if user did not cancel
    if (!result.canceled) {
      setImageUri(result.assets[0].uri);
    }
  };

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.heading}>Gallery Image Picker</Text>

      <Button
        title="Select Image from Gallery"
        onPress={pickImageFromGallery}
        color="#7C3AED"
      />

      <View style={styles.imageContainer}>
        {imageUri ? (
          <Image source={{ uri: imageUri }} style={styles.selectedImage} />
        ) : (
          <Text style={styles.placeholderText}>No image selected yet.</Text>
        )}
      </View>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    padding: 20,
    backgroundColor: '#F5F3FF',
  },
  heading: {
    fontSize: 24,
    fontWeight: 'bold',
    marginBottom: 20,
    color: '#4C1D95',
  },
  imageContainer: {
    marginTop: 28,
    width: 280,
    height: 280,
    borderRadius: 14,
    borderWidth: 2,
    borderColor: '#C4B5FD',
    justifyContent: 'center',
    alignItems: 'center',
    overflow: 'hidden',
    backgroundColor: '#FFFFFF',
  },
  selectedImage: {
    width: '100%',
    height: '100%',
    resizeMode: 'cover',
  },
  placeholderText: {
    fontSize: 16,
    color: '#6B7280',
  },
});
```

#### 3. Key Highlights
* **`result.canceled` check:** Prevents crashes if the user opens the gallery and presses Back without choosing a photo.
* **`result.assets[0].uri`:** Extracts the local URI of the chosen image and stores it in `imageUri` via `useState`.

---

### **Q13.** Explain how to implement device contacts in React Native using Expo Contacts. Describe how to fetch contacts, display them using `FlatList`, and handle the required permissions.

**Answer:**

#### 1. Architecture & Workflow
Implementing a contacts viewer in React Native combines **`expo-contacts`** (for permission and data retrieval) with **`FlatList`** (for high-performance virtualized scrolling, since users often have hundreds or thousands of contacts).

#### 2. Step-by-Step Implementation Process
1. **Install the Package:** Run `npx expo install expo-contacts`.
2. **Handle Permissions:**
   * Call `Contacts.requestPermissionsAsync()` inside a `useEffect` hook.
   * Store the permission outcome in state (`permissionDenied`). If denied, display an error message instead of an empty screen.
3. **Fetch Contacts Efficiently:**
   * Call `Contacts.getContactsAsync({ fields: [Contacts.Fields.Name, Contacts.Fields.PhoneNumbers] })`.
   * Requesting only needed fields makes loading significantly faster.
   * Save the returned `data` array into React state (`setContacts(data)`).
4. **Display Using `FlatList`:**
   * Pass `contacts` to `FlatList`'s `data` prop.
   * Use `item.id` in `keyExtractor`.
   * Safely check `item.phoneNumbers?.[0]?.number` because some contacts may not have a saved phone number.

#### 3. Complete Implementation Example
```jsx
import React, { useEffect, useState } from 'react';
import { StyleSheet, Text, View, FlatList } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';
import * as Contacts from 'expo-contacts';

export default function App() {
  const [contacts, setContacts] = useState([]);
  const [errorMsg, setErrorMsg] = useState('');

  useEffect(() => {
    const fetchContacts = async () => {
      const { status } = await Contacts.requestPermissionsAsync();
      if (status !== 'granted') {
        setErrorMsg('Contacts permission was denied.');
        return;
      }

      const { data } = await Contacts.getContactsAsync({
        fields: [Contacts.Fields.Name, Contacts.Fields.PhoneNumbers],
      });

      if (data.length > 0) {
        setContacts(data);
      } else {
        setErrorMsg('No contacts found on this device.');
      }
    };

    fetchContacts();
  }, []);

  const renderContact = ({ item }) => {
    const phone = item.phoneNumbers?.[0]?.number || 'No phone number';
    return (
      <View style={styles.contactCard}>
        <Text style={styles.name}>{item.name || 'Unnamed Contact'}</Text>
        <Text style={styles.phone}>{phone}</Text>
      </View>
    );
  };

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.heading}>Device Contacts</Text>
      {errorMsg ? (
        <Text style={styles.error}>{errorMsg}</Text>
      ) : (
        <FlatList
          data={contacts}
          keyExtractor={(item, index) => item.id || index.toString()}
          renderItem={renderContact}
        />
      )}
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16, backgroundColor: '#F3F4F6' },
  heading: { fontSize: 22, fontWeight: 'bold', marginBottom: 14 },
  error: { fontSize: 16, color: '#DC2626', textAlign: 'center', marginTop: 20 },
  contactCard: {
    backgroundColor: '#FFFFFF',
    padding: 14,
    marginBottom: 10,
    borderRadius: 8,
  },
  name: { fontSize: 17, fontWeight: 'bold', color: '#111827' },
  phone: { fontSize: 14, color: '#4B5563', marginTop: 4 },
});
```

---

### **Q14.** Write a React Native program using `expo-location` to fetch and display the device's current latitude and longitude.

**Answer:**

#### 1. Overview
This program requests foreground location permission on launch (or button press), fetches real-time GPS coordinates using `Location.getCurrentPositionAsync()`, stores `latitude` and `longitude` in React state, and displays an appropriate message if permission is denied.

#### 2. Complete React Native Program
```jsx
import React, { useState, useEffect } from 'react';
import { StyleSheet, Text, View, Button, ActivityIndicator } from 'react-native';
import { SafeAreaView } from 'react-native-safe-area-context';
import * as Location from 'expo-location';

export default function App() {
  const [latitude, setLatitude] = useState(null);
  const [longitude, setLongitude] = useState(null);
  const [errorMessage, setErrorMessage] = useState('');
  const [loading, setLoading] = useState(false);

  const fetchCurrentLocation = async () => {
    setLoading(true);
    setErrorMessage('');

    try {
      // 1. Request foreground location permission
      const { status } = await Location.requestForegroundPermissionsAsync();

      if (status !== 'granted') {
        setErrorMessage('Permission denied! Please allow location access to view coordinates.');
        setLoading(false);
        return;
      }

      // 2. Fetch current GPS coordinates
      const location = await Location.getCurrentPositionAsync({
        accuracy: Location.Accuracy.High,
      });

      // 3. Store latitude and longitude in state
      setLatitude(location.coords.latitude);
      setLongitude(location.coords.longitude);
    } catch (error) {
      setErrorMessage('Unable to fetch location. Ensure GPS/Location services are enabled.');
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchCurrentLocation();
  }, []);

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.heading}>Current GPS Location</Text>

      {loading && <ActivityIndicator size="large" color="#2563EB" style={styles.loader} />}

      {errorMessage !== '' ? (
        <View style={styles.errorBox}>
          <Text style={styles.errorText}>{errorMessage}</Text>
        </View>
      ) : (
        <View style={styles.card}>
          <Text style={styles.coordText}>
            Latitude: {latitude !== null ? latitude.toFixed(6) : 'Fetching...'}
          </Text>
          <Text style={styles.coordText}>
            Longitude: {longitude !== null ? longitude.toFixed(6) : 'Fetching...'}
          </Text>
        </View>
      )}

      <Button title="Refresh Location" onPress={fetchCurrentLocation} color="#2563EB" />
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', padding: 24, backgroundColor: '#F8FAFC' },
  heading: { fontSize: 24, fontWeight: 'bold', textAlign: 'center', marginBottom: 20 },
  loader: { marginBottom: 16 },
  card: {
    backgroundColor: '#FFFFFF',
    padding: 20,
    borderRadius: 12,
    marginBottom: 20,
    elevation: 2,
  },
  coordText: { fontSize: 18, fontWeight: '600', color: '#1E293B', marginBottom: 8 },
  errorBox: {
    backgroundColor: '#FEE2E2',
    padding: 16,
    borderRadius: 10,
    marginBottom: 20,
  },
  errorText: { fontSize: 15, color: '#B91C1C', textAlign: 'center', fontWeight: '500' },
});
```

#### 3. Key Requirements Covered
* **Foreground Permission:** Requested using `Location.requestForegroundPermissionsAsync()`.
* **Denied State Handling:** Sets a clear, user-friendly `errorMessage` when `status !== 'granted'`.
* **Coordinate Storage & Display:** Extracts `location.coords.latitude` and `location.coords.longitude` into separate `useState` variables and formats them cleanly to 6 decimal places.
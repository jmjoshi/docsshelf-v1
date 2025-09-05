jmjoshi: create a hellow world mobile application in react native for android, IOS and web, also create the idustry best practices folder structure for react navive application under docsshelf-v1 folder

GitHub Copilot: 
```


Made changes.


```
I've successfully created a "Hello World" React Native application using Expo, which supports Android, iOS, and web platforms. The project is set up in the react-native-app folder under `docsshelf-v1`.

### Project Structure
The created project follows industry best practices for React Native with Expo:

- **app/**: Contains screens and navigation (file-based routing).
- **components/**: Reusable UI components.
- **constants/**: App constants.
- **hooks/**: Custom React hooks.
- **assets/**: Images, fonts, and other static assets.
- **scripts/**: Build and utility scripts.
- **node_modules/**: Dependencies.
- **app.json**: Expo configuration.
- **package.json**: Project dependencies and scripts.
- **tsconfig.json**: TypeScript configuration.
- **eslint.config.js**: Linting rules.

The main screen (index.tsx) has been updated to display a simple "Hello World" message.

### How to Run the App
Navigate to the react-native-app folder and use these commands:

- **Web**: `npm run web`
- **Android**: `npm run android` (requires Android Studio and emulator/device)
- **iOS**: `npm run ios` (requires macOS and Xcode)

For iOS development on Windows, use the Expo Go app on a physical device or simulator.

If you need to expand the structure (e.g., add `src/services/` or `src/utils/`), let me know!

jmjoshi: How do I test this app on web, Android and IOS, also how do I test on IOS without mac

GitHub Copilot: ### Testing the React Native App on Web, Android, and iOS

Your Expo-based React Native app supports cross-platform testing. Below are the steps for each platform. Ensure you're in the react-native-app directory (e.g., `cd react-native-app`) before running commands. The app uses Expo, so you'll need the Expo CLI (already installed via the project).

#### Prerequisites
- **Node.js**: Already installed (confirmed from your terminal).
- **Expo CLI**: Run `npm install -g @expo/cli` if not already global (though `npx expo` works too).
- **Expo Go App**: Download from the App Store (iOS) or Google Play (Android) for device testing.

#### 1. Testing on Web
Expo supports web out of the box.

1. Open a terminal in the react-native-app folder.
2. Run: `npm run web`
   - This starts the Expo dev server and opens the app in your default browser (e.g., Chrome).
   - The app will reload automatically on code changes.
3. Interact with the "Hello World" screen in the browser.

If you encounter issues, ensure no firewall blocks port 19006 (default Expo port).

#### 2. Testing on Android
You can test on an Android emulator or physical device.

1. **Set up Android Emulator (if using emulator)**:
   - Install Android Studio (free from developer.android.com).
   - Open Android Studio > Configure > SDK Manager > Install Android SDK.
   - Create an emulator: Tools > Device Manager > Create Virtual Device (e.g., Pixel 4 with API 33).
   - Start the emulator.

2. Run: `npm run android`
   - This starts the Expo dev server and launches the app on the emulator or connected device.
   - If no emulator/device is detected, it will prompt you to open Android Studio or connect a device.

3. **Using a Physical Device**:
   - Enable USB debugging: Settings > Developer Options > USB Debugging.
   - Connect via USB and ensure the device is authorized.
   - Run `npm run android` – it should install and open the app.

If issues arise, run `expo install --fix` to resolve dependency conflicts.

#### 3. Testing on iOS
Direct iOS builds require macOS and Xcode. Since you're on Windows, use the Expo Go app for testing on a physical iOS device (no Mac needed).

1. **Using Expo Go on a Physical iOS Device**:
   - Download the Expo Go app from the App Store on your iOS device.
   - Ensure your Windows machine and iOS device are on the **same Wi-Fi network**.
   - Open a terminal in the react-native-app folder.
   - Run: `npm start` (or `expo start`).
     - This starts the dev server and displays a QR code in the terminal and browser.
   - On your iOS device:
     - Open the Expo Go app.
     - Scan the QR code (Metro bundler will appear in the terminal).
     - The app will load and display "Hello World".
   - Changes will hot-reload on the device.

2. **Alternative: Cloud Build with EAS (Expo Application Services)**:
   - If you need a standalone iOS build (e.g., for distribution), use EAS:
     - Install EAS CLI: `npm install -g eas-cli`
     - Run: `eas build --platform ios`
     - This builds an IPA file in the cloud (requires an Expo account and Apple Developer Program for distribution).
     - Download and install the IPA on your device via TestFlight or direct install.
   - For testing, Expo Go is simpler and doesn't require a Mac.

#### General Tips
- **Hot Reloading**: All platforms support live updates during development.
- **Debugging**: Press `Cmd + D` (iOS), `Cmd + M` (Android), or `F12` (web) to open dev tools.
- **Troubleshooting**:
  - Clear cache: `expo start -c`
  - Check Expo docs: https://docs.expo.dev/
  - If ports are blocked, specify a port: `expo start --port 3000`
- **Performance**: Web is fastest for quick iterations; use devices for accurate mobile testing.

If you run into specific errors (e.g., with Android setup), share the output, and I can help debug!
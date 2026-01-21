
---

# React Native Lottie Project

A sleek mobile application demonstrating the integration and implementation of high-quality **Lottie animations** within a React Native environment. This project focuses on creating fluid UI transitions and engaging user experiences using vector-based animations.

## 🚀 Features

* **Vector Graphics:** Smooth, scalable animations that don't lose quality.
* **Interactive UI:** Animations triggered by user actions (taps, scrolls, or state changes).
* **Performance Optimized:** Low memory footprint compared to traditional GIFs or videos.
* **Cross-Platform:** Consistent behavior across both iOS and Android.

---

## 🛠️ Tech Stack

* **Framework:** React Native
* **Animation Library:** [lottie-react-native](https://github.com/lottie-react-native/lottie-react-native)
* **Source:** LottieFiles (JSON / DotLottie)

---

## 📦 Installation

Follow these steps to get the project running locally:

1. **Clone the repository**
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name

```


2. **Install dependencies**
```bash
npm install
# or
yarn install

```


3. **Install iOS Pods (macOS only)**
```bash
cd ios && pod install && cd ..

```


4. **Run the application**
```bash
npx react-native run-android
# or
npx react-native run-ios

```



---

## 🖥️ Usage

To add a new animation, place your `.json` file in the `assets/animations` folder and use the following component structure:

```jsx
import LottieView from 'lottie-react-native';

const AnimationScreen = () => {
  return (
    <LottieView 
      source={require('./assets/animations/welcome.json')} 
      autoPlay 
      loop 
      style={{ width: 200, height: 200 }}
    />
  );
};

```

---

## 📁 Project Structure

```text
├── assets
│   └── animations   # Lottie JSON files
├── src
│   ├── components   # Reusable UI components
│   └── screens      # Main application screens
├── App.js           # Entry point
└── package.json     # Project dependencies

```

# 🖥️ Mac the tab

A premium, feature-rich macOS-style new tab Chrome Extension built with **React**, **Vite**, and **Framer Motion**. It transforms your blank browser tabs into a gorgeous, productive, and glassmorphic desktop interface.

---

## 📸 Previews

### 🖥️ Desktop Interface & Spotlight Search
![Mac the Tab Desktop](screenshots/desktop.png)

### 🎛️ Customize Draggable Widgets
![Mac the Tab Widgets](screenshots/widgets.png)

### 🎨 Pre-Installed & Custom Wallpapers
![Mac the Tab Appearance](screenshots/appearance.png)

### 🚀 Chrome App Launchpad
![Mac the Tab Launchpad](screenshots/launchpad.png)

---

## ✨ Features

- **🎨 Immersive macOS Aesthetics**: Elegant glassmorphic menus, micro-animations, and responsive layouts that match modern macOS desktop environments.
- **🚀 Draggable Grid-Snapping Widgets**:
  - **Clock & Date**
  - **Activity Monitor** (Live CPU/RAM mock-graphs)
  - **Calendar Event Logger & Month View**
  - **Pomodoro Timer** (with beautiful glass gauge progress)
  - **Music Player Widget**
  - **Battery Status Indicator**
  - **Sticky Notes**
- **🖼️ 120Hz GPU-Accelerated Wallpaper Engine**: Switch between 6 high-DPI default wallpapers with smooth React-controlled `<AnimatePresence>` cross-fades. Wallpapers are optimized (~200KB each) to eliminate screen flashes and rendering lag.
- **🔍 Spotlight Search**: Press `⌘/Ctrl + Space` or click the search icon to trigger a sleek, centered search bar with high-performance easing animations.
- **🎛️ Control Center & Custom Settings**: Instantly hide/show widgets, adjust parameters, customize wallpaper preferences, and save layout states automatically.
- **⛵ Dock & Launchpad**: A dynamic macOS-style dock for quick access to your most-visited websites and Chrome options.

---

## 🛠️ How to Install (Unpacked Extension)

Since this extension is open-source, you can run the optimized build directly in your browser:

1. **Download the Release**:
   - Download the latest compiled folder or zip from the **Releases** section of this repository.
   - Extract the `.zip` file if you downloaded the archive.
2. **Open Extensions Page**:
   - In Chrome/Edge/Brave, navigate to: `chrome://extensions/`.
3. **Enable Developer Mode**:
   - Toggle the **Developer mode** switch in the top-right corner.
4. **Load the Extension**:
   - Click the **Load unpacked** button in the top-left corner.
   - Select the extracted `mac-the-tab-release` folder.
5. **Open a New Tab** and enjoy!

---

## 💻 Local Development Setup

If you want to modify the code, build new widgets, or run the developer server locally:

### Prerequisites
- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- `npm` or `yarn`

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/2005amay/Mac-the-tab.git
   cd Mac-the-tab
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```
4. Build the extension for production:
   ```bash
   npm run build
   ```
   *The optimized assets will be compiled into the `dist/` directory.*

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE). Feel free to fork, modify, and build your own widgets!


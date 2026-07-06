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

## 🛠️ How to Install in Chrome Developer Mode

Since this extension is open-source, you can add it directly to Google Chrome (or any Chromium browser like Edge, Brave, or Opera) using Developer Mode. Follow these simple steps:

### 1. Download & Extract the Extension
* Click on the **Releases** section on the right side of this repository page.
* Download the `mac-the-tab-release.zip` file.
* Extract (unzip) the file somewhere on your computer (e.g., your Documents folder). You should see a folder named `mac-the-tab-release` containing `manifest.json`, `index.html`, `assets`, etc.

### 2. Open the Chrome Extensions Page
* Open Google Chrome.
* In the address bar, type `chrome://extensions/` and press **Enter**.
* Alternatively, click the puzzle piece icon (Extensions menu) in the top-right corner of Chrome and select **Manage Extensions**.

### 3. Enable Developer Mode
* Look at the top-right corner of the Extensions page.
* Toggle the switch next to **Developer mode** to the **ON** position. 
* *(Enabling this will reveal three new buttons: "Load unpacked", "Pack extension", and "Update" in the top-left).*

### 4. Load the Unpacked Extension
* Click the **Load unpacked** button in the top-left corner.
* Browse your computer, select the extracted **`mac-the-tab-release`** folder, and click **Select Folder** (or **Open**).

### 5. Verify & Set as New Tab
* The extension is now loaded! 
* Open a new browser tab. Chrome will ask you to confirm: click **Keep it** to set Mac the tab as your default new tab page.
* Enjoy your new macOS-style layout! 🖥️✨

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


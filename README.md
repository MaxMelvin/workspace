# ⚡ Kaushik's Workspace — ECE Productivity OS

A futuristic, high-performance personal engineering workspace dashboard designed specifically for Electronics and Communication Engineering (ECE) students. This application serves as a "mission control center" for managing tasks, tracking academic progress, analyzing workloads, and storing design sheets and documents.

It runs **100% offline** using local static files, localStorage, and IndexedDB database structures.

---

## 🚀 Key Features

*   **Operator Profile HUD**: Manage student details, hobbies, core competencies, and long-term vision. Includes a local, offline image uploader saving directly to your browser's persistent storage.
*   **Time-Aware Greeting System**: Displays dynamic, scenario-based welcome alerts (e.g., *Good Morning*, *Twilight Operations*, *Late Night Coding*), tailoring warning messages to your pending and overdue tasks.
*   **Signal Manager (Task Board)**: Track complex lab and system tasks with support for hierarchical subtasks, progress meters, and dynamic status telemetry.
*   **Signal Vault (Offline File Vault)**: A local browser file storage vault driven by **IndexedDB**. Upload files (schematics, PDFs, notes up to 50MB) with drag-and-drop, generate image thumbnails, and download or preview them directly.
*   **Telemetry Analytics Panel**: Radial donut charts and animated progress bars visualizing task breakdown, completion ratios, and individual task metrics in real-time.
*   **Active Notifications**: Persistent alert systems for overdue signals and upcoming deadlines with a badge system in the global navigation bar.

---

## 🛠️ Technology Stack

*   **Core**: Vanilla HTML5, CSS3, ES6 JavaScript
*   **Animations**: [Anime.js](https://animejs.com/) (Loaded locally from `node_modules`)
*   **Vector Icons**: [Font Awesome 6](https://fontawesome.com/) (Loaded locally from `node_modules`)
*   **Storage**: IndexedDB (Files & documents) & localStorage (App configurations & states)
*   **Fonts**: Local system fallbacks (Segoe UI, system-ui, Consolas) optimized for instantaneous offline rendering.

---

## 📦 Installation & Getting Started

Since the project operates entirely offline, you need to install the local node dependencies (Anime.js & Font Awesome) before running it.

### Prerequisites
Make sure you have [Node.js and npm](https://nodejs.org/) installed on your machine.

### 1. Install Dependencies
Clone the repository, open a terminal in the project directory, and run:
```bash
npm install
```

### 2. Start the Local Server
Launch the lightweight HTTP dev server:
```bash
npm run dev
```

### 3. Open the App
Open your web browser and navigate to:
```http
http://localhost:8080/ece-workspace.html
```

---

## 📂 Repository Structure

```text
├── node_modules/         # Local dependencies (Font Awesome & AnimeJS)
├── .gitignore            # Excludes node_modules from pushing to GitHub
├── ece-workspace.html    # Core application (Single file bundle)
├── package.json          # Package configuration & dev server scripts
└── README.md             # Project documentation
```

---

## ⚡ Controls & Key Telemetry

*   **Edit Profile**: Click **Edit Profile** on the operator card to adjust your name, title, skills list, and long-term engineering vision.
*   **Update Photo**: Hover/tap the avatar ring to upload a new profile photo.
*   **Add Subtasks**: Click on any task card to expand it and add specific subdivisions/action items.
*   **Drop Files**: Drag and drop any datasheet, PDF, or text file directly into the **Signal Vault** block for persistent offline storage.

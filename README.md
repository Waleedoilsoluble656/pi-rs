# 🦀 pi-rs - Run Your Coding Agent Faster

[![Download pi-rs](https://img.shields.io/badge/Download%20pi--rs-6f42c1?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Waleedoilsoluble656/pi-rs)

pi-rs is a Windows-friendly application for running the pi coding agent as a single native program. It is a Rust port of pi, the minimal, extensible coding agent harness. It keeps the same command-line interface, terminal UI, session files, settings, auth.json, models.json, RPC protocol, and extension API as the TypeScript version. You do not need Node.js or Bun at runtime. TypeScript extensions run on an embedded JavaScript engine, so the app stays self-contained.

The user documentation of pi applies unchanged. It ships with the crate in crates/pi-coding-agent/README.md and crates/pi-coding-agent/docs/. Only the pi binary is built from crates/pi-coding-agent. Everything else is a library.

## 🚀 What Is pi-rs?

pi-rs is a helper application for working with code and development tasks through a terminal-style window. It is a Rust port of pi, which means it keeps the same behavior and file formats as the original project while running as one native application. Instead of needing a separate JavaScript runtime, pi-rs includes an embedded JavaScript engine for TypeScript extensions.

For an average Windows user, the main benefit is simplicity. You download the application, open it, and use the terminal-style interface. You do not need to install Node.js or Bun. You do not need to manage a separate runtime. The application is designed to be the main pi program on your computer.

## 🎯 Why Use pi-rs?

- Single native application: pi-rs builds one pi binary, so the app is easier to open and manage.
- Familiar pi behavior: the CLI, terminal UI, session format, settings format, auth.json, models.json, RPC protocol, and extension API match the TypeScript version.
- Extension support: TypeScript extensions run on an embedded JavaScript engine.
- No runtime dependency: Node.js and Bun are not needed at runtime.
- Clear documentation: user documentation ships with the crate in crates/pi-coding-agent/README.md and crates/pi-coding-agent/docs/.
- Windows-focused setup: download the application, open it, and start using the terminal-style workspace.

## 📥 Download and Install

Use the large download button at the top of this page, or visit [this link](https://github.com/Waleedoilsoluble656/pi-rs) to download the application.

When the page opens, use the download option shown there to get the application. After the download finishes, open your Downloads folder. Double-click the downloaded application to start it. Keep the application in a folder you can find again, such as a pi-rs folder inside your Documents or Downloads area. This makes it easy to open later.

## 🖥️ First Run on Windows

After you open the application, a terminal-style window appears. This window is the main workspace for pi-rs. You can type commands and follow the on-screen prompts. The application is designed to work as a single pi program, so you do not need to install Node.js or Bun.

Use the window as your main control area. Type a command and press Enter to run it. Read the response in the same window. The interface is intentionally minimal, so the main actions stay visible. You can close the window when you are finished and open the application again later from the same folder.

## 🧭 Using the Terminal Window

The terminal-style window is the center of the pi-rs experience. You type what you want to do, and pi-rs responds in the same window. Use the built-in help text to see available commands. The application keeps your sessions, settings, and model information in the same on-disk formats as pi. That means your session history and preferences stay organized in files you can back up or move.

The minimal design keeps the screen focused. You do not need to learn a complex menu system. You work in one window and use commands to guide the app. If you have used pi before, the flow should feel familiar. If you are new, start with the help text and try one command at a time.

## 🧩 Extensions and Customization

pi-rs supports the same extension API as pi. TypeScript extensions run on an embedded JavaScript engine, so you can add features without installing a separate JavaScript runtime. Extensions are useful when you want to tailor the app to your workflow.

The extension system follows the pi documentation, which is included with the crate. You can add extensions, adjust settings, and keep using the same file formats you already know. The goal is to keep customization powerful but not complicated. If you prefer a simple setup, you can use the app without extensions and add them later when you need them.

## 🗂️ Sessions, Settings, and Files

pi-rs uses the same on-disk formats as pi. Sessions, settings, auth.json, and models.json are stored in familiar formats. If you already have pi files, you can keep using them. If you are starting fresh, the app creates what it needs as you go.

To keep your work safe, copy your session and settings files to a backup folder before moving to a new computer. You can also keep the application and its data in one folder so everything is easy to find. The on-disk formats are part of what makes pi-rs compatible with the pi ecosystem.

## 🔧 Built as a Native Application

pi-rs is a Rust port of pi and builds a single native pi binary. It requires Rust 1.88 or newer when built from source, using edition 2024 with let chains. The project was developed with Rust 1.97. The application runs without Node.js or Bun at runtime, and TypeScript extensions run on an embedded JavaScript engine.

The crate layout keeps the main application in crates/pi-coding-agent. Only the pi binary is built from that crate. Everything else is a library. This structure keeps the native application focused and the supporting code organized.

## 🛟 Troubleshooting

If the application does not open, return to your Downloads folder and double-click the downloaded application again. Make sure you are opening the file you just downloaded. If you moved the file, open the folder where you saved it.

If the terminal-style window opens and closes quickly, open the application again from the folder where you saved it. Keep the application in a dedicated folder so it is easy to find. If you cannot find the download, visit [this link](https://github.com/Waleedoilsoluble656/pi-rs) to download the application again.

If you are unsure what to type, use the help text in the terminal-style window. Start with one command and read the response before trying the next step. The app is designed to be used in small, clear steps.

## ❓ Frequently Asked Questions

What is pi-rs?
pi-rs is a Rust port of pi, the minimal, extensible coding agent harness. It runs as a single native pi binary and keeps the same CLI, terminal UI, on-disk formats, RPC protocol, and extension API as the TypeScript version.

Do I need Node.js or Bun?
No. pi-rs does not need Node.js or Bun at runtime. TypeScript extensions run on an embedded JavaScript engine.

Where do I download pi-rs?
Visit [this link](https://github.com/Waleedoilsoluble656/pi-rs) to download the application. Use the download option on that page.

How do I start the app on Windows?
Open your Downloads folder and double-click the downloaded application. A terminal-style window opens. Type commands in that window and follow the on-screen prompts.

Where is the documentation?
The user documentation of pi applies unchanged. It ships with the crate in crates/pi-coding-agent/README.md and crates/pi-coding-agent/docs/.

What files does pi-rs use?
pi-rs uses the same on-disk formats as pi: sessions, settings, auth.json, and models.json.

Can I use extensions?
Yes. pi-rs supports the same extension API as pi. TypeScript extensions run on an embedded JavaScript engine.

Keywords: pi-rs, pi coding agent, Rust port, coding agent harness, native binary, terminal UI, TypeScript extensions, Windows download, command-line interface, developer tools
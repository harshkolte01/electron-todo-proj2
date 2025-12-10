# Electron Todo App

A simple desktop todo list application built with Electron.js.

## What It Does

- Add new todo items through a dedicated window
- Display all todos in the main window
- Clear all todos with a menu option
- Cross-platform desktop application

## Topics Learned

- **Electron.js Basics**: Creating desktop applications with web technologies
- **BrowserWindow**: Managing multiple windows in Electron
- **IPC Communication**: Inter-process communication between main and renderer processes
- **Context Isolation**: Secure communication using preload scripts
- **Menu API**: Creating custom application menus
- **File Loading**: Loading HTML files in Electron windows

## How to Run

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the application:
   ```bash
   npm run electron
   ```

## Project Structure

- `index.js` - Main process (Electron backend)
- `main.html` - Main window (displays todos)
- `add.html` - Add todo window
- `preload.js` - Secure bridge between main and renderer processes
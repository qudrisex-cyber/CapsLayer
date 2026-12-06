Готовый текст для Reddit. Названия кнопок оставил рядом на русском, чтобы люди могли найти их в текущей версии скрипта.

# CapsLayer 3.2 — a Caps Lock command palette and macro builder for Windows

CapsLayer turns Caps Lock into a shortcut layer. Tap it to send Backspace, or hold it and press another key to run a command. You can launch apps, open files or websites, paste text snippets, and build multi-step macros from a graphical editor.

**Requirements:** Windows and AutoHotkey v2. No third-party libraries required.

## Getting started

1. If an older version is running, close it with **Win+Shift+K**.
2. Save the script as `CapsLayer.ahk` and run it with AutoHotkey v2.
3. Press **CapsLock+R** to open the command palette. Type to search, use the arrow keys to select a command, press **Enter** to run it, or **Esc** to close the palette.
4. Press **CapsLock+F2** or **Ctrl+Alt+F12** to open the editor. Select a command and choose its shortcut. Click **Assign** (`Назначить`), then **Save All** (`Сохранить всё`).
5. Click **Add** (`Добавить`) to create a command for an app, file, folder, website, or text snippet. Commands without a shortcut are still searchable in the palette.

## Change the browser CapsLayer launches

Open the editor with **Ctrl+Alt+F12**, go to **General Settings** (`Общие настройки`), and click **Browse** (`Обзор…`) next to the `zen.exe` path. Select the `.exe` for your preferred browser, such as `chrome.exe`, `firefox.exe`, or `msedge.exe`, then click **Save All** (`Сохранить всё`).

This changes the browser launched by CapsLayer’s built-in browser command. Windows keeps its own default browser for ordinary web links.

## Build your first macro

A macro can have up to **40 steps**. You can test a single step or run the whole sequence from the editor.

1. Open Notepad. Press **Ctrl+Alt+F12**, click **Macro** (`Сценарий…`), and name it `Date in a note`.
2. Click **Add Step** (`Добавить шаг`) → **Insert Text** (`Вставить текст`). Enter `Note from {{date}}` and make sure variables are enabled.
3. Click **From Open Windows** (`Из открытых окон`), pick Notepad, click **Select** (`Выбрать`), then **Done** (`Готово`).
4. Click **Test All** (`Проверить всё`). This inserts actual text into Notepad. Click **Done** (`Готово`), then **Save All** (`Сохранить всё`).
5. Press **CapsLock+R**, search for `Date in a note`, and press **Enter**.

Macro text supports `{{date}}`, `{{time}}`, and `{{datetime}}` when variables are enabled. Existing standalone text snippets are inserted literally.

If you leave a step’s target application blank, the macro uses the original window or the last window it found. To switch to an app you just launched, add a **Wait for Window** (`Дождаться окна`) step. This waits for the window to appear. Pages and documents can still be loading after the window opens.

**Test Step** runs the selected step on its own. **Input** is the default input mode. Try **Event** if an app has trouble receiving input. The editor validates step settings, while the target app determines whether it accepts the input.

Press **Ctrl+Alt+F11** to stop a running macro. Steps that already ran stay applied.

## Keyboard and mouse shortcuts

- Tapping **Caps Lock** sends one Backspace when you release it, with no auto-repeat.
- The original **CapsLock+Space/N/M/E/F/V/C/B/D** bindings are included. Letter shortcuts follow physical key positions on a standard PC keyboard.
- Use **Caps Lock** on its own as a modifier. For keyboard shortcuts without Caps Lock, include **Ctrl**, **Alt**, or **Win**.
- **XButton1** and **XButton2** are the side mouse buttons. Bind them on their own, with keyboard modifiers, or with Caps Lock. To bind a side button on its own, clear all modifier checkboxes.
- A binding replaces the normal action for that exact press. Use **Ctrl+side button** or **CapsLock+side button** to keep ordinary Back and Forward clicks available.
- Side buttons also work in the **Press Key / Mouse Button** (`Нажать клавишу / кнопку мыши`) macro step. That step sends a mouse click under the pointer. Before testing it, move the pointer over the target window. CapsLayer checks the window under the pointer before sending the click.
- Custom shortcuts are disabled inside CapsLayer windows. Conflict checks cover CapsLayer bindings. Other apps may use the same keys.
- **Ctrl+Alt+F12** is the reserved editor shortcut. **Win+Shift+K** exits the script.

## Settings, backups, and upgrades

Settings are stored in `%APPDATA%\CapsLayer\settings.ini`. The previous copy is saved as `settings.ini.bak`. Existing `General` settings such as `ZenPath`, `Notices`, and `Logging` are loaded automatically.

Saving in this version updates the settings file to `Schema=3`. The first save from an older settings format creates `settings.ini.pre-v3`. To go back to the old script, restore that backup as `settings.ini`.

Text snippets are stored in plain text. Logging is off by default and excludes typed text, clipboard contents, and snippet contents.

The script was checked through static analysis. Runtime behavior on Windows with AutoHotkey v2 still needs testing.

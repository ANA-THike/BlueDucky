# BlueDucky 🦆

### ESP32-Based Bluetooth HID Keyboard

BlueDucky is an ESP32-based Bluetooth HID project that turns an ESP32-WROOM development board into a wireless keyboard.

Using Bluetooth Low Energy (BLE), the ESP32 connects to a compatible computer and sends predefined keyboard inputs. A physical push button triggers the configured keyboard sequence, while an onboard LED provides connection status.

Designed for experimentation, automation, and learning about Bluetooth HID technology.

---

<p align="center">
  <img src="Img/blueducky-workflow.png"
       alt="BlueDucky project overview"
       width="800">
</p>

## ✨ Features

- **Bluetooth HID Emulation** – Emulates a wireless Bluetooth keyboard.
- **Physical Trigger** – Execute a predefined keyboard sequence using a single push button.
- **LED Status Indicator** – Displays Bluetooth connection status.
- **Automated Keystrokes** – Sends keyboard shortcuts and text automatically.
- **Configurable Payload** – Customize the keyboard sequence and commands.
- **Character-by-Character Typing** – Configurable delays help improve typing reliability.
- **Standalone Operation** – Runs directly on the ESP32 without requiring a PC-side application.

---

## 📸 Hardware Requirements

| Component    | Description                  |
| ------------ | ---------------------------- |
| ESP32-WROOM  | NodeMCU-32 development board |
| Push Button  | Physical input trigger       |
| USB Cable    | Programming and power        |
| Jumper Wires | Hardware connections         |

### Hardware Connections

| Component    | ESP32 GPIO |
| ------------ | ---------- |
| Push Button  | GPIO 15    |
| Built-in LED | GPIO 2     |
| Button GND   | GND        |

**Button wiring:**

Connect one terminal of the push button to GPIO 15 and the other terminal to GND.

The firmware uses the ESP32's internal pull-up resistor (`INPUT_PULLUP`).

---

## 📚 Software Requirements

- Arduino IDE
- ESP32 Arduino Core
- ESP32-BLE-Keyboard library

### Required Library

**ESP32-BLE-Keyboard**

Repository: [https://github.com/T-vK/ESP32-BLE-Keyboard](https://github.com/T-vK/ESP32-BLE-Keyboard)

### Installing the Library

1. Download the library from its GitHub repository.
2. Select **Code → Download ZIP**.
3. Open Arduino IDE.
4. Navigate to **Sketch → Include Library → Add .ZIP Library**.
5. Select the downloaded ZIP file.

---

## ⚙️ ESP32 Board Configuration

If you haven't installed the ESP32 board package:

1. Open Arduino IDE.
2. Navigate to **File → Preferences**.
3. Add the following URL under Additional Boards Manager URLs:

```text
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

4. Open **Tools → Board → Boards Manager**.
5. Search for `ESP32`.
6. Install **esp32 by Espressif Systems**.

### Recommended Settings

| Setting          | Configuration    |
| ---------------- | ---------------- |
| Board            | ESP32 Dev Module |
| Upload Speed     | 115200           |
| Partition Scheme | Default          |
| Programmer       | Default          |

---

## 🚀 Getting Started

### 1. Upload the Firmware

1. Connect the ESP32 to your computer.
2. Open the `.ino` sketch in Arduino IDE.
3. Select ESP32 Dev Module.
4. Select the correct COM port.
5. Upload the firmware.

### 2. Connect via Bluetooth

1. Power on the ESP32.
2. Open Bluetooth settings on your computer.
3. Search for available Bluetooth devices.
4. Find **ESP32 Ducky**.
5. Pair and connect to the device as a Bluetooth keyboard.

### 3. Execute the Keyboard Sequence

Once connected:

1. The onboard LED stays ON.
2. Press the physical push button.
3. The ESP32 sends the predefined keyboard sequence.
4. The configured text and keyboard inputs are transmitted.

---

## 💻 How It Works

BlueDucky uses the ESP32-BLE-Keyboard library to implement Bluetooth HID functionality.

The firmware operates through three main components:

### 1. Bluetooth Connection

The ESP32 advertises itself as a BLE keyboard using the device name:

```cpp
BleKeyboard bleKeyboard("ESP32 Ducky");
```

The computer can pair with it like a standard wireless keyboard.

### 2. Button Detection

GPIO 15 is configured as an input with an internal pull-up resistor.

When the button is pressed, the firmware detects the LOW state and triggers the configured sequence once. Releasing the button resets the trigger state.

### 3. LED Status

The onboard LED indicates the connection state.

| LED State | Meaning                          |
| --------- | -------------------------------- |
| Blinking  | Waiting for Bluetooth connection |
| ON        | Bluetooth keyboard connected     |

---

## 🛠️ Customizing the Keyboard Sequence

The keyboard sequence can be modified directly inside the Arduino sketch.

The `typeCommand()` function handles character-by-character typing and sends Enter at the end.

```cpp
void typeCommand(const char* cmd, int charDelay = 50) {
    for (int i = 0; i < strlen(cmd); i++) {
        bleKeyboard.write(cmd[i]);
        delay(charDelay);
    }

    bleKeyboard.write(KEY_RETURN);
}
```

Change the command string to customize the action.

For example:

```cpp
typeCommand("notepad", 50);
```

This types `notepad` and presses Enter.

The keyboard sequence should only be tested on computers you own or have permission to administer.

---

## 📌 Project Specifications

| Specification           | Details              |
| ----------------------- | -------------------- |
| Project Name            | BlueDucky            |
| Platform                | ESP32-WROOM          |
| Communication           | Bluetooth Low Energy |
| Device Type             | HID Keyboard         |
| Input                   | Physical Push Button |
| Status Output           | Built-in LED         |
| Trigger Pin             | GPIO 15              |
| LED Pin                 | GPIO 2               |
| Development Environment | Arduino IDE          |
| Programming Language    | C++                  |

---

## ⚠️ Notes and Limitations

- Designed for ESP32 boards supporting Bluetooth Low Energy.
- Bluetooth pairing and connection depend on the host operating system.
- Keyboard input is subject to the active keyboard layout.
- Timing values may need adjustment for different computers.
- UAC prompts and administrator permissions are controlled by Windows. The firmware cannot guarantee that an elevated action will be authorized.
- Test keyboard sequences only on authorized devices.

---

## 🔮 Future Improvements

Potential improvements for future versions:

- [ ] Multiple configurable keyboard sequences.
- [ ] OLED display for device status.
- [ ] Multiple physical trigger buttons.
- [ ] Menu-based payload selection.
- [ ] Configurable commands through a serial interface.
- [ ] Improved connection management.
- [ ] User-configurable typing speed.

---

## 📄 License

This project is distributed under the MIT License.

See the `LICENSE` file for details.

---

**BlueDucky** – A small ESP32 project exploring the possibilities of Bluetooth HID automation.

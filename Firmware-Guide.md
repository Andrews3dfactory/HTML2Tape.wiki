# 🔌 HTML2Tape Firmware Guide

This page explains how the Arduino firmware (`HTML2Tape.ino`) works and how it communicates with the HTML2Tape interface.

The firmware is intentionally simple so anyone can understand it, modify it, or extend it.

---

# 🧠 Overview

The firmware listens for **two commands** sent from the browser via WebSerial:

- `CONNECTED`
- `PRINT:<text>`

HTML2Tape sends these commands automatically when you click **Connect** or **Print**.

The Arduino receives the commands, parses them, and triggers the label‑drawing functions inside the Hack Pack Label Maker.

---

# 📡 Serial Setup

At the top of the `.ino` file, the firmware initializes the serial port:

```cpp
Serial.begin(9600);
```

This must match the baud rate used in `index.html`:

```js
await port.open({ baudRate: 9600 });
```

If these don’t match, you’ll get random characters or no response.

---

# 🔗 Handshake Command

When HTML2Tape connects, it sends:

```
CONNECTED
```

The Arduino can optionally respond with:

```cpp
Serial.println("READY");
```

This is just a confirmation that the board is alive and listening.

---

# 🖨 Print Command

When you type a label and click **Print**, HTML2Tape sends:

```
PRINT:Your Text Here
```

The firmware checks for this:

```cpp
if (incoming.startsWith("PRINT:")) {
    String text = incoming.substring(6);
    printLabel(text);
}
```

- `startsWith("PRINT:")` detects the command  
- `substring(6)` extracts the actual label text  
- `printLabel(text)` sends the text to the robot’s drawing system  

---

# ✏️ The printLabel() Function

This is the heart of the firmware.

Your version may look something like:

```cpp
void printLabel(String text) {
    // Move motors
    // Draw characters
    // Advance tape
}
```

Inside this function, the robot:

1. Reads each character  
2. Looks up the drawing pattern  
3. Moves the pen or marker  
4. Advances the tape  
5. Draws the next character  

This is the same logic used in the original Hack Pack firmware — HTML2Tape just sends the text faster.

---

# 🔄 Loop Logic

The main loop usually looks like:

```cpp
void loop() {
    if (Serial.available()) {
        char c = Serial.read();
        incoming += c;

        if (c == '\n') {
            processCommand(incoming);
            incoming = "";
        }
    }
}
```

This:

- Reads characters one by one  
- Builds them into a full command  
- Runs `processCommand()` when a newline is received  

---

# 🧹 Clearing the Buffer

After processing a command, the firmware clears the input:

```cpp
incoming = "";
```

This prevents leftover data from mixing with new commands.

---

# 🧪 Debugging Tips

You can print debug messages to the Serial Monitor:

```cpp
Serial.println("DEBUG: Got print command");
```

This helps when testing new features or troubleshooting.

---

# 🛠 Modifying the Firmware

You can safely modify:

- Motor speeds  
- Character spacing  
- Tape advance distance  
- Custom commands  
- New drawing modes  

Just make sure HTML2Tape sends the correct command format.

---

# 🎉 Summary

The firmware is simple:

1. Wait for serial input  
2. Detect `CONNECTED` or `PRINT:`  
3. Extract the text  
4. Draw the label  

HTML2Tape handles the UI.  
The Arduino handles the robot.  
Together, they make the Hack Pack Label Maker **WAY faster** and more fun to use.

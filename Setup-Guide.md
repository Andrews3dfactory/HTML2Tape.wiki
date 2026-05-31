# 🚀 HTML2Tape Setup Guide

Welcome to the **HTML2Tape Setup Guide**.  
This page walks you through installing the firmware, connecting your Hack Pack Label Maker, and using the HTML interface.

This method is **WAY faster** than joystick‑typing on the real label maker.  
Type → Print → Done.

---

# 🛠 1. Install the Arduino Software

You have two options:

### **Option A — Install the Arduino IDE**
Download the official Arduino app here:  
🔗 https://www.arduino.cc/en/software

### **Option B — Use the Hack Pack Online Editor**
CrunchLabs provides a browser‑based editor:  
🔗 https://www.hackpack.com/editor

Either one works.

---

# 📂 2. Open the Firmware File

Open the file:

```
HTML2Tape.ino
```

Then **copy and paste** the entire contents into your Arduino editor  
(Arduino IDE or HackPack online editor).

This firmware listens for:

- `CONNECTED`
- `PRINT:<text>`

---

# ⬆️ 3. Upload the Code to the Arduino

Click **Upload** in your Arduino editor.

Wait for it to finish flashing the board.

---

# ⚠️ **4. IMPORTANT — Close the Arduino Program**

**You MUST close the Arduino IDE or HackPack editor after uploading.**

If you leave it open, it will **lock the serial port** and HTML2Tape will NOT be able to connect.

---

# 🌐 5. Open HTML2Tape

You can either:

### **Option A — Open the local file**
Double‑click:

```
index.html
```

### **Option B — Use the GitHub Pages link**
[GitHub Page](https://[andrews3dfactory.github.io/HTML2Tape/](https://andrews3dfactory.github.io/HTML2Tape/))


---

# 🔌 6. Connect to the Label Maker

Inside HTML2Tape:

1. Click **Connect**
2. Select your Arduino board from the list
3. Click **Connect** again

You are now linked directly to the label maker.

---

# 📝 7. Print a Label

1. Type your text in the box  
2. Click **Print**  
3. Watch the robot write your label instantly  

---

# 🎉 Done!

You now have a **MUCH faster**, **MUCH easier**, **keyboard‑powered** label workflow.

No more joystick scrolling letter by letter.  
No more frustration.  
Just type → print → done.

HTML2Tape saves time, saves sanity, and makes the Hack Pack Label Maker actually fun to use.


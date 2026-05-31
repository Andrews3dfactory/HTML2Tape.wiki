# 🔧 Troubleshooting

If HTML2Tape isn’t working the way you expect, here are the most common fixes.

---

## ❌ HTML2Tape won’t connect to the Arduino
**Cause:** The Arduino IDE or HackPack editor is still open.

**Fix:**  
**Close ALL Arduino programs completely.**  
They lock the serial port, preventing WebSerial from connecting.

---

## ❌ “No compatible devices found”
**Possible causes:**
- Your browser doesn’t support WebSerial  
- You’re using Firefox or Safari  
- USB cable is charge‑only  

**Fixes:**
- Use Chrome, Edge, or Brave  
- Try a different USB cable  
- Make sure the Arduino is powered on  

---

## ❌ Nothing prints when I click “Print”
**Possible causes:**
- Wrong firmware uploaded  
- Arduino didn’t receive the handshake  
- Serial port is busy  

**Fixes:**
- Re‑upload `HTML2Tape.ino`  
- Make sure HTML2Tape sends `CONNECTED` first  
- Restart your browser  

---

## ❌ Label Maker prints random characters
**Cause:** Wrong baud rate.

**Fix:**  
Make sure the Arduino code uses:

```
Serial.begin(9600);
```

And HTML2Tape opens the port with:

```
baudRate: 9600
```

---

## ❌ The Connect button does nothing
**Fixes:**
- Refresh the page  
- Try a different USB port  
- Restart your computer  
- Make sure you’re not running inside an iframe or sandbox  

---

## ❌ The stars lag or UI feels slow
**Fix:**  
Lower the number of stars in the script:

```js
for (let i = 0; i < 200; i++) {
```
Change 200 → 100 or 50.

---
If you run into something not listed here, open an Issue on GitHub and I’ll help you out.

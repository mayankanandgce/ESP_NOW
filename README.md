# ESP-NOW Peer-to-Peer LED Control — Self-Practice Guidebook

Learn how to make two **ESP32** boards talk directly to each other using **ESP-NOW**—with no Wi-Fi router, internet connection, or IP setup required. One ESP32 acts as a **Sender** and toggles the built-in LED on a **Receiver** ESP32 once per second.

## What You Need

* **2x ESP32 development boards** (such as ESP32 DevKit modules)
* **2x USB data cables** to connect both boards to your computer (or one cable if swapping boards)
* **Arduino IDE** with the **ESP32 board package** installed
* **This GitHub repository**, containing:
  * `ESP mac Address` — Sketch to read a board's Station MAC address
  * `Receiver ESP32` — Firmware that listens for ESP-NOW packets and drives the onboard LED
  * `sender's firmware` — Firmware that sends counter and LED state packets to the target MAC address

> **Repo File Note:** In your repository, `ESP mac Address`, `Receiver ESP32`, and `sender's firmware` appear without `.ino` extensions. When copying code into Arduino IDE, paste it into a new `.ino` sketch (or rename/open the file inside a matching folder in Arduino IDE).

---

## Step-by-Step Self-Practice Lab

### Lab 1: Find the Receiver's MAC Address

Every ESP-NOW sender needs the exact 6-byte hardware MAC address of the board it wants to talk to.

1. Plug **ESP32 Board A (Receiver)** into your computer via USB.
2. Open the **`ESP mac Address`** code from this repository in Arduino IDE.
3. Go to **Tools > Board** and select your ESP32 board, then select its **COM port** under **Tools > Port**.
4. Click **Upload** (the first ESP32 compile can take a minute or two while core files build).
5. Open **Serial Monitor** (`Ctrl + Shift + M` or the top-right icon), set the baud rate to **115200**, and press the **EN / RST** button on the ESP32.
6. Copy the printed MAC array (for example: `{0xF0, 0x24, 0xF9, 0x0D, 0x46, 0x54}`).

* **Check:** You see the formatted `{0x.., 0x.., ...}` MAC address printed in the Serial Monitor.

---

### Lab 2: Flash the Receiver Firmware

Now load the receiver program onto **ESP32 Board A** so it listens for incoming packets and toggles its onboard LED (typically `GPIO 2`).

1. Keep **ESP32 Board A** connected to the same COM port.
2. Open the **`Receiver ESP32`** code from this repository in Arduino IDE.
3. Click **Upload**.
4. Open **Serial Monitor** at **115200 baud** and press **EN / RST**.

* **Check:** The Serial Monitor prints a ready message and waits for packets without throwing initialization errors.

---

### Lab 3: Configure and Flash the Sender Firmware

Now program **ESP32 Board B (Sender)** to transmit packets to Board A's MAC address.

1. Unplug **Board A** and plug **ESP32 Board B (Sender)** into your computer.
2. Open the **`sender's firmware`** code from this repository in Arduino IDE.
3. Locate the `receiverMac` array in the code and replace its values with the MAC address you copied in **Lab 1**.
4. Select **Board B's COM port** under **Tools > Port** and click **Upload**.
5. Open **Serial Monitor** at **115200 baud**.

* **Check:** The Serial Monitor shows delivery confirmation messages every second.

---

### Lab 4: Run Both Boards Together

Power both ESP32 boards at the same time (for example, Board B connected to your PC's Serial Monitor and Board A powered via a second USB port or USB power bank).

* **Check:** Every second, Board B reports successful delivery, and Board A's onboard LED switches **ON** and **OFF** while printing incrementing packet numbers in its Serial Monitor.

---

## Self-Practice Challenges (Try Modifying the Code!)

Once the basic link works, try these small experiments to build confidence:

1. **Reverse Roles:** Swap which board is Sender and which is Receiver by grabbing Board B's MAC address with `ESP mac Address` and updating `receiverMac` in `sender's firmware`.
2. **Change Blink Speed:** Adjust the loop `delay(...)` in `sender's firmware` (for example, `250` ms for fast blinking or `3000` ms for slow blinking) and observe how quickly the receiver responds.
3. **Add a Sensor or Button:** Read a push button, potentiometer, or sensor on the Sender ESP32, add that value to the data struct, and print it on the Receiver ESP32.
4. **Range & Obstacle Test:** Power the Sender from a portable USB battery pack and walk across rooms to see where packets begin dropping.

---

## Quick Troubleshooting

| Symptom | Likely Cause | What to Check |
| :--- | :--- | :--- |
| **Compile error on callback function** | ESP32 Arduino core version mismatch (`v2.x` vs `v3.x`) | Check your ESP32 board package version in **Boards Manager** and match the callback signature to your installed core version. |
| **Upload fails / times out** | Wrong COM port or board not entering bootloader | Select the right port under **Tools > Port**; on some boards, hold **BOOT** while clicking **Upload** until connecting starts. |
| **Blank or garbled Serial Monitor** | Baud rate mismatch | Set the bottom-right baud rate in Serial Monitor to **115200** and press **EN / RST**. |
| **`Delivery Status: Fail` on Sender** | Wrong `receiverMac` bytes or Receiver unpowered | Double-check all 6 hex values against **Lab 1** and confirm Receiver is powered on. |

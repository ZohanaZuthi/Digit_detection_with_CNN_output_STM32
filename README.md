
# Digit Detection Project using Python, CNN, Tkinter, and STM32 UART

## Project Overview

This project implements a **handwritten digit recognition system** with a **Graphical User Interface (GUI)** using **Python Tkinter**. The recognized digit is transmitted to an **STM32 microcontroller** via **UART**, enabling real-time display or control on the embedded device.

It demonstrates a complete workflow from **digit input through a GUI**, **CNN-based recognition**, and **embedded hardware output**.

---

## Features

* **Handwritten digit recognition** using Convolutional Neural Networks (CNN).
* **GUI interface** using Tkinter for drawing/inputting digits.
* Real-time digit output sent via **UART** to STM32.
* Lightweight and optimized for embedded integration.
* Easy to extend for additional microcontroller features.

---

## Architecture

1. **Frontend (Tkinter GUI)**

   * Provides a simple canvas to draw digits.
   * Button controls for predicting and sending digits.

2. **CNN Model**

   * Processes the drawn digit from the Tkinter canvas.
   * Predicts the digit using a trained CNN (TensorFlow/Keras or PyTorch).

3. **UART Communication**

   * Python script sends the predicted digit to STM32 via UART.

4. **STM32 Integration**

   * Receives data from UART.
   * Displays digit on connected peripherals (LCD, LEDs, etc.) or triggers actions.

---

## Requirements

### Software

* Python 3.8+
* Tkinter (for GUI)
* TensorFlow / Keras or PyTorch
* OpenCV / PIL (for image preprocessing)
* PySerial (for UART communication)
* NumPy

### Hardware

* STM32 microcontroller (e.g., STM32F103)
* USB-to-UART or UART pins connected to STM32
* Optional: LCD, LEDs, or other output devices

---

## Installation

1. Clone the repository:

```bash
git clone https://github.com/YourUsername/DigitDetection.git
cd DigitDetection
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Connect STM32 via UART.

---

## Usage

1. **Launch the GUI**

```bash
python gui_digit_detection.py
```

* Draw a digit on the canvas.
* Click **Predict** to see the digit recognized.
* Click **Send to STM32** to transmit via UART.

2. **Training the CNN Model (Optional)**

```bash
python train_model.py
```

* Only needed if you want to train your own model.

---

## File Structure

```
DigitDetection/
│
├── gui_digit_detection.py   # Tkinter GUI with digit canvas
├── train_model.py           # CNN model training script
├── digit_detection_uart.py  # Core prediction & UART communication
├── model.h5                 # Pre-trained CNN model
├── requirements.txt
├── README.md
└── utils/
    ├── preprocessing.py     # Image preprocessing functions
    └── uart_comm.py         # UART communication helper
```

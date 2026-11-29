# LED 8×8 Audio Spectrum Visualizer

An audio spectrum visualizer built around an **ESP32** microcontroller.
It captures sound through a digital I²S MEMS microphone, processes the
signal in real time using the Fast Fourier Transform (FFT), and displays
the frequency spectrum as coloured bars on an **8×8 NeoPixel LED
matrix**.

## Features

-   Audio input from a **DFRobot MSM261** I²S MEMS microphone.
-   Real-time audio spectrum analysis using FFT.
-   Division of the analysed spectrum into eight frequency bands.
-   Visualisation on a 64-pixel RGB **WS2812B** LED matrix.
-   Dynamic bar animation with immediate increases and gradual
    decreases.
-   Compact enclosure manufactured using 3D printing.

## How It Works

The device continuously collects audio samples from the I²S microphone.
The samples are processed using FFT, and the resulting frequency
components are grouped into eight bands. The amplitude of each band is
scaled to a bar height from 0 to 8 and displayed on the LED matrix.

The LED matrix uses serpentine addressing. The displayed bars rise
immediately when the signal level increases and gradually fall by one
position during subsequent update cycles.

### Audio Processing Parameters

  Parameter                                        Value
  --------------------------- --------------------------
  Microcontroller                                  ESP32
  Sampling frequency                            4,000 Hz
  FFT size                                   128 samples
  Sample resolution                               16-bit
  Number of frequency bands                            8
  Analysed frequency range                62.5--2,000 Hz
  Display refresh rate                     Approx. 20 Hz
  LED matrix                    8×8, 64 RGB WS2812B LEDs

### Frequency Bands

    Band     Frequency range Display colour
  ------ ------------------- ----------------
       1        62.5--125 Hz Blue
       2       125--187.5 Hz Green
       3    187.5--281.25 Hz Red
       4   281.25--406.25 Hz Blue
       5    406.25--562.5 Hz Green
       6    562.5--781.25 Hz Red
       7    781.25--1,250 Hz Blue
       8     1,250--2,000 Hz Green

LED brightness is limited in software to level 5 on a scale of 0--255 to
reduce power consumption.

## Hardware

The project uses the following main components:

-   **ESP32** --- main control unit.
-   **DFRobot MSM261** --- digital I²S MEMS microphone.
-   **NeoPixel 8×8 matrix** --- 64 individually addressable RGB WS2812B
    LEDs.
-   **LM317** --- voltage regulator in the power supply circuit.
-   Passive components used in the power supply and signal connections.
-   Li-Po battery (the project documentation lists a 3.7 V cell).
-   Single-sided PCB.
-   3D-printed PLA enclosure.

## Pin Configuration

The connections to the ESP32
are:

  Signal              ESP32 pin
  ----------------- -----------
  LED matrix data       GPIO 12
  I²S SCK                GPIO 2
  I²S WS                GPIO 15
  I²S DI                 GPIO 4

The microphone MODE pin is connected to GND to select the left channel.
Verify the pin assignment against the actual hardware revision and
wiring diagram before powering on the device.

## Software

The firmware was developed for the **Arduino IDE** and uses the
following libraries:

-   `Adafruit_NeoPixel` --- LED matrix control.
-   `DFrobot_MSM261` --- I²S microphone interface.
-   `arduinoFFT` --- Fast Fourier Transform calculations.

### Getting Started

1.  Install the Arduino IDE and the ESP32 board support package.
2.  Install the libraries listed above using the Arduino IDE Library
    Manager, or add them to the project using your preferred library
    management method.
3.  Open the project's source code in the Arduino IDE.
4.  Select the appropriate ESP32 board and serial port.
5.  Check the microphone, LED matrix, and power supply connections.
6.  Compile the firmware and upload it to the ESP32.


## PCB and Mechanical Design

The electronics are assembled on a single-sided PCB. 
The enclosure is made of PLA using 3D printing. It provides mounting
points for the PCB, space for the LED matrix and microphone, and
internal cable routing. The documented assembly sequence consists of
mounting the PCB on the internal supports, installing the LED matrix in
the front opening, positioning the microphone, connecting the wiring,
and closing the enclosure with M3 screws.

## Testing

The project documentation reports the following test results:

-   Operation across the 62.5--2,000 Hz frequency range.
-   Response latency below 100 ms.
-   Display refresh rate of approximately 20 Hz.
-   Current consumption of approximately 200 mA with LED brightness set
    to level 5.


## Authors

  Author                    Contribution
  ------------------------- -------------------------------
  **Grzegorz Wróblewski**   Software development and code
  **Michał Porażko**        PCB and electronics design
  **Jakub Łoziński**        Assembly and enclosure

## Project Context

The project was developed as part of the **Intelligent Electronics ---
Open Laboratory** course.

------------------------------------------------------------------------


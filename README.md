# Wine Fridge Humidity/Temperature Monitor

This project uses a Raspberry Pi 4 with an Adafruit 128x64 OLED Bonnet to build a real-time humidity and temperature tracker for a wine fridge. The first step is wiring the bonnet directly to the Pi's GPIO header (without stacking it as a HAT) and verifying the display over I²C.

## Hardware Wiring (Direct GPIO)
1. **Power down the Raspberry Pi 4** before wiring.
2. Solder or clip four female-to-female jumper wires between the bonnet's I²C pads and the Pi's header:

   | OLED Bonnet Pad | Raspberry Pi 4 Pin | Signal        |
   |-----------------|--------------------|---------------|
   | 3V (3V3)        | Pin 1              | 3.3 V power   |
   | GND             | Pin 6              | Ground        |
   | SDA             | Pin 3 (GPIO2)      | I²C data line |
   | SCL             | Pin 5 (GPIO3)      | I²C clock line |

   > The joystick and buttons remain unused for this setup. Their pins can be wired later once the display is working.

3. After wiring, power the Pi back on.

## Raspberry Pi Software Setup
1. Enable I²C support:
   ```bash
   sudo raspi-config
   ```
   - Navigate to **Interfacing Options → I2C → Yes** and reboot when prompted.

2. Install I²C utilities and verify the display is detected:
   ```bash
   sudo apt update
   sudo apt install -y i2c-tools
   sudo i2cdetect -y 1
   ```
   You should see an address (commonly `0x3C` or `0x3D`) confirming the SSD1306 display is reachable.

3. Create a Python virtual environment and install the required libraries:
   ```bash
   sudo apt install -y python3-pip python3-venv
   python3 -m venv ~/envs/oled
   source ~/envs/oled/bin/activate
   pip install --upgrade pip
   pip install adafruit-circuitpython-ssd1306 adafruit-blinka pillow
   ```

4. Save the following test script as `oled_test.py`:
   ```python
   import board
   import busio
   from PIL import Image, ImageDraw, ImageFont
   import adafruit_ssd1306

   i2c = busio.I2C(board.SCL, board.SDA)
   oled = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c)

   oled.fill(0)
   oled.show()

   width = oled.width
   height = oled.height
   image = Image.new("1", (width, height))
   draw = ImageDraw.Draw(image)

   draw.rectangle((0, 0, width, height), outline=0, fill=0)
   font = ImageFont.load_default()
   draw.text((0, 0), "Wine Fridge", font=font, fill=255)
   draw.text((0, 16), "Display Test", font=font, fill=255)
   draw.text((0, 32), "Humidity/Temp", font=font, fill=255)

   oled.image(image)
   oled.show()
   ```

5. Run the script:
   ```bash
   python oled_test.py
   ```
   The OLED should display the sample text. If not, verify wiring and rerun `i2cdetect -y 1` to confirm the bonnet is detected.

Once the display is working, you can proceed to integrate the HDC3021 sensor and joystick controls for humidity adjustments.

# ESP32C3
https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/hw-reference/index.html


## ESP32C3 arduino
FQBN: esp32:esp32:esp32c3 (ESP32C3 Dev Module)

### Pins
```
static const uint8_t TX = 21;
static const uint8_t RX = 20;

static const uint8_t SDA = 8;
static const uint8_t SCL = 9;

static const uint8_t SS = 7;
static const uint8_t MOSI = 6;
static const uint8_t MISO = 5;
static const uint8_t SCK = 4;

static const uint8_t A0 = 0;
static const uint8_t A1 = 1;
static const uint8_t A2 = 2;
static const uint8_t A3 = 3;
static const uint8_t A4 = 4;
static const uint8_t A5 = 5;
```
esp32/hardware/esp32/3.3.11/variants/esp32c3/pins_arduino.h

#### Boot and Strapping pins
- Boot pin **GPIO9** may has push switch.
- Strapping pin **GPIO2** and **GPIO8** can be pull-up'd on some boards.


### Serial
Arduino `Serial` is bound for UART by default. Enabling 'USB CDC On Boot' option(`CDCOnBoot=cdc`) makes `Serial` bound for USB CDC instead of UART.

```
$ arduino-cli compile -v --upload -b esp32:esp32:esp32c3:CDCOnBoot=cdc U8g2Test/ -p /dev/ttyACM2

$ arduino-cli board details -b esp32:esp32:esp32c3
...
Option:        USB CDC On Boot                                                      CDCOnBoot
               Disabled                                      ✔                      CDCOnBoot=default
               Enabled                                                              CDCOnBoot=cdc
...
```

#### USB CDC and UART
With ESP32 with 'USB Serial/JTAG Controller', to use both UART and USB CDC at same time you can use `HWCDC` object to access USB CDC, not `USBCDC`(software based). You can always refer UART0 as `Serial0` and USB CDC as `HWCDCSerial` here.

```
#if !ARDUINO_USB_CDC_ON_BOOT
HWCDC HWCDCSerial;
#endif

void setup(void) {
  Serial0.begin(115200);
  HWCDCSerial.begin();
} 
  
void loop(void) {
  Serial0.print(".");
  HWCDCSerial.print(".");
  delay(500);
}
```

These macros prints on both UART and USB CDC.
```
#ifdef ARDUINO_USB_MODE                                                                         
#if !ARDUINO_USB_CDC_ON_BOOT                                                                    
HWCDC HWCDCSerial;                                                                              
#endif                                                                                          
#define serial_begin(baud)     do { Serial0.begin(baud);    HWCDCSerial.begin(); HWCDCSerial.setTxTimeoutMs(0); } while (0)
#define serial_print(...)      do { Serial0.print(__VA_ARGS__);   HWCDCSerial.print(__VA_ARGS__);   } while (0)                                                                               
#define serial_println(...)    do { Serial0.println(__VA_ARGS__); HWCDCSerial.println(__VA_ARGS__); } while (0)                                                                               
#define serial_printf(...)     do { Serial0.printf(__VA_ARGS__);  HWCDCSerial.printf(__VA_ARGS__);  } while (0)                                                                               
#define serial_flush()         do { Serial0.flush();  HWCDCSerial.flush();  } while (0)         
#else                                                                                           
#define serial_print(...)      Serial.print(__VA_ARGS__)                                        
#define serial_println(...)    Serial.println(__VA_ARGS__)                                      
#define serial_printf(...)     Serial.printf(__VA_ARGS__)                                       
#define serial_flush()         Serial.flush()                                                   
#endif
```

These macros are defined for **esp32c3** by default. See `platform.txt` and `boards.txt`.

    ARDUINO_USB_MODE=1
    ARDUINO_USB_CDC_ON_BOOT=0


### Erase flash
build option to erase all flash before sketch upload. `--board-options "EraseFlash=all"`

    arduino-cli -v -b esp32:esp32:esp32c3 compile . --upload -p /dev/ttyACM0 --board-options "EraseFlash=all"




## ESP32-C3-WROOM-02
<img width="512" height="509" alt="image" src="https://github.com/user-attachments/assets/b078dbdb-79bf-44ab-ae4d-07e312ce4367" />

https://documentation.espressif.com/esp32-c3-wroom-02_datasheet_en.html

## ESP32C3_breakout
![](https://i.imgur.com/LmKOyyz.png)


<img width="604" height="568" alt="ESP32C3_breakout" src="https://github.com/user-attachments/assets/46d51316-6c30-4394-8335-be4010dcc373" />

Note that pulldown resistor R3 10kOhm is not needed for ESP32C3 and  should be removed. 

## ESP32 downloader
![](https://i.imgur.com/sNQqe7s.png)

### Capacitor on BOOT pin
2026-08-23
ESP32-C3 GPIO9/BOOT is used as I2C SCL pin in Arduino. In previous revision(2024-03) C4 0.1uF wired with BOOT switch prevents I2C signal. Found that U8g2 example did not work with the capacitor on ESP32C3. Removing C4 solved the problem.

Espressif ESP-Prog uses 1nF capacitor and 22K registor with switches. That small capacitor seems to work.
https://docs.espressif.com/projects/esp-iot-solution/en/latest/hw-reference/ESP-Prog_guide.html





# Arduino ESP32 USB mode
platform.txt

## ARDUINO_USB_MODE=0/1(specified with {build.usb_mode})
both USB-OTG and Hardware CDC and JTAG

- ESP32S3
- ESP32P4

## ARDUINO_USB_MODE=0
USB-OTG / Software CDC (TinyUSB)

- ESP32S2

## ARDUINO_USB_MODE=1
Hardware CDC and JTAG

- ESP32C3
- ESP32C5
- ESP32C6
- ESP32C61
- ESP32H2

## ARDUINO_USB_MODE is not defined
No USB

- ESP32
- ESP32C2
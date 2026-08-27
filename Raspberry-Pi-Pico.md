# Raspberry Pi Pico
https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html#pico1

<img width="1024" alt="pico_pinouts" src="https://github.com/user-attachments/assets/30c0b865-ea06-4f1b-8426-1b31d4346927" />

- Pico board Datasheet
https://pip-assets.raspberrypi.com/categories/610-raspberry-pi-pico/documents/RP-008307-DS-2-pico-datasheet.pdf

## RP2040
- Datasheet
https://pip-assets.raspberrypi.com/categories/814-rp2040/documents/RP-008371-DS-1-rp2040-datasheet.pdf
- Hardware Design
https://pip-assets.raspberrypi.com/categories/814-rp2040/documents/RP-008279-DS-1-hardware-design-with-rp2040.pdf


# one button bootselect
## RP2040
- https://blog.shapoco.net/2023/1017-raspico-longpush-button/

## RP2350
`DOUBLE_TAP` in `BOOT_FLAG1`
- https://github.com/raspberrypi/pico-sdk/issues/2043

# Debugprobe
https://github.com/raspberrypi/debugprobe

Connection:
```
Pico A GP2 -> Pico B SWCLK
Pico A GP3 -> Pico B SWDIO
Pico A GP4/UART1 TX -> Pico B GP1/UART0 RX
Pico A GP5/UART1 RX -> Pico B GP0/UART0 TX
```
where Pico A is debugprobe and Pico B is target.

To power Pico A with Pico B, connect the following pins:
- When using USB in device mode, or not at all, connect VSYS to VSYS
- When acting as a USB Host, connect VBUS to VBUS to provide 5 V on the USB connector.

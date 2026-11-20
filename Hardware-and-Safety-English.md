# Hardware & safety

## Before powering on

- Verify wiring against the [README hardware documentation](https://github.com/HASE-HGV/Roboterarm-HASE#3-hardware). Raspberry Pi GPIO pins are not 5 V tolerant.
- Check motor and logic supplies, common ground, and driver wiring against the project diagram.
- Use the A4988 VMOT supply capacitor close to the driver and set current limit using the datasheet for the specific module; clone boards may differ.
- Keep the movement area clear. For initial tests, secure or disconnect motors and ensure motor power can be cut promptly.

## Limits of software checks

CI compiles the hardware feature but does not physically test GPIO, wiring, drivers, or motors. Step counts without feedback do not prove the arm's actual position. Do not assume homing, collision detection, or software limits are independent safety systems.

## Network access

The HTTP server is not an authentication or encryption boundary. Keep it on a trusted, isolated network and never expose it directly to the Internet. In an unsafe situation, stop the server and cut motor power independently.

See the [A4988 datasheet](https://www.pololu.com/file/0J450/A4988.pdf), the [German version](Hardware-and-Safety), and the [README hardware section](https://github.com/HASE-HGV/Roboterarm-HASE#3-hardware).
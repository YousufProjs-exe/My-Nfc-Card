# My-Nfc-Card
I built it in KiCad using Guide provided by Advent HackClub 
Its my NFC card for my introduction, listing my portfolio , some projects and more!

## Features

- **NFC functionality** – Allows a compatible phone to read the card and open my portfolio.
- **Custom PCB** – Designed from scratch in EasyEDA Standard.
- **Custom NFC antenna** – Designed as part of the PCB layout.
- **Energy-harvesting LED** – Uses energy from the NFC field to power an LED.
- **QR code** – Provides another way to access my portfolio.
- **Custom artwork** – The PCB itself is designed to look like a business card.


## Design Preview

These are the current design previews from EasyEDA and the Gerber files.

### Front Design

![Front Design](./screenshots/front.png)

### Back Design

![Back Design](./ss/back.png)

### PCB Layout

![PCB Layout](./ss/pcb.png)

### Schematic

![Schematic](./ss/sch.png)


## How It Works

BITSHIFT uses NFC to make sharing my portfolio easier.

When a compatible phone is brought close to the card, the NFC reader in the phone powers and communicates with the NFC chip. The chip provides the stored information, allowing the phone to open the portfolio link.

The card also includes a QR code as an alternative way to access the same destination.

The LED is designed to use energy from the NFC field, so it does not need a separate battery.


[BOM CSV](./production/bom.csv)


## Tools Used

- **KiCad** – Schematic capture and PCB design.
- **Hack Club Jams – Hacker Card** – Initial project reference.
- **Hack CLub Advent - Mission 3** - Guide to help the progress.
- **GitHub** – Source files, design exports, and project documentation.

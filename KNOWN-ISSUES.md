# Known issues

The known limitations of the current version. You do not need to report them — unless you see more than what is described here. The changes of every release are in its note on [hexaturnos.org/zmiany](https://hexaturnos.org/zmiany).

## Hardware

- **NVIDIA graphics cards:** gaming on them is in development. The panel already shows an NVIDIA card and the driver branch it needs (Gaming mode → “NVIDIA card”). 3D graphics of virtual machines and AI applications on the graphics card work only with AMD cards, on the Linux kernel's driver. Computers with an NVIDIA card are the ones we checked the system on least.
- **Intel graphics cards** have not been checked for gaming.
- **Computers with an Intel processor** have not been checked — we tested the system on computers with AMD processors.
- **Hardware RAID** has not been tested: the system sees a controller's volume as one disk, and HexaturnOS makes its mirrors and arrays itself, from disks connected directly.
- **Other hardware:** the system has been checked on few computers — on other hardware it may behave differently.

## Requirements

- The minimum memory and the recommended size of the system disk are not yet established. We check the system on a computer with 8 GB of RAM and a 128 GB SSD system disk — the requirements are on [hexaturnos.org/wymagania](https://hexaturnos.org/wymagania).

## Phone app

- The phone app runs only on Android 8 or newer.

# Znane problemy · Known issues

[Polski](#polski) · [English](#english)

## Polski

Znane ograniczenia bieżącej wersji. Nie musisz ich zgłaszać — chyba że widzisz coś więcej niż to, co tu opisano. Zmiany w każdym wydaniu podaje jego notatka na stronie [hexaturnos.org/zmiany](https://hexaturnos.org/zmiany).

### Sprzęt

- **Karty graficzne NVIDIA:** granie na nich jest w rozwoju. Panel już pokazuje kartę NVIDIA i gałąź sterownika, której potrzebuje (Tryb gry → „Karta NVIDIA”). Grafika 3D maszyn wirtualnych i aplikacje AI na karcie graficznej działają tylko z kartami AMD, na sterowniku z jądra Linuksa. Na komputerach z kartą NVIDIA system sprawdzaliśmy najmniej.
- **Karty graficzne Intel** nie były sprawdzane w trybie gry.
- **Komputery z procesorem Intel** nie były sprawdzane — system testowaliśmy na komputerach z procesorami AMD.
- **Sprzętowy RAID** nie był testowany: wolumen kontrolera system widzi jako jeden dysk, a lustra i macierze HexaturnOS robi sam z dysków podłączonych wprost.
- **Inny sprzęt:** system sprawdzaliśmy na niewielu komputerach — na innym sprzęcie może działać inaczej.

### Wymagania

- Minimalna ilość pamięci RAM i zalecana pojemność dysku systemowego nie są jeszcze ustalone. System sprawdzamy na komputerze z 8 GB RAM i dyskiem systemowym SSD 128 GB — wymagania podaje strona [hexaturnos.org/wymagania](https://hexaturnos.org/wymagania).

### Aplikacja na telefon

- Aplikacja na telefon działa tylko na Androidzie 8 lub nowszym.

## English

The known limitations of the current version. You do not need to report them — unless you see more than what is described here. The changes of every release are in its note on [hexaturnos.org/zmiany](https://hexaturnos.org/zmiany).

### Hardware

- **NVIDIA graphics cards:** gaming on them is in development. The panel already shows an NVIDIA card and the driver branch it needs (Gaming mode → “NVIDIA card”). 3D graphics of virtual machines and AI applications on the graphics card work only with AMD cards, on the Linux kernel's driver. Computers with an NVIDIA card are the ones we checked the system on least.
- **Intel graphics cards** have not been checked for gaming.
- **Computers with an Intel processor** have not been checked — we tested the system on computers with AMD processors.
- **Hardware RAID** has not been tested: the system sees a controller's volume as one disk, and HexaturnOS makes its mirrors and arrays itself, from disks connected directly.
- **Other hardware:** the system has been checked on few computers — on other hardware it may behave differently.

### Requirements

- The minimum memory and the recommended size of the system disk are not yet established. We check the system on a computer with 8 GB of RAM and a 128 GB SSD system disk — the requirements are on [hexaturnos.org/wymagania](https://hexaturnos.org/wymagania).

### Phone app

- The phone app runs only on Android 8 or newer.

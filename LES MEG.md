# NexusDrive BLE

En app på telefonen som kjører en likestrømsmotor gjennom en ESP32 og en H-bro, over Bluetooth Low Energy.
Laget av [Rune Johansen](https://r-j.no).

*In English: [README.md](README.md).*

**Åpne appen:** [runej42-stack.github.io/nexus-drive](https://runej42-stack.github.io/nexus-drive/)

## Hva den gjør

* **Gass** fra 0 til 255 (8-bits PWM), vist på en rund måler.
* **Forover og bakover.**
* **Aktiv brems.** Bremsen er på når appen kobler til, og gass og retning er låst så lenge den er på.
  Når bremsen settes på, settes farten også til 0.
* **Status og målinger:** motorens tilstand, batterispenning og temperatur i driveren fra ESP32-en.
* **Logg** over alt som sendes og mottas.
* Kan installeres på telefonen (PWA). Selve appen virker uten nett.

## Krav

Appen trenger Web Bluetooth: **Chrome eller Edge på Android, Windows, macOS eller Linux.**
Den virker ikke i Safari på iPhone eller iPad. Siden må åpnes over https, og det gjør GitHub Pages.

## Bluetooth-oppsett

Appen ser etter en enhet med navn som begynner på `NexusDrive`, og bruker denne tjenesten:

| Hva | UUID | Retning | Innhold |
|---|---|---|---|
| Tjeneste | `4fafc201-1fb5-459e-8fcc-c5c9c331914b` | | |
| Fart | `beb5483e-36e1-4688-b7f5-ea07361b26a8` | skriv | 1 byte, 0–255 (PWM) |
| Retning | `cba1e485-a75d-4f3b-8541-d326f6d4d123` | skriv | 1 byte, 0 = forover, 1 = bakover |
| Brems | `d326f6d4-a75d-4f3b-8541-beb5483e36e1` | skriv | 1 byte, 1 = brems på, 0 = brems av |
| Målinger | `e326f6d4-a75d-4f3b-8541-beb5483e36e2` | varsling (valgfri) | 4 byte: spenning × 100 (høy byte, lav byte), temperatur i °C, driftstid |

Alt skrives med svar fra enheten (*write with response*). Når appen kobler til, sender den brems = 1, fart = 0 og valgt retning.

## ESP32-programmet

Programmet til ESP32-en er ikke lagt ut ennå. Et ESP32-program som tilbyr tjenesten over og styrer en H-bro
ut fra de tre verdiene, virker med appen.

## Filer

| Fil | Innhold |
|---|---|
| `index.html` | Hele appen: oppsett, utseende og Bluetooth-koden |
| `manifest.json` | Navn, farger og ikon for installering på telefonen |
| `sw.js` | Service worker, så appen åpner uten nett |
| `icon.svg` | Ikonet |

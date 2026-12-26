# cheddar-disco-posters

De posters in de VRChat-wereld Cheddar Disco. Wat je hier vervangt, hangt binnen het halfuur in de wereld, zonder upload.

| Bestand | Waar het hangt |
|---|---|
| `poster1.jpg`, `poster2.jpg`, `poster3.jpg` | aan de ingang, van de deur naar binnen toe |
| `poster4.jpg`, `poster5.jpg` | in de VIP boven, boven de vijver (links, rechts) |
| `posters.txt` | welke VRChat-groep opent als je op de poster klikt |
| `lineup.txt` | het bord **TONIGHT** aan de ingang: wie er draait |

## Een poster vervangen

1. Maak de poster staand, 1024 x 1448 pixels, als jpg. Nooit groter dan 2048 pixels.
2. Geef hem exact dezelfde naam, bijvoorbeeld `poster2.jpg`.
3. Kies hier **Add file > Upload files**, sleep hem erin en klik op **Commit changes**.

## Een groep koppelen

`posters.txt` heeft vijf regels: regel 1 hoort bij poster 1, regel 2 bij poster 2, enzovoort.

- Zet er het ID van de groep (`grp_...`). Je vindt het in het adres van de groepspagina op vrchat.com.
- Zet een streepje als er geen groep is. Dan kun je op die poster niet klikken.

## De line-up aanpassen

Open `lineup.txt`, klik op het potlood, pas de regels aan en klik op **Commit changes**.

- Eén regel per dj, zoals je het wil lezen, bijvoorbeeld `FRI 22:00  DJ NAME`. Hoogstens zes regels van hoogstens 38 tekens.
- Een regel die met `#` begint is een notitie voor jezelf en komt niet op het bord.
- Een regel die met `grp_` begint is de groep die de knop **JOIN OUR GROUP** opent.

## Let op

Deze repo is openbaar: iedereen kan zien wat erin staat. Zet hier alleen posters die van jou zijn, of waarvoor de groep toestemming gaf.

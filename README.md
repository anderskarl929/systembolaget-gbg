# systembolaget-gbg

CLI för att lista viner i **Systembolagets tillfälliga sortiment** som finns i Göteborgsbutiker. Hämtar lagerstatus parallellt från Systembolagets publika API och filtrerar på pris, färg, ekologiskt m.m.

## Funktioner

- Listar alla viner i tillfälliga sortimentet som har lager i någon av de 12 göteborgsbutikerna
- Filtrerar på färg (rött/vitt/rosé/mousserande/orange), prisintervall, minsta lagernivå, ekologiskt
- Begränsa till specifika butiker via siteId
- Sorterar på pris, namn eller totalt lager
- Output: CSV, Markdown eller båda
- Ingen auth krävs — nyckeln extraheras automatiskt från Systembolagets Next.js-bundle vid varje körning

## Installation

```bash
git clone https://github.com/anderskarl929/systembolaget-gbg.git
cd systembolaget-gbg
pip install requests
```

## Användning

```bash
# Alla viner, alla 12 butiker
python ts_gbg.py

# Rött vin under 200 kr
python ts_gbg.py --color rött --max-price 200

# Bara två butiker, minst 3 flaskor, sorterat på pris
python ts_gbg.py --stores 1404,1410 --min-stock 3 --sort price

# Snabb testkörning, bara markdown-output, max 50 artiklar
python ts_gbg.py --output md --limit 50
```

## Flaggor

| Flagga | Default | Beskrivning |
|--------|---------|-------------|
| `--color` | `alla` | rött, vitt, rosé, mousserande, orange, alla |
| `--min-price` | `0` | Lägsta pris i kr |
| `--max-price` | inf | Högsta pris i kr |
| `--min-stock` | `1` | Minsta lager i någon GBG-butik |
| `--stores` | alla 12 | Komma-separerad lista med siteId |
| `--only-organic` | av | Bara ekologiska |
| `--sort` | `price` | price, name, stock |
| `--limit` | obegränsat | Max antal artiklar i output |
| `--workers` | `15` | Parallella HTTP-trådar |
| `--output` | `both` | csv, md eller both |
| `--outdir` | `./output` | Mapp för output-filer |
| `--cache` | av | Cacha API-svar lokalt mellan körningar |

## Butiker (siteId → namn)

| siteId | Butik |
|--------|-------|
| 1404 | Avenyn |
| 1406 | Kungstorget 1 |
| 1407 | Olskroken |
| 1409 | Torpavallsgatan 4 |
| 1410 | Nordstan |
| 1411 | Linnégatan 28 B |
| 1412 | Kapellplatsen 4 |
| 1413 | Gårda |
| 1414 | Backaplan |
| 1415 | Karl Johansgatan 85 |
| 1417 | Eriksberg |
| 1418 | Gamlestaden |

## Krav

- Python 3.9+
- `requests`

## Anmärkning

Verktyget använder Systembolagets publika `api-extern.systembolaget.se`-endpoints — samma som deras egna webbsida. Ingen API-nyckel krävs av användaren; den hämtas vid körning från Systembolagets egna Next.js-bundle. Respektera Systembolagets villkor och undvik aggressiv polling.

## Licens

MIT

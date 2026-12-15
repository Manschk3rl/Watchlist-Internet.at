# Watchlist-Internet.at – Domainlisten

> [!IMPORTANT]
> **Haftungsausschluss:** Dieses Repository ist ein privates Projekt und steht in **keiner offiziellen Verbindung, Kooperation oder Partnerschaft** mit der Watchlist Internet bzw. deren Betreibern. Die Listen sind **ausschließlich für den Eigengebrauch** gedacht und werden ohne Gewähr auf Richtigkeit, Vollständigkeit oder Aktualität bereitgestellt. Die Nutzung erfolgt auf eigene Verantwortung; für Schäden oder Fehlblockierungen wird keine Haftung übernommen.
>
> Sämtlicher Dank für die Recherche und Pflege der Daten gebührt der [Watchlist Internet](https://www.watchlist-internet.at/).

Automatisch aktualisierte Listen betrügerischer und problematischer Domains, aufgeteilt nach Kategorie.
Die Daten stammen von der [Watchlist Internet](https://www.watchlist-internet.at/) und werden täglich abgeglichen.
Ein Commit entsteht nur, wenn sich eine Liste tatsächlich geändert hat.

## Ordner

| Ordner | Inhalt | Format |
|---|---|---|
| [`universal/`](universal/) | Alle Domains, unformatiert – für eigene Skripte, DNS-Blocker, Firewalls, ... | eine Domain pro Zeile |
| [`adblock-plus/`](adblock-plus/) | Alle Domains im ABP Adblock-Plus Syntax/Format – für uBlock Origin, AdGuard Home, ... | `\|\|domain.tld^` mit Listen-Header |

Jede Kategorie hat in beiden Ordnern eine eigene Datei mit gleichem Namen, z. B.:

- `betruegerische_shops.txt` - Betrügerische Shops
- `problematische_shops.txt` - Problematische Shops
- `abo_fallen.txt` - Abo-Fallen
- `immobilienagenturen.txt` - Immobilienagenturen
- `anwaltskanzleien.txt` - Anwaltskanzleien
- `urlaubsbuchung.txt` - Urlaubsbuchung
- `handwerker.txt` - Handwerksdienste
- `speditionen.txt` - Speditionen
- `betruegerische_jobangebote.txt` - Betrügerische Jobangebote
- `finanzbetrug.txt` - Finanzbetrug
- `automatisierte_warnungen.txt` - Automatisierte Warnungen

Die vollständige, aktuelle Übersicht steht in den jeweiligen Ordnern.

## Beispiel

`universal/finanzbetrug.txt`
```
1-proof.cyou
101vectorcenter.sbs
```

`adblock-plus/finanzbetrug.txt`
```
! Title: Watchlist Internet – Finanzbetrug
! Updated: 2026-12-15T04:17:00Z
! Expires: 1 day
! Homepage: https://github.com/Manschk3rl/Watchlist-Internet.at
||1-proof.cyou^
||101vectorcenter.sbs^
```

## In [uBlock Origin](https://www.ublockorigin.com/) hinzufügen

1. Auf das uBlock-Origin-Symbol im Browser klicken und das **Dashboard** öffnen (Zahnrad-Symbol).
2. Zum Reiter **Filterlisten** wechseln.
3. Ganz nach unten scrollen und unter **Importierte Listen** > **Filterliste hinzufügen ...** öffnen.
4. Die Raw-URL der gewünschten Liste einfügen. z.B.:
   ```
   https://raw.githubusercontent.com/Manschk3rl/Watchlist-Internet.at/main/adblock-plus/abo_fallen.txt
   https://raw.githubusercontent.com/Manschk3rl/Watchlist-Internet.at/main/adblock-plus/anwaltskanzleien.txt
   https://raw.githubusercontent.com/Manschk3rl/Watchlist-Internet.at/main/adblock-plus/automatisierte_warnungen.txt
   https://raw.githubusercontent.com/Manschk3rl/Watchlist-Internet.at/main/adblock-plus/betruegerische_jobangebote.txt
   https://raw.githubusercontent.com/Manschk3rl/Watchlist-Internet.at/main/adblock-plus/betruegerische_shops.txt
   https://raw.githubusercontent.com/Manschk3rl/Watchlist-Internet.at/main/adblock-plus/finanzbetrug.txt
   https://raw.githubusercontent.com/Manschk3rl/Watchlist-Internet.at/main/adblock-plus/handwerker.txt
   https://raw.githubusercontent.com/Manschk3rl/Watchlist-Internet.at/main/adblock-plus/immobilienagenturen.txt
   https://raw.githubusercontent.com/Manschk3rl/Watchlist-Internet.at/main/adblock-plus/problematische_shops.txt
   https://raw.githubusercontent.com/Manschk3rl/Watchlist-Internet.at/main/adblock-plus/speditionen.txt
   https://raw.githubusercontent.com/Manschk3rl/Watchlist-Internet.at/main/adblock-plus/urlaubsbuchung.txt
   ```
5. Oben auf **Änderungen übernehmen** klicken.

uBlock Origin aktualisiert die Listen danach selbstständig einmal täglich.

## In [AdGuard Home](https://www.adguard.com/) hinzufügen

[So erstellen Sie Ihre eigenen Werbefilter | AdGuard Knowledge Base](https://adguard.com/kb/de/general/ad-filtering/create-own-filters/)

## In [FRITZ!Box](https://www.fritz.com/) hinzufügen

[DNS-Filter in FRITZ!Box einrichten](https://fritz.com/de-at/apps/knowledge-base/fritz-box-dsl-fiber-7-90/4463_DNS-Filter-in-FRITZ-Box-einrichten)

## Hinweis

Fehleinträge oder Fragen zu einzelnen Domains bitte direkt an die [Watchlist Internet](https://www.watchlist-internet.at/) richten.

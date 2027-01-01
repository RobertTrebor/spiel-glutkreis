# Glutkreis

Ein Ein-Daumen-Arcade-Spiel für Android (Hochformat, läuft im Browser oder als WebView/PWA).

## Idee

Ein Funke kreist unaufhörlich auf einem Ring. **Ein Tipp irgendwo auf den Bildschirm kehrt seine Richtung um** – mehr Steuerung gibt es nicht.

- Orange **Glut** einsammeln gibt einen Punkt und macht den Funken schneller.
- Alle drei Punkte entsteht ein weiteres blaues **Frostfeld** (höchstens fünf). Berührt der Funke gefrorenen Frost, erlischt er.
- Nach jedem Treffer wandern die Frostfelder an neue Stellen und brauchen eine Sekunde zum Gefrieren.
- Frost **pulsiert**: Er ist 1,6 Sekunden gefroren und taut dann für 0,9 Sekunden auf. Getauter Frost ist blass und harmlos – im richtigen Moment kommt man hindurch, man ist also nie eingesperrt.

Eine Runde dauert 20–60 Sekunden: ideal für zwischendurch.

## Warum gut fürs Handy

- Einhändig spielbar, keine präzisen Gesten nötig
- Keine Texte, keine Menüs, sofortiger Neustart
- Minimale Grafiklast (ein Canvas, ein paar Farbverläufe), läuft auch auf alten Geräten flüssig
- Vibrations-Feedback bei Treffer und Spielende

## Stand

`index.html` ist ein spielbarer Prototyp ohne Abhängigkeiten. Datei auf dem Handy im Browser öffnen oder lokal ausliefern:

```
npx serve .
```

## Ausbau-Ideen

- Zweiter, innerer Ring, auf den man per Doppeltipp wechselt
- Tagesherausforderung mit festem Zufalls-Seed
- Töne (Knistern, das mit dem Tempo dichter wird)
- Verpackung als Android-App (Trusted Web Activity oder Capacitor)

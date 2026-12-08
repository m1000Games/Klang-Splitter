# 🔔 Klangsplitter – Die Chroniken der stillen Glocke

*Ein Pixel-Rollenspiel von **M1000 Games***

> Solange die Glocke Ewigklang über Moosbach schwingt, kann die Stille der Welt nichts anhaben.
> In diesem Jahr zerspringt sie.

**Klangsplitter** ist ein Story-RPG im Retro-Stil, das komplett im Browser läuft – ohne Installation, ohne Build-Schritt, ohne externe Assets. Grafik, Musik und Soundeffekte werden alle im Code erzeugt.

---

## 📖 Die Geschichte

Am Morgen vor dem Glockenfest zerspringt die Glocke von Moosbach. Die Welt verliert ihre Farben, die Musik verstummt, und Opa Tamo, der alte Kartograf, ist spurlos verschwunden. Zurück bleiben nur seine Karte mit fünf markierten Orten und das Gerücht von einem Mann im schwarzen Mantel mit einem Taktstock.

Als **Lio** ziehst du los, um die fünf **Klangsplitter** zurückzuholen. Unterwegs triffst du **Mara**, eine Bardin ohne Erinnerung an ihre Kindheit, und **Brix**, einen hundert Jahre alten Uhrwerk-Golem. Und du lernst **Vael** kennen, den Dirigenten, der der Welt die Stille bringen will. Seine Gründe sind trauriger, als man denkt.

## ✨ Das Besondere

**Die Welt heilt hörbar.** Am Anfang ist alles grau, und die Musik besteht nur aus einer einsamen Melodie. Mit jedem Klangsplitter kehren Farben zurück, und der Soundtrack bekommt eine neue Stimme dazu: Bass, Schlagzeug, Harmonien, Arpeggios. Bis am Ende das volle Chiptune-Orchester spielt.

## 🎮 Features

- **5 Kapitel** mit ca. 2,5–4 Stunden Spielzeit
- Gebiete: Dorf, Flüsterwald, Hafenstadt, Kristallmine, Wüste mit Oase und Tempel, schwebender Wolkenturm und die Stille Kathedrale
- **Rundenbasierte Kämpfe** mit einem Team aus drei Figuren, jede mit eigenen Fähigkeiten, Levelaufstieg und Ausrüstung, die man beim Schmied verbessert
- **6 Bosskämpfe**
- **Rätsel:** Klangsteine nachspielen, Steinblöcke auf Druckplatten schieben, Hebel in der richtigen Reihenfolge ziehen, Sphinx-Rätsel lösen, Windströme meistern
- **5 Nebenquests** und **8 versteckte Notenblätter**, für die es eine besondere Belohnung gibt
- **Prozedurale Chiptune-Musik** über die Web Audio API, mit eigenen Stücken für jedes Gebiet
- **3 lokale Speicherplätze** (localStorage), speichern geht jederzeit übers Menü
- **Tastatur- und Touch-Steuerung** (auf Mobilgeräten erscheint ein Steuerkreuz)

## 🕹️ Steuerung

| Aktion | Tastatur | Touch |
|---|---|---|
| Laufen | Pfeiltasten / WASD | Steuerkreuz |
| Bestätigen / Sprechen | Enter / Leertaste / Z | A |
| Zurück / Menü | Esc / X | B / MENÜ |

## 🚀 Starten

Einfach `index.html` im Browser öffnen. Das war's.

Optional über einen lokalen Server:

```bash
npx serve .
# oder
python3 -m http.server
```

## 🗂️ Projektstruktur

```
index.html        Hülle, Layout, UI-Styles, Touch-Steuerung
js/gfx.js         Pixelgrafik: Tiles, Figuren und Monster, im Code gezeichnet
js/audio.js       Chiptune-Engine und Song-Generator
js/data.js        Helden, Fähigkeiten, Gegenstände, Gegner
js/engine.js      Spielfeld, Dialoge, Menüs, Speichern
js/battle.js      Kampfsystem
js/world1–4.js    Karten, Figuren und Story der einzelnen Kapitel
```

Reines Vanilla-JavaScript: keine Frameworks, keine Abhängigkeiten. Die einzige externe Quelle sind zwei Pixel-Schriften von Google Fonts.

## 💾 Hinweis zu Spielständen

Spielstände werden im `localStorage` des Browsers gespeichert. Sie bleiben auf diesem Gerät und in diesem Browser. Wenn man die Browserdaten löscht, sind sie weg.

## 📖 Game Guide

[Open the Klangsplitter 100% Completion Guide Contains Spoilers](GUIDE.md)

---

<p align="center"><b>Ein Spiel von M1000 Games</b><br>Für einen guten Kollegen. Danke fürs Spielen! 🎶</p>

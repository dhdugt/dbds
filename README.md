# Das Bild, das spricht – Werkverweise

Dieses Repository enthält die Weiterleitungsseiten für alle Werkbetrachtungen des Buches **"Das Bild, das spricht"** von Der Hüter des ungesungenen Tons, mit Bildern von Annette Marti (artemarti.com).

## Wie es funktioniert

Jede HTML-Datei im Ordner `/werke/` leitet sofort auf die entsprechende Zielseite weiter. Die QR-Codes im Buch zeigen auf diese stabilen URLs. Wenn sich eine externe Ziel-URL ändert, wird nur die HTML-Datei hier aktualisiert – die QR-Codes im Buch bleiben unverändert gültig.

## Basis-URL

```
https://[GITHUB-USER].github.io/bild-das-spricht/werke/[slug]
```

## Alle Werke

| Slug | Werk | Kapitel |
|------|------|---------|
| rembrandt-heimkehr | Rembrandt, Die Rückkehr des verlorenen Sohnes | 4 |
| sesshu-winter | Sesshū Tōyō, Winterlandschaft | 4 |
| rublev-dreieinigkeit | Andrej Rublev, Dreifaltigkeitsikone | 4 |
| friedrich-moench | Caspar David Friedrich, Der Mönch am Meer | 4 |
| okeeffe-calla | Georgia O'Keeffe, Calla Lily | 4 |
| rothko-chapel | Mark Rothko, Rothko Chapel | 4 / 15 |
| rilke-panther | Rilke, Der Panther | 5 |
| libai-stille | Li Bai, In der Stille der Nacht | 5 |
| rumi-schilfrohr | Rumi, Mathnawi – Das Schilfrohr | 5 |
| laozi-daodejing | Laozi, Daodejing Kapitel 11 | 5 |
| basho-teich | Bashō, Alter Teich | 5 |
| dickinson-pain | Emily Dickinson, After great pain | 5 |
| pina-bausch-cafe-muller | Pina Bausch, Café Müller | 5b |
| bharatanatyam | Bharatanatyam | 5b |
| derwische-sema | Mevlevi-Derwische, Sema | 5b |
| tarkowski-stalker | Tarkowski, Stalker | 6 |
| ozu-tokyo | Ozu, Reise nach Tokyo | 6 |
| bergman-persona | Bergman, Persona | 6 |
| malick-tree | Malick, The Tree of Life | 6 |
| pantheon-rom | Pantheon, Rom | 6b |
| ryoanji-kyoto | Ryōan-ji, Kyoto | 6b |
| beethoven-op132 | Beethoven, Streichquartett op. 132 | 7 |
| raga-yaman | Raga Yaman | 7 |
| hildegard-bingen | Hildegard von Bingen | 7 |
| bach-kunst-fuge | Bach, Die Kunst der Fuge | 7 |
| cage-4-33 | John Cage, 4'33" | 7 |
| schubert-winterreise | Schubert, Winterreise | 7 |
| part-spiegel | Arvo Pärt, Spiegel im Spiegel | 7 |
| rembrandt-selbstportrait | Rembrandt, Selbstporträt 1669 | 9 / 13 |

## GitHub Pages aktivieren

1. Dieses Repository auf GitHub hochladen
2. Settings → Pages → Source: "Deploy from branch" → Branch: `main` → Folder: `/ (root)`
3. Nach ca. 2 Minuten ist die Seite unter `https://[USER].github.io/bild-das-spricht/` erreichbar

## Weiterleitung aktualisieren

Eine Datei in `/werke/` öffnen und die URL in dieser Zeile ändern:
```html
<meta http-equiv="refresh" content="0; url=NEUE-URL-HIER">
```
Commit und Push – fertig. Alle QR-Codes bleiben gültig.

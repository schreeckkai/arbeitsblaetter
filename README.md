# Arbeitsblätter Mathematik

Arbeitsblätter für die hessische gymnasiale Oberstufe, gegliedert nach dem KCGO 2024:
Halbjahr (E, Q1 bis Q4) und Themenfeld (z. B. Q3.2 Wahrscheinlichkeitsverteilungen).

Schüleradresse über GitHub Pages: **https://schreeckkai.github.io/arbeitsblaetter/**

## Struktur

```
E/            Einführungsphase (E.1 bis E.5)
Q1/           Analysis und Lineare Algebra
Q2/           Analytische Geometrie und Lineare Algebra
Q3/           Stochastik
  Q3.1/       Grundlegende Begriffe und Methoden der Stochastik
  Q3.2/       Wahrscheinlichkeitsverteilungen
  Q3.3/       Hypothesentests
Q4/           Weitere Themen (Funktionenscharen, Matrizen, Komplexe Zahlen)
```

In jedem Themenfeld-Ordner liegen Quelle (*.tex) und fertiges Blatt (*.pdf) zusammen.

## Blätter

| Blatt | Themenfeld | Inhalt |
| --- | --- | --- |
| [arbeitsblatt1_galton-brett.pdf](https://schreeckkai.github.io/arbeitsblaetter/Q3/Q3.2/arbeitsblatt1_galton-brett.pdf) | Q3.2 | Bernoulli-Ketten direkt am Galton-Brett |

## Ablauf für neue Blätter

1. LaTeX-Quelle in den passenden Themenfeld-Ordner committen (Dateiname = künftiger PDF-Name).
2. Die GitHub-Action *LaTeX-PDF bauen* kompiliert automatisch alle Quellen und committet die PDFs dazu.
3. Das Blatt ist sofort unter der Pages-Adresse erreichbar, die Startseite listet es auf.

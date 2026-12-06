# Wirtschaftlicher Wohlstand und CO₂- Ausstoss pro Kopf im Ländervergleich

Besteht ein Zusammenhang zwischen dem wirtschaftlichen Wohlstand eines Landes und und dem CO₂-Ausstoss pro Kopf?

## Team:

Am Projekt arbeiten
- Larissa Röthlisberger (roethlar@students.zhaw.ch)
- Jennica Frances Cortez (cortejen@students.zhaw.ch)
- Yasmin Keller (kelleya1@students.zhaw.ch)
- Vinny Morkkalil (morkkvin@students.zhaw.ch)

## Projektidee:

Wir untersuchen, ob reichere Länder pro Kopf mehr CO₂ ausstossen als ärmere. Dazu vergleichen wir das BIP pro Kopf mit dem CO₂-Ausstoss pro Kopf weltweit. Für auffällige Länder recherchieren wir mögliche Gründe.

## Beschreibung:
*Hintergrund und Relevanz*

Wirtschaftliches Wachstum geht meist mit höherem Energieverbrauch einher, der weltweit noch überwiegend auf fossilen Energieträgern beruht. Die Frage ist wichtig für die Klimapolitik, weil sie zeigt, ob Wohlstand und Klimaschutz ein Gegensatz sind oder ob sich beides verbinden lässt.

*Untersuchte Grössen*

- Wohlstand: Bruttoinlandprodukt (BIP) pro Kopf, inflations- und kaufkraftbereinigt (internationale $).
- CO₂-Ausstoss: **konsumbasierte** Emissionen in Tonnen CO₂ pro Kopf und Jahr (inklusive Emissionen in importierten Gütern, ohne exportierte).
- Vergleichsebene: Länder im Jahr 2023 (Querschnitt) und von 1990 bis 2024 (Zeitverlauf).

*Hypothese*

Je höher das BIP pro Kopf, desto höher ist im Durchschnitt der CO₂-Ausstoss pro Kopf. Einzelne Länder weichen davon ab, etwa durch einen hohen Anteil erneuerbarer oder nuklearer Energie, eine dienstleistungsorientierte Wirtschaft oder eine erdölbasierte Wirtschaft mit wenig Einwohnern.

## Struktur: 4 Schritte der Datenanalyse

Das Notebook folgt denselben 4 Schritten wie die Datenanalyse in Excel. Am Anfang steht die Fragestellung.

1. **Daten importieren**: CSV einlesen, sprechende Spaltennamen, Long-Format
2. **Daten explorieren**: jede Spalte einzeln untersuchen (Häufigkeiten, Statistik, Histogramm)
3. **Daten analysieren**: Aggregate entfernen, Pivot, Korrelation BIP–CO₂, Einkommensgruppen, Veränderung 2013–2023
4. **Darstellung und Plausibilisierung**: Streudiagramm, weitere Diagramme, Beobachtungen, Interpretation mit Quellen

## Dateien

- `dataframe_co2.ipynb`: Notebook mit der Analyse
- `co2-vsgdp.csv`: Rohdaten von [Our World in Data](https://ourworldindata.org/grapher/consumption-co2-per-capita-vs-gdppc)

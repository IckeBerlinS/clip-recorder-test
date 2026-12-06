# Clip-Recorder (Test)

Statische Testseite: kurze Videoclips nach Regie-Karten im Browser aufnehmen.

- Keine Server-Logik, kein Upload, keine Konten, keine Cookies. Netzwerkzugriffe sind per Content-Security-Policy gesperrt.
- Aufnahmen bleiben im Browser-Tab und verschwinden beim Schließen.
- Am Ende entsteht eine Text-Rückmeldung (nur Zeiten, Zähler, Gerätetyp), die man kopieren oder teilen kann.
- Am besten im normalen Browser öffnen (Safari auf dem iPhone, Chrome auf Android), nicht in der App-Ansicht von Messengern.
- Kurzes Interview (ca. 35 s, 3–4 Karten), Schalter Dienstleistung/Produkt und Lokal/Weit. Der Vorname bleibt auf der Seite und kommt nicht in die Rückmeldung.
- Signal zum Sprechstart: Ton (Web Audio, abschaltbar), grünes Blinken „Jetzt sprechen“, Vibration wo unterstützt. Die Töne liegen außerhalb der Aufnahme.

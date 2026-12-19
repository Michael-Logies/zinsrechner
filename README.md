# Zinsrechner — Zahlungsströme & Effektivzins

Eigenständiger Zinsrechner als eine HTML-Datei (offline, keine Abhängigkeiten):
Zahlungsströme erfassen oder die Jahresübersicht (.csv) des Lexware
Finanzmanagers direkt importieren (JJ-„Aktienentwicklung alle"), Effektivzins
nach drei Methoden (historische PAngV-1985-Vergleichskontomethode,
EG-Anhang II/AIBD tagesgenau, PAngV 2011/2026 amtlich nach Remark (C)),
Vergleichskonto, Endwert/Barwert, Zielzins-Löser, Verbraucherinformationsblatt
(EU-Muster), Laden/Speichern im .zzr-Format (CP1252, kompatibel zum
historischen Programm ZZR, 1999–2007).

Die Rechenregeln wurden am Verhalten des historischen Programms verifiziert
(Black-Box-Gegenproben unter Wine: Original-Export und Live-Messungen); der
Code ist vollständig neu geschrieben (keine Übernahme aus dem Original).
Das Datenformat .zzr ist für KI-Agenten dokumentiert: siehe
[ZZR-FORMAT.md](ZZR-FORMAT.md) — die Dokumentation ist auch in die
HTML-Datei selbst eingebettet (Abschnitt „ZZR-Datenformat“).

## Online verwenden

Die fertige Datei läuft direkt im Browser:

    https://michael-logies.github.io/zinsrechner/dist/zinsrechner.html

## Entstehung

KI-unterstützt entwickelt: Qwen Code (Agent) mit LLM GLM-5.3-Flash über den
z.ai-Fallback-Proxy, unter Richtung, Prüfung und Dokumentation von
Michael Logies. Prüfreferenzen: tests/ (Goldmaster-Datenpunkte).

## Build & Tests

    node webapp/build.js      # erzeugt dist/zinsrechner.html (Einzeldatei)
    node tests/test-core.js   # Goldmaster-Gegenproben + Identitätstests

## Rückmeldung und Fragen

Fragen zur Bedienung oder zu Berechnungen gehören in
[Discussions](https://github.com/Michael-Logies/zinsrechner/discussions),
Fehlerberichte als
[Issue](https://github.com/Michael-Logies/zinsrechner/issues) — kurz
beschreiben: was getan wurde, was erwartet wurde, was stattdessen
passierte. Beides wird best-effort betreut.

## Lizenz

Copyright (C) 2026 Michael Logies

Dieses Programm ist lizenziert unter der GNU Affero General Public License
v3 oder später (AGPL-3.0-or-later); siehe LICENSE.

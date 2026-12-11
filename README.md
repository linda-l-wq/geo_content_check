# GEO Content Check – Texte fit für KI-Suchmaschinen machen

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/linda-l-wq/geo_content_check/blob/main/GEO_Content_Check.ipynb)

Immer mehr Menschen suchen Informationen nicht mehr nur über klassische Links, sondern fragen direkt **ChatGPT, Perplexity oder Google AI Overviews**. Doch nach welchen Kriterien wählen KI-Systeme ihre Quellen aus?

Genau hier setzt der **GEO Content Check** an: Du fügst einen Artikel, Ratgeber oder Website-Text ein – und das Tool prüft Absatz für Absatz, wie verständlich, eindeutig, glaubwürdig und zitierfähig der Text für KI-Antworten ist. Dabei achtet es auch darauf, ob Dinge beim klaren Namen genannt werden (z. B. *Ahrefs*) oder ob vage Formulierungen wie *„das Tool“* oder *„diese Lösung“* unklar lassen, worum es geht. Am Ende bekommst du automatisch einen übersichtlichen **PDF-Report mit konkreten Verbesserungsvorschlägen** und einer fertig überarbeiteten Textversion.

---

## Was das Tool konkret macht

- **Ehrliche Einschätzung (GEO-Score):** Zeigt auf einer Skala von 0 bis 100, wie gut dein Text aktuell von KI-Systemen erfasst und zitiert werden kann.
- **Prüfung nach 7 klaren Kriterien:**
- Entitäten & Semantik:* Werden Tools, Marken, Begriffe und Bezüge beim Namen genannt statt vage umschrieben?
- Werden wichtige Fragen direkt zu Beginn klar beantwortet?
- *Konkrete Fakten:* Stehen im Text echte Zahlen und Details statt allgemeiner Aussagen?
- *Glaubwürdigkeit & Quellen:* Wirkt der Text fachlich fundiert und nachvollziehbar?
- Bleibt ein Absatz auch dann sinnvoll, wenn eine KI ihn einzeln herausgreift?
- Struktur:* Ist der Text gut gegliedert (z. B. durch Listen, Zwischenüberschriften und Antwort-Blöcke)?
- **Entitäten- & Semantik-Check:** Zeigt gezielt, welche Begriffe oder Entitäten im Text eindeutig sind, wo vage Platzhalter stecken und wie man sie präziser formuliert.
- **Konkrete Textvorschläge:** Für jede schwache Stelle zeigt der Report nicht nur, *was* hakt, sondern liefert direkt einen ausformulierten Gegenvorschlag.
- **Fertiger PDF-Report:** Alle Ergebnisse (inklusive Entitäten-Check), fehlende Textbausteine und eine komplett überarbeitete Version werden automatisch als PDF zum Herunterladen erstellt.

---

## So kannst du das Tool direkt ausprobieren (ohne Installation)

Das Projekt läuft komplett im Browser über **Google Colab** – du musst nichts auf deinem Computer installieren:

1. Klicke oben auf den Button **„Open in Colab“**.
2. Starte die Code-Zelle über den kleinen **Play-Button** oben links im Code-Feld (das richtet alles automatisch ein und öffnet das Formular).
3. Trage deinen eigenen **Gemini API-Key** in das obere Eingabefeld ein (einen kostenlosen Key kannst du dir bei [Google AI Studio](https://aistudio.google.com/) erstellen).
4. Füge deinen Text ein (optional auch eine gewünschte Suchanfrage) und klicke auf **„GEO-Audit starten & PDF herunterladen“**.
5. Tipp: Längere Texte in mehrere Teilanfragen unterteilen, da die KI bei langen Texten sonst leicht Details übersieht oder oberflächlich wird – in kleineren Portionen bleibt das Ergebnis genauer und leichter steuerbar.

---

## Hinweis zu API-Key & Datenschutz

Aus Sicherheits- und Datenschutzgründen ist im Code **kein persönlicher API-Key gespeichert**. Jede Person nutzt beim Testen ihren eigenen Key – so bleiben Kosten und eingegebene Texte immer unter der eigenen Kontrolle.

---

## Verwendete Technologien

Umgesetzt mit **Python**, **Google Colab**, dem **Google GenAI SDK**, **Pydantic** (für verlässliche, strukturierte Ausgaben), **WeasyPrint** (für die PDF-Erstellung) und **ipywidgets** (für die Benutzeroberfläche).

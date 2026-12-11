# geo_content_check
GEO-Audit am Text - Ist mein Text GEO-freundlich?
# 🚀 GEO Content Check – KI-gestützter Text-Auditor & PDF-Report-Generator

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/linda-l-wq/geo_content_check/blob/main/GEO_Content_Check.ipynb)

Ein interaktives Python-Tool für **Generative Engine Optimization (GEO)** und **Retrieval-Augmented Generation (RAG)**. Das Notebook analysiert Artikel, Ratgeber oder Landingpage-Texte Absatz für Absatz darauf, wie gut KI-Suchsysteme (z. B. Google AI Overviews, ChatGPT Search, Perplexity) die Inhalte extrahieren, verstehen und als Quelle zitieren können – und erstellt daraus automatisch einen strukturierten **PDF-Audit-Report**.

---

## ✨ Funktionen & Highlights

* **6-Punkte-GEO/RAG-Analyse:** Prüft Texte systematisch auf:
  1. *Direct-Answer-Snippets* (Inverted Pyramid)
  2. *Fakten- & Statistikdichte* statt vager Aussagen
  3. *Quellen- & Entitätsdichte (E-E-A-T)*
  4. *Chunk-Autonomie* für Vektor- und RAG-Systeme
  5. *Sachliche Autorität* statt werblicher Floskeln
  6. *Maschinenlesbare Struktur*
* **Deterministisches Datenmodell (Structured Output):** Nutzt **Pydantic** (`BaseModel`) mit dem offiziellen **`google-genai` SDK**, um verlässliche, typgeprüfte Analyseergebnisse inklusive Priorisierung (`HOCH`, `MITTEL`, `NIEDRIG`), konkreten Formulierungsvorschlägen und einer überarbeiteten Master-Version zu erzeugen.
* **Automatisierter PDF-Report:** Rendert die Ergebnisse über HTML/CSS und **WeasyPrint** als übersichtliches A4-PDF inklusive GEO-Score (`0–100`), Einzelstellen-Karten und fehlenden Content-Bausteinen.
* **Interaktive Colab-Oberfläche:** Einfache Bedienung über `ipywidgets` ohne lokale Installation.

---

## 🛠️ Tech-Stack

* **Python** & **Google Colab**
* **Google GenAI SDK** (`google-genai`)
* **Pydantic** (Structured JSON Output & Validierung)
* **WeasyPrint** & **Pango** (HTML/CSS-to-PDF-Rendering)
* **ipywidgets** (Interaktives Formular im Notebook)

---

## ▶️ Schnellstart in Google Colab

1. Klicke oben auf den Button **„Open in Colab“** (oder öffne `GEO_Content_Check.ipynb` und wähle *Open in Colab*).
2. Führe die Code-Zelle über den **Play-Button** aus (installiert automatisch alle benötigten Pakete und lädt das Eingabeformular).
3. Trage deinen eigenen **Gemini API-Key** in das Feld *Gemini API-Key* ein (kostenlos erhältlich über [Google AI Studio](https://aistudio.google.com/)) – oder hinterlege ihn in deinen eigenen Colab-Secrets unter dem Namen `GEMINI_API_KEY`.
4. Optional: Gib eine **Ziel-Suchanfrage** ein, füge deinen zu prüfenden Text ein und klicke auf **„GEO-Audit starten & PDF herunterladen“**.

---

## 🔒 Hinweis zu API-Key & Datenschutz

Aus Sicherheits- und Datenschutzgründen enthält dieses Repository **keinen fest hinterlegten API-Key**. Jeder Nutzer verwendet beim Ausführen seinen eigenen Gemini API-Key, sodass API-Kontingente und verarbeitete Textinhalte vollständig unter der eigenen Kontrolle bleiben.

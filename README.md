[README.md](https://github.com/user-attachments/files/26839559/README.md)
# DigiVaardig+ · ROC van Amsterdam

Interactief leerplatform voor het mbo-keuzedeel **Digitale Vaardigheden Gevorderd** (K0023, niveau 3/4).

## Wat zit erin?

- **20 lessen**: 16 examengerichte + 4 bonuslessen over AI & toekomstvaardigheden
- **Volledig oefenexamen** (60 min) met automatische timer
- **Interactieve quizzen**, checklists, drag-and-drop uploads, zelfbeoordeling
- **Smartboard-modus** voor klassikaal gebruik (grotere tekst, minimale UI)
- **Google Classroom integratie** — inleveren via Classroom-knoppen per opdracht
- **Geen SCORM nodig** — werkt als standalone website
- **ROC van Amsterdam huisstijl**

## Hosting op GitHub Pages (3 stappen)

### Stap 1 — Maak een GitHub-repository
1. Ga naar [github.com](https://github.com) en log in (of maak gratis account)
2. Klik op **"New repository"** (groene knop)
3. Naam: `digivaardig` (of een naam naar keuze)
4. Kies **Public**
5. Klik **"Create repository"**

### Stap 2 — Upload het bestand
1. Klik op **"uploading an existing file"**
2. Sleep `index.html` naar het upload-vak
3. Klik **"Commit changes"**

### Stap 3 — Activeer GitHub Pages
1. Ga naar **Settings** (tandwiel rechtsboven)
2. Scroll naar **Pages** (linkermenu)
3. Bij **Source** kies: **Deploy from a branch**
4. Bij **Branch** kies: **main**, map: **/ (root)**
5. Klik **Save**
6. Na 1-2 minuten staat je site live op: `https://JOUW-GEBRUIKERSNAAM.github.io/digivaardig/`

## Gebruik met Google Classroom

1. Kopieer de GitHub Pages URL
2. Open Google Classroom → je cursus → **Lesmateriaal**
3. Klik **+ Maken** → **Opdracht** of **Materiaal**
4. Plak de URL als link
5. Maak per les (of per blok) een aparte **Opdracht** van het type "Bijlage bestand" voor inleveringen

### Aanbevolen Classroom-opbouw

```
Onderwerp: "Digivaardig+ Keuzedeel"
├── 📎 Link: DigiVaardig+ platform (GitHub Pages URL)
├── 📄 PDF: Studentenboekje (bijlage)
│
├── Opdracht: "Inleveren Blok 1 — Basis (les 1-8)"
│   └── Type: bestandsupload (.docx, .xlsx, .pptx, .pdf)
│
├── Opdracht: "Inleveren Blok 2 — Word & Excel (les 9-14)"
│   └── Type: bestandsupload
│
├── Opdracht: "Inleveren Blok 2 — PowerPoint (les 15-16)"
│   └── Type: bestandsupload
│
└── Opdracht: "Inleveren Bonus — AI opdrachten (les 17-20)"
    └── Type: bestandsupload (optioneel)
```

## Smartboard-modus

Klik op de **Smartboard**-knop rechtsboven in het platform. Dit:
- Vergroot alle tekst naar 18px+
- Verbergt de sidebar (meer schermruimte)
- Maakt knoppen en quizzen groter
- Ideaal voor projectie op smartboard/beamer

Klik nogmaals om terug te gaan naar normale modus.

## Voortgang

Studentvoortgang wordt opgeslagen in **localStorage** van de browser. Dit betekent:
- Voortgang blijft bewaard bij sluiten en opnieuw openen (zelfde browser)
- Voortgang is **niet** overdraagbaar tussen apparaten
- Bij het wissen van browserdata gaat de voortgang verloren

## Bestanden

| Bestand | Doel |
|---|---|
| `index.html` | Het complete platform (alles in 1 bestand) |
| `README.md` | Dit bestand |

## Aanvullende materialen (apart beschikbaar)

- **digivaardig-opdrachtenboekje.pdf** — printbaar werkboekje voor studenten (67 pagina's)
- **digivaardig-docentenhandleiding.pdf** — lestips, planning, antwoordmodellen (37 pagina's)

## Auteur

**Sergio Saman, MEd.** · ROC van Amsterdam

---
Keuzedeel K0023 · Digitale Vaardigheden Gevorderd · mbo niveau 3/4

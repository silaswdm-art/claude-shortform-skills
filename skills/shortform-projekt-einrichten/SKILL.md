---
name: shortform-projekt-einrichten
description: Richtet neben einem bestehenden Claude-Code-Schnittprojekt (z. B. YouTube Long-form) ein eigenes Projekt für TikTok- und Instagram-Videos im Hochformat ein (Ordner, Pipeline, Ton, Profil), prüft zuerst die Referenz-Videos und sagt ehrlich, was sich automatisieren lässt. Nutzen bei "TikTok-Projekt einrichten", "Ordner für Shortform anlegen", "schau dir die Referenzen an", "Story-Format übernehmen".
---

# Shortform-Projekt einrichten

Du richtest ein **zweites Schnittsystem** ein, nur für TikTok und Instagram Reels (Hochformat, 9:16). Vorbild ist ein bestehendes Claude-Code-Projekt des Users (das **Mutterprojekt**).

- **Mutterprojekt:** Pfad beim User erfragen. Dort `CLAUDE.md`, `presets/`, `scripts/` und `assets/` lesen, bevor du etwas anlegst.
- **Neues Projekt:** neben dem Mutterprojekt, z. B. `Claude-Shortform-Editor/`. Den Namen vorher mit dem User abstimmen.

Antworte in der Sprache des Users, in einfacher Sprache. Fachbegriffe erklärst du kurz.

## Typische Formate

1. **Interaktive Story-Serie:** kurze Folgen mit KI-Bildern, Erzählstimme, Hook in den ersten 2 Sekunden und einer Entscheidung am Ende, über die die Community in den Kommentaren abstimmt. Die Mehrheit bestimmt die nächste Folge.
   - Von viralen Vorbildern werden **nur Aufbau, Tempo und Mechanik** übernommen. Fremde Figuren, Texte, Bilder, Namen und Branding sind tabu.
   - Die schwierigen Stellen sind fast immer **gleichbleibende Figuren über alle Bilder** (Referenzbild nutzen) und **Bewegung im Bild** (Bild-zu-Video). Jeder Auftrag an einen bezahlten Generator kostet Credits, deshalb vorher fragen.
2. **Gefilmtes Material plus generierte Stimme:** z. B. ASMR-artige Clips, in denen niemand spricht und eine generierte Stimme erzählt.

**Anderer Stil als Long-form:** keine aufwendigen Animationen. Wichtig sind echtes Bild, Ton, Stimme, Captions, Hook und Tempo.

## Schritt 1: Ordner anlegen

```
Claude-Shortform-Editor/
  CLAUDE.md                  neu geschrieben (siehe Schritt 4), nicht kopiert
  Inputs/
    00_Referenzen/           Referenz-Videos und Links
    01_<Name>/               Rohmaterial pro Video, Dateien nummeriert
  projects/                  ein Job pro Video
  outputs/
    01_<Name>/               01_Video.mp4, 02_Texte.txt (Captions, angepinnter Kommentar, Hashtags, KI-Hinweis in EINER Datei)
  assets/
    Sound & Music/           Sounds und Musik, jeweils mit LIZENZEN.md
    Stimmen/                 erzeugte Sprachaufnahmen plus Lizenz-Hinweise
  presets/                   profil.json, captions, sound.json, qc.md, fonts/
  scripts/                   Pipeline (siehe Schritt 2)
  setup/                     Einrichtungs-Stand
```

**Jedes Video bekommt eine laufende Nummer**, die überall gleich ist (Inputs, projects, outputs). Danach `git init` und erster Commit. Mediendateien kommen in `.gitignore`.

## Schritt 2: Übernehmen und Weglassen

**Kopieren (nur mit Okay des Users):** die Pipeline-Scripts des Mutterprojekts für Transkription, Schnitt, Captions, Musik, Sound und Export, dazu die Presets für Captions, Sound, Farbe und Schriften. Für das Format nur das Hochformat-Preset behalten.

**Große Asset-Ordner verknüpfen statt kopieren:** Sound-Bibliotheken und Tools (z. B. FFmpeg) als Symlink (`ln -s`) ins Mutterprojekt legen und in `.gitignore` eintragen. Musik-Lizenzen für TikTok/Instagram einzeln prüfen.

**Alarm bei kaputter Verknüpfung (Pflicht):** Wird das Mutterprojekt verschoben, zeigen die Links ins Leere. Das darf nie still passieren:
- ein Script `scripts/links_pruefen.py`, das jeden Link mit einer Probe-Datei prüft und mit Exit 1 abbricht, wenn etwas fehlt;
- ein SessionStart-Hook in `.claude/settings.json`, der es aufruft, damit Claude es sofort meldet;
- der Export bricht ab, solange eine Verknüpfung kaputt ist.

**Weglassen:** Long-form-Spezialitäten wie Szenen-Templates, Thumbnail-Generator, Grafik-Planung und Branding-Animationen.

**Prüfen, nicht blind kopieren:** Export-Scripts, die Grafik-Szenen oder Long-form-Ausgaben erwarten, so anpassen, dass sie ohne diese laufen und genau die Dateien aus Schritt 1 ablegen.

## Schritt 3: Referenzen ansehen und ehrlich bewerten (vor jedem Bauen)

Der User legt Referenz-Videos in `Inputs/00_Referenzen/` ab. Bei Links nichts herunterladen, ohne zu fragen. Erlaubt die Plattform keinen Download, macht der User eine Bildschirmaufnahme.

**Pro Referenz:**
- **Daten:** `ffprobe` für Länge, Auflösung und Bildrate.
- **Kontaktbogen:** alle 1 bis 2 s ein Frame, ansehen.
- **Ton:** Pegelverlauf, Sprache ja/nein, Musik ja/nein.
- **Text:** Transkript, falls gesprochen wird.

Daraus beschreibst du den Aufbau Sekunde für Sekunde: Hook, Schnitt-Takt (Schnitte pro 10 s), Caption-Stil, Musik und Sounds, Länge, Ende (Loop, Frage, CTA).

**Dann eine Tabelle:** Was kann Claude komplett automatisch? Was nur mit Hilfe? Was muss der User selbst machen?

| Teil | Story-Format | Gefilmt + Stimme |
|---|---|---|
| Idee / Text | Claude entwirft, User gibt frei | Claude entwirft Sprechtext, User gibt frei |
| Bild | KI-Bilder mit Referenzbild, evtl. Bild-zu-Video | User filmt |
| Stimme | generierte Erzählstimme | generierte Stimme |
| Schnitt, Captions, Musik, Sounds | Claude | Claude |
| Upload, Logins | User | User |

Füll sie mit dem, was du an den Referenzen wirklich siehst. Nichts versprechen, was du nicht ausprobiert hast.

## Schritt 4: Fragen, dann `presets/profil.json` und `CLAUDE.md`

Frag nur, was sich nicht aus dem Mutterprojekt ableiten lässt, höchstens 4 Fragen auf einmal:

- **Konto:** neuer Account oder bestehender? Eine Nische pro Account?
- **Länge und Monetarisierung:** aktuelle Regeln der Plattform recherchieren und zeigen, nicht aus dem Gedächtnis.
- **Stimme:** welches Werkzeug? Die Lizenz muss kommerzielle Nutzung abdecken. Logins und API-Schlüssel trägt der User selbst ein.
- **KI-Kennzeichnung:** Plattformen verlangen ein Label bei realistisch wirkenden KI-Stimmen oder -Bildern. Immer setzen.

Danach die neue `CLAUDE.md`, kurz: Pipeline, Formate, Ordner, harte Regeln (Originale nie löschen, Ton wird gemessen statt gehört, Snapshots ansehen, Lizenzen, KI-Kennzeichnung) und Zusammenarbeit.

## Schritt 5: Probelauf

Mit einem echten Clip einmal komplett durchlaufen: Schnitt, Captions, Musik, Sounds, Export, Texte. Ergebnis und offene Punkte ehrlich melden. Danach `setup/` auf „fertig“ setzen und committen.

## Grenzen, die von Anfang an gelten

- **Nichts Geschütztes kopieren:** kein Reupload, keine fremden Clips oder Texte. Ein Format nachbauen ist okay. Plattformen bezahlen keine „unoriginellen“ Inhalte.
- **Zahlen und Versprechen** (Verdienst, Follower) nur, wenn sie echt sind.
- **Fremde Skills** vor der Installation lesen: Sie laufen mit deinen Rechten.
- **Ton:** Claude kann nicht hören. Pegel werden gemessen, das Urteil trifft der User.

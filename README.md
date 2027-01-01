# Lernspiele

Kleine Lernspiele für Grundschule und Unterstufe. Sie laufen im Browser, ohne Anmeldung, ohne Build-Schritt und ohne externe Server.

**Spielen:** https://timosachsenberg.github.io/Lernspiele/

## Spiele

| Spiel | Klasse | Fach | Inhalt |
|---|---|---|---|
| [Ohne Bremse](spiele/ohne-bremse/) | 3 | Mathe | Kopfrechnen im Zahlenraum bis 100 (Plus und Minus, Einmaleins, Geteilt) und bis 1000 (Plus und Minus, Ergänzen, Mal und Geteilt mit Zehnern, Verdoppeln und Halbieren, Runden). Der Zug hat keine Bremse; wer richtig rechnet, stellt die Weiche auf den richtigen Tunnel. Bei der falschen Weiche gibt es einen von zwölf Unfällen, vom Heuhaufen bis zum UFO. |
| [Vokabel-Jagd](spiele/vokabel-jagd/) | 5 | Englisch | Englisch-Vokabeln (Gymnasium, 1. Lernjahr) mit Karteikarten, Quiz, Hören, Sprechen (Aussprache-Check per Mikrofon), Paare finden, Buchstabieren und Wortliste. Sterne und Tier-Sticker als Belohnung; der Fortschritt bleibt im Browser des Geräts gespeichert. |
| [Just Add Water!](https://timosachsenberg.github.io/click-o-mat/?game=english&from=lernspiele) | 5 | Englisch | Point-and-Click-Abenteuer in einfachem Englisch (Gymnasium, 1. Lernjahr), fünf Kapitel, mit deutscher Übersetzung auf Knopfdruck. Kit und ein winziger Elefant, der kein Wasser mehr abbekommen darf. Liegt im Repo [click-o-mat](https://github.com/timosachsenberg/click-o-mat). |

## Aufbau

```
index.html                 Auswahlseite
spiele/<name>/index.html   ein Spiel pro Ordner, eigenständige HTML-Datei
spiele/<name>/vorschau.png Vorschaubild für die Auswahlseite (16:9)
fonts/                     selbst gehostete Schriften (SIL OFL 1.1)
```

Jedes Spiel ist eine einzelne HTML-Datei mit eingebettetem CSS und JavaScript. Ausnahme: „Just Add Water!“ liegt in einem eigenen Repo mit eigener Seite, hier ist nur sein Vorschaubild (`vorschau.jpg`). Der Zusatz `from=lernspiele` im Link sorgt dafür, dass „All Games“ im Spiel auf diese Seite zurückführt. Die Seiten laden nichts von fremden Servern; die Schriften liegen im Repo, damit keine Daten an Dritte gehen.

Datenschutz in der Vokabel-Jagd:

- **Vorlesen** nutzt nur Stimmen, die auf dem Gerät laufen (`SpeechSynthesisVoice.localService`). Online-Stimmen wie die „Google“-Stimmen in Chrome schicken den Text an den Hersteller und werden nur nach Tippen auf „Online-Stimme verwenden“ genutzt, wenn keine lokale englische Stimme da ist.
- **„Sprich mit!“** versucht zuerst die Erkennung auf dem Gerät (`processLocally`, Chrome ab 139, ggf. nach einmaligem Laden eines Sprachpakets). Geht das nicht, erkennt der Browser Sprache nur über einen Online-Dienst seines Herstellers (Google, Microsoft, Apple). Das passiert erst nach ausdrücklicher Zustimmung, die bis zum Neuladen der Seite gilt. Firefox unterstützt den Modus nicht.
- Sterne und Lernstand liegen im `localStorage` des Browsers und werden nicht übertragen.

„Just Add Water!“ speichert Spielstände und Einstellungen im `localStorage`, „Ohne Bremse“ speichert nichts im Browser.

Impressum und Datenschutzhinweise: [`datenschutz.html`](datenschutz.html).

## Neues Spiel hinzufügen

1. Ordner `spiele/<name>/` anlegen, Spiel als `index.html` hineinlegen.
2. Schriften über `../../fonts/fonts.css` einbinden und einen Link `../../` zurück zur Auswahl setzen.
3. Ein Vorschaubild `vorschau.png` (16:9, etwa 960 × 540) ablegen.
4. In `index.html` den Kartenblock (`<li class="game">`) kopieren und anpassen.
5. Die Tabelle oben ergänzen.

## Lokal testen

```
python3 -m http.server
```

Dann http://localhost:8000 öffnen.

## Lizenzen

Die Schriften Bungee, Nunito und Baloo 2 stehen unter der SIL Open Font License 1.1 (siehe `fonts/LICENSE-*.txt`).

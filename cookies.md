# Cookies

Zur Konfiguration einer [CMP](./cmp) werden nachfolgend alle **Daten aufgelistet**, die die Rätsel im Browser ablegen.
Es gibt 4 Kategorien: Notwendig, Präferenzen, Statistiken und Marketing.
Die Rätsel nutzen **ausschließlich notwendige** Einträge und Einträge für **Präferenzen**.

> [!INFO]
> Zum Einsatz kommen HTTP Cookies, HTML Local Storage, Session Storage, IndexedDB und der Zwischenspeicher der App. Zusammengefasst werden sie in diesem Abschnitt als *Cookies* bezeichnet.

Eine CMP-Lösung erfasst in der Regel nur HTTP Cookies und den HTML Local Storage.
Session Storage, IndexedDB und der Zwischenspeicher bleiben davon unberührt. Sie sind hier dennoch vollständig aufgeführt, da sie für eine Datenschutzerklärung relevant sind.

---

## Namensschema

Einträge werden nach folgendem Muster benannt: `[product identifier]-[bereich]-[name]`.
Ein Präferenz-Eintrag für die Darstellung der Zahlen unter Sudoku lautet `sdk-pref-handwritten`.

Die Product Identifier lauten wie folgt:

| Produkt | Identifier |
|---|---|
| Worteck | `wrdl` |
| Sudoku | `sdk` |
| Wortwabe | `wrtwb` |
| Kreuzworträtsel | `xwrt` |
| Kinonym | `knnym` |
| Wortknoten | `wrtkntn` |

Als Bereich kommen `user`, `pref`, `storage` und `wrapup` vor.
Einige Einträge weichen vom Muster ab: `[product identifier]-token`, `[product identifier]-rank-shown`, `[product identifier]-record-shown` und `[product identifier]-visits-shown` tragen keinen Bereich, `login-handover` und `share-handover` auch keinen Product Identifier.

---

## Notwendige Einträge

Notwendige Einträge sind Voraussetzung für den Betrieb der Rätsel.
Werden sie unterdrückt oder gelöscht, gehen Spielstände und Statistiken der Nutzer:innen verloren, wodurch die **Spiele nicht nutzbar** sind.

Die Spalte *Gilt für* nennt die Rätsel, in denen ein Eintrag vorkommt, und die Bedingung, unter der er entsteht.

| Eintrag | Beschreibung | Typ | Gilt für | Ablauf | Bei Löschung |
|---|---|---|---|---|---|
| `[product identifier]-user-stats` | Speichert die Statistiken der Nutzer:innen | HTML Local Storage | Alle | Persistent, bleibt auch nach dem Abmelden | Alle Statistiken gehen verloren |
| `[product identifier]-user-games` | Speichert die Eingaben der Nutzer:innen zu den täglichen Rätseln | HTML Local Storage | Alle | Persistent, bleibt auch nach dem Abmelden | Alle Spielstände gehen verloren |
| `[product identifier]-storage-uploaded` | Vermerkt den Stand der zuletzt übertragenen Daten, damit unveränderte Daten nicht erneut gesendet werden | HTML Local Storage | Alle, mit Anmeldung | Persistent | Die nächste Synchronisation überträgt alle Daten erneut |
| `[product identifier]-storage-imported` | Vermerkt, dass die lokalen Daten gerade aus dem Konto übernommen wurden | HTML Local Storage | Alle, mit Anmeldung | Einmalig, wird direkt nach dem Lesen entfernt | Ohne Folge |
| `[product identifier]-storage-version` | Vermerkt, welchen Bearbeitungsstand des Spielstands im Konto das Gerät zuletzt erhalten hat, damit eine nachträgliche Korrektur im Konto nicht von älteren Daten des Geräts überschrieben wird | HTML Local Storage | Alle, mit Anmeldung | Persistent, wird beim Abmelden entfernt | Wurde der Spielstand im Konto nachträglich korrigiert, gelten beim nächsten Start dessen Statistiken |
| `[product identifier]-streak-decay-anchored` | Vermerkt, dass der Verfall der Serie auf diesem Gerät bereits berücksichtigt wurde | HTML Local Storage | Worteck, mit Verfall der Serie | Persistent | Die Serie kann fälschlich verfallen |
| `[product identifier]-token` | Speichert die Anmeldung beim integrierten Anmelde-Interface | HTTP Cookie | Alle, mit Anmeldung | 400 Tage ab dem letzten Besuch (Safari: 7 Tage), wird beim Abmelden entfernt | Nutzer:innen werden abgemeldet |
| Name aus der SSO-Konfiguration | Speichert das Token einer externen Anmeldung. Der Eintrag wird gelesen und beim Abmelden entfernt, jedoch nicht von den Rätseln gesetzt | HTTP Cookie | Alle, mit externer Anmeldung | Wird extern bestimmt | Nutzer:innen werden abgemeldet |
| `[product identifier]-token` | Sichert den Rahmen der externen Anmeldung ab. Der Eintrag trägt denselben Namen wie das Cookie, erfüllt aber eine andere Aufgabe | HTML Session Storage | Alle, mit externer Anmeldung | Bis zum Schließen des Tabs | Die Anmeldung beginnt von vorn |
| `login-handover` | Vermerkt die Adresse der einbettenden Seite, die mit `login=event` die Anmeldung übernimmt, damit das auch nach einem Seitenwechsel gilt | HTML Session Storage | Alle, eingebettet mit `login=event` | Bis zum Schließen des Tabs | Nach einem Seitenwechsel öffnet die Publikation wieder ihre eigene Anmeldung |
| `share-handover` | Vermerkt die Adresse der einbettenden Seite, die mit `share=event` das Teilen übernimmt, damit das auch nach einem Seitenwechsel gilt | HTML Session Storage | Alle, eingebettet mit `share=event` | Bis zum Schließen des Tabs | Nach einem Seitenwechsel teilt oder kopiert die Publikation wieder selbst |

---

## Präferenzen

Unter Präferenzen fallen Einstellungen, die für den **Betrieb** eines Rätsels **nicht notwendig** sind.
Präferierte Einstellungen können von Nutzer:innen dauerhaft gespeichert werden, wenn sie ihre **Zustimmung zur Speicherung** dieser Einträge zulassen.

Ebenfalls unter Präferenzen fallen Einträge, die den zuletzt angezeigten Stand einer Statistik festhalten. Sie dienen allein der Animation und lassen sich ohne Datenverlust entfernen.

| Eintrag | Beschreibung | Typ | Gilt für | Ablauf | Bei Löschung |
|---|---|---|---|---|---|
| `[product identifier]-pref-contrast` | Speichert die Einstellung für einen stärkeren Kontrast der Farben | HTML Local Storage | Worteck | Persistent | Der Kontrast fällt auf die Voreinstellung zurück |
| `[product identifier]-pref-hardmode` | Speichert die Einstellung, ob Nutzer:innen bevorzugt im schwierigen Modus rätseln | HTML Local Storage | Worteck | Persistent | Der schwierige Modus ist wieder abgeschaltet |
| `[product identifier]-pref-handwritten` | Speichert die Einstellung, ob Zahlen in Schreibschrift dargestellt werden | HTML Local Storage | Sudoku | Persistent | Die Schreibschrift fällt auf die Voreinstellung zurück |
| `[product identifier]-pref-helpmode` | Speichert die Einstellung, ob die Tastatur bereits verbrauchte Ziffern kennzeichnet | HTML Local Storage | Sudoku | Persistent | Die Kennzeichnung fällt auf die Voreinstellung zurück |
| `[product identifier]-pref-wordlistsort` | Speichert die gewählte Sortierung der Wortliste | HTML Local Storage | Wortwabe | Persistent | Die Sortierung fällt auf die Voreinstellung zurück |
| `[product identifier]-pref-streak-decay-info` | Vermerkt, dass der Hinweis zum Verfall der Serie gesehen wurde | HTML Local Storage | Worteck, mit Verfall der Serie | Persistent | Der Hinweis erscheint erneut |
| `[product identifier]-rank-shown` | Speichert den zuletzt angezeigten Stand der Serie | HTML Local Storage | Worteck | Persistent | Die Animation läuft einmalig falsch |
| `[product identifier]-record-shown` | Speichert die zuletzt angezeigte längste Serie, um einen neuen Rekord zu erkennen | HTML Local Storage | Worteck | Persistent | Ein neuer Rekord wird einmalig nicht hervorgehoben |
| `[product identifier]-stats-shown-local`, `[product identifier]-stats-shown-cloud` | Speichert die zuletzt angezeigten Werte der Statistik, getrennt nach lokalem Spielstand und Spielstand im Konto | HTML Local Storage | Alle | Persistent | Die Animation läuft einmalig falsch |
| `[product identifier]-wrapup-opened` | Vermerkt das Jahr, dessen Jahresrückblick auf diesem Gerät zuletzt geöffnet wurde | HTML Local Storage | Alle, mit Jahresrückblick | Persistent | Der Hinweis auf den Jahresrückblick erscheint erneut |
| `[product identifier]-wrapup-hint-dismissed` | Vermerkt das Jahr, in dem der Hinweis auf ein Konto für den Jahresrückblick geschlossen wurde | HTML Local Storage | Alle, mit Jahresrückblick | Persistent | Der Hinweis erscheint erneut |
| `[product identifier]-visits-shown` | Speichert die zuletzt angezeigte Zahl der Kinobesuche | HTML Local Storage | Kinonym | Persistent | Die Animation läuft einmalig falsch |

---

## IndexedDB

Die täglichen Rätsel werden im **Browser des Clients** abgelegt, um **schneller und offline** zur Verfügung zu stehen.
Die Speicherung der Rätsel ist ebenfalls **notwendig**.

Der Name der Datenbank entspricht dem Product Identifier, der Objektspeicher darin trägt den Namen `puzzles`.
In den Entwicklertools des Browsers erscheint diese Kombination als `[product identifier]#puzzles`.

Gespeichert werden alle Rätsel der zukünftigen und vergangenen Tage gemäß der Anzahl an Tagen, die das Archiv für Nutzer:innen zugänglich ist.
Rätsel außerhalb dieses Zeitraums werden beim Aufruf automatisch entfernt, beim Einspielen einer neuen Version wird der Objektspeicher geleert.
Die Datenbank entsteht nur in der Produktions- und in der Stage-Umgebung.

Wird die Datenbank gelöscht, lädt das Rätsel die Daten beim nächsten Aufruf erneut.

---

## Zwischenspeicher der App

Die Rätsel werden als **progressive Web-App** ausgeliefert und legen dafür einen Zwischenspeicher an.
Er enthält die Dateien der App sowie bereits geladene Seiten, Bilder und Antworten der Schnittstelle.

| Eintrag | Inhalt |
|---|---|
| `[product identifier]-precache-v2-[revision]` | Dateien der App |
| `[product identifier]-runtime-[revision]` | Zur Laufzeit geladene Dateien |
| `[product identifier]-pages` | Aufgerufene Seiten |
| `[product identifier]-images` | Geladene Bilder |
| `[product identifier]-api` | Antworten der Schnittstelle, darunter Rätseldaten |
| `[product identifier]-mirror` | Kopie der notwendigen Einträge und der Präferenzen aus dem HTML Local Storage, nur bei eingebetteten Rätseln |

Der Bestandteil `[revision]` wechselt mit jeder Version der App.
Nicht mehr benötigte Zwischenspeicher werden beim Einspielen einer neuen Version automatisch entfernt.

### Kopie des Local Storage

Ist ein Rätsel in eine Seite einer anderen Domain eingebettet (z. B. `raetsel.zeitung.de` in `www.zeitung.de`), hält Safari den HTML Local Storage nur bis zum Beenden des Browsers, solange „Cross-Site-Tracking verhindern“ aktiv ist. Das ist die Voreinstellung in Safari unter macOS und in allen Browsern unter iOS.
Damit Spielstände, Statistiken und Einstellungen trotzdem erhalten bleiben, legen eingebettete Rätsel alle Einträge mit dem Präfix `[product identifier]-` zusätzlich im Zwischenspeicher `[product identifier]-mirror` ab.
Ist der HTML Local Storage beim nächsten Aufruf leer, wird er daraus wiederhergestellt.

Die Kopie enthält dieselben Daten wie die notwendigen Einträge und die Präferenzen oben, sie wird nicht an einen Server übertragen.
Außerhalb eines Iframes entsteht sie nicht. Wird sie gelöscht, gehen die Daten nur dann verloren, wenn auch der HTML Local Storage bereits leer ist.

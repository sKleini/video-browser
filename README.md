# Video-Browser

Browser für Android (ab Android 10), der Videos auf Webseiten erkennt und
aufs Handy lädt. Mit Favoriten, Tabs und Werbeblocker. Kopiergeschützte
Videos lädt er nicht.

Hier liegt immer nur die aktuelle Fassung. Die App lädt sie für ihr
Selbst-Update von `video-browser.apk` und fragt vorher
`video-browser-version.txt` ab.

**Herunterladen:** [video-browser.apk](https://github.com/sKleini/video-browser/raw/main/video-browser.apk)

Alle Rechte vorbehalten. Die verwendeten freien Bausteine und ihre Lizenzen
stehen in der App unter Einstellungen › Lizenzen.

Dieses Repo wird bei jedem Release automatisch neu aufgesetzt; bitte
nichts von Hand ändern.

## Welche Daten die App überträgt

Die App hat keinen eigenen Server. Es gibt keine Werbung, keine Nutzungsstatistik und keine
Absturzberichte – der Entwickler bekommt keine Daten.

**Was das Gerät verlässt:**

| Gegenstelle | Was | Wann |
|---|---|---|
| Die geöffneten Webseiten und alle Server, die sie einbinden | wie bei jedem Browser: die Anfrage selbst (IP-Adresse, Zeitpunkt, technische Angaben), Cookies dieser Seite und alles, was man dort eingibt | beim Surfen; einzelne Adressen ruft die App ein zweites Mal ab, um Videos zu erkennen |
| Dieselben Webseiten und ihre Videoserver | die Anfrage und die Cookies der Seite und des Videoservers | bei *Gründlich suchen* und beim Laden eines Videos |
| Der gewählte Suchdienst (voreingestellt DuckDuckGo) | der Suchbegriff | wenn die Eingabe in der Adresszeile keine Adresse ist |
| GitHub | nur die Anfrage selbst (IP-Adresse, Zeitpunkt, technische Angaben) | beim Start der App und bei *Einstellungen → Nach Update suchen*, um nach einer neuen Fassung zu sehen; beim Laden der neuen Fassung |

Seiten ohne `https://` überträgt die App wie jeder Browser unverschlüsselt; die Adresszeile zeigt dann
ein offenes Schloss.

**Auf dem Gerät** liegen Favoriten, Verlauf, offene Tabs, die Liste der Downloads, Cookies und
Seitendaten. Für yt-dlp schreibt die App die nötigen Cookies in eine Datei in ihrem eigenen Speicher und
löscht sie, sobald yt-dlp fertig ist. Die Android-Sicherung ist abgeschaltet. Geladene Videos liegen in
der Mediathek, wo sie auch andere Apps mit Zugriff auf Medien sehen, oder im selbst gewählten Ordner. Ist
die FFmpeg-Erweiterung installiert, übergibt die App ihr Bild und Ton zum Zusammenfügen; auch das bleibt
auf dem Gerät.

### Speicherdauer und Löschung

- **Verlauf:** höchstens 2000 Seiten; löschen auf der Startseite, unter *Menü → Verlauf* oder in den Einstellungen.
- **Cookies und Seitendaten:** bis zum Löschen unter *Einstellungen → Cookies löschen*.
- **Auf Wunsch beim Beenden:** alles, was unter *Einstellungen → Beim Aufräumen leeren* gewählt ist, mit dem Knopf
  *Beenden* oder nach der Frage beim Verlassen mit *Zurück*.
- **Alles Übrige** bis zum Löschen in der App oder zur Deinstallation. Geladene Videos bleiben auch
  danach in der Mediathek.

### Hinweis

Privates Hobbyprojekt für den eigenen Gebrauch. Dieses Repo dient nur dem Selbst-Update der App.
Kein Angebot an Dritte, kein Support, keine Gewährleistung; Nutzung auf eigene Gefahr. Haftung ist
ausgeschlossen, soweit gesetzlich zulässig.

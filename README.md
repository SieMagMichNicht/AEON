# AEON

Deine Notizen als räumliches Wissensnetz. Importiere Text oder Markdown, verbinde zwei Gedanken und fliege durch das Netz rund um ein in Echtzeit gerendertes Schwarzes Loch.

**[Windows herunterladen](https://github.com/SieMagMichNicht/AEON/releases/download/v1.1.0/AEON-Windows-x64.msi)　·　[Mac herunterladen](https://github.com/SieMagMichNicht/AEON/releases/download/v1.1.0/AEON-macOS-Apple-Silicon.zip)**

Kostenlose Version 1.1.0 · Deutsch · Kein AEON-Konto erforderlich

![AEON mit 256 Testknoten, auf macOS in Metal gerendert](AEON.png)

## Installation

| System | Download | Erste Schritte |
| --- | --- | --- |
| Windows x64 mit Direct3D 11 | [Installer · MSI](https://github.com/SieMagMichNicht/AEON/releases/download/v1.1.0/AEON-Windows-x64.msi) | Installer öffnen, danach **AEON Public** im Startmenü wählen. |
| Windows x64 ohne Installation | [ZIP](https://github.com/SieMagMichNicht/AEON/releases/download/v1.1.0/AEON-Windows-x64.zip) | Komplett entpacken und **AEON-Singularity.exe** im entpackten Ordner starten. |
| macOS 13 oder neuer mit Apple Silicon | [ZIP](https://github.com/SieMagMichNicht/AEON/releases/download/v1.1.0/AEON-macOS-Apple-Silicon.zip) | Entpacken und **AEON Public.app** in den Ordner Programme ziehen. Intel-Macs werden nicht unterstützt. |

Windows kann vor dem unsignierten Download warnen. Die Mac-App ist lokal signiert und nicht von Apple notarisiert. macOS kann den Start blockieren. [SHA-256-Prüfsummen](https://github.com/SieMagMichNicht/AEON/releases/download/v1.1.0/SHA256SUMS.txt) · [Alle Versionen](https://github.com/SieMagMichNicht/AEON/releases)

## Dein erstes Netz

1. Starte mit zwei eigenen Notizen. Unter Windows öffnet **Strg+N** den Editor und **Strg+O** den Import. Auf dem Mac findest du **Neue Notiz** und **Notizen importieren** im Fenster.
2. Wähle eine Notiz, dann **Verknüpfen** und den zweiten Knoten.
3. Ziehe zum Drehen, scrolle zum Zoomen und klicke einen Lichtpunkt an. **R** setzt die Kamera zurück.

Das Bild zeigt Testdaten. Dein Notizbuch startet leer. Klicke auf eine Verbindung, um entlang der leuchtenden Linie zum nächsten Knoten zu fliegen. Hilfe und Updates findest du unter Windows mit **F1** und auf dem Mac im Menü **…**.

## Automatische KI-Notizen

Einmal aktivieren, danach verknüpft Ask AEON Fragen und Antworten automatisch mit deinen Notizen.

- **Windows** · Unter **… → KI-Notizen** einschalten. Mit **Strg+J** Ask AEON öffnen und Quellen suchen. Verknüpft werden zitierte Notizen oder der erste Treffer.
- **Mac** · Notiz öffnen und in **Ask AEON** den Schalter **Fragen und Antworten automatisch lokal verknüpfen** aktivieren. Die ausgewählte Notiz wird zur Quelle.

Standardmäßig ist die Funktion aus. Nach dem Einschalten werden Fragen als Titel und Antworten als Inhalt gespeichert. Keine Geheimnisse eingeben. Die Option gilt nur innerhalb von Ask AEON. Externe Chats werden nicht mitgelesen.

## Deine Daten

Das Notizbuch und lokale Sicherungen sind verschlüsselt und an dein Benutzerprofil gebunden. Die Suche läuft lokal. **JSON-Exporte enthalten deine Texte und Quellpfade im Klartext.** Bewahre sie geschützt auf und sichere wichtige Notizen vor Updates oder einem Gerätewechsel.

Ask AEON ist optional. Bei einer Anfrage gehen die Frage und die ausgewählten Auszüge an den gewählten Dienst. Ollama läuft lokal. Für OpenAI oder Claude brauchst du einen eigenen API-Schlüssel und es können Kosten entstehen. Die App übernimmt keine Chats automatisch.

## Updates und Feedback

Neue Versionen findest du unter [Releases](https://github.com/SieMagMichNicht/AEON/releases). Updates installierst du manuell. Vor dem Wechsel von 0.2.0 empfiehlt sich ein JSON-Export. Die Mac-Version wurde auf einem virtuellen Mac mit Apple Silicon getestet. Die Bildrate hängt vom Gerät und der Auflösung ab. [Fehler melden](https://github.com/SieMagMichNicht/AEON/issues/new) · Bitte nenne Betriebssystem, Grafikchip und Schritte zum Nachstellen. GitHub Issues sind öffentlich. Teile dort keine privaten Notizen, Exporte oder Schlüssel.

AEON ist proprietär. Du darfst diese Version kostenlos herunterladen, installieren und nutzen. Die Lizenzen der eingebundenen Komponenten stehen in THIRD_PARTY.md im jeweiligen Paket. GitHubs automatisch erzeugte „Source code“-Archive enthalten nur die Dateien dieser Downloadseite. Der Quellcode der App bleibt privat.

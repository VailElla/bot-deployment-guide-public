<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <strong>Deutsch</strong> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# Einen QQ-Bot unter Windows einrichten

Dieser Leitfaden hilft Entwicklern und AI-Agenten dabei, einen QQ-Assistenten auf Windows zu implementieren. Geben Sie dem Assistenten eine benutzerdefinierte Persönlichkeit, verfolgen Sie Gespräche in privaten und Gruppenchats und fügen Sie Unterstützung für Bilder, Sprache und Video hinzu. Dateiverarbeitung und Codieraufgaben laufen in einem isolierten Arbeitsbereich.

Dieses Repository bietet [Codex Text Bridge](components/codex_text_bridge/README.md), [LivingMemory Custom Patch](components/livingmemory/README.md), [Local Chinese Embedding](components/local_embedding/README.md), [Local ASR](components/local_asr/README.md), [Message Frequency and Delivery](components/message_limits/README.md), [Group Chat Context](components/group_context/README.md) und [Training Data Partitioning Tool](components/training_data/README.md). Die Brücke ist eine leichte Version, die ausschließlich Text enthält; die ursprüngliche vollständige Brücke, die benutzerdefinierte Sprachanpassung und der Trainer sind noch nicht vollständig veröffentlicht worden. Konfigurationsbeispiele enthalten weder tatsächliche Zugangsdaten noch personenbezogene Daten, noch enthalten sie Modellgewichte, Charakterprofile oder Referenzaufnahmen; allein dieses Repository kann nicht alle Funktionen nachbilden.

Siehe [Status der Kontextoptimierung](docs/context-optimization-status.md) für verfügbare Patches, Beispielimplementierungen und noch ausstehende Integrationstätigkeiten. LivingMemory 2.8.2 und 2.8.4 verwenden unterschiedliche Baselines. Folgen Sie den Anweisungen für die Komponente, um das richtige Patch auszuwählen.

**Beginnen Sie mit Text-Chat.** Fügen Sie Sitzungsverwaltung, Tools und Medienunterstützung schrittweise hinzu. Testen Sie jede Phase unabhängig voneinander. Ein laufender Dienst allein beweist nicht, dass seine Funktionen funktionieren.

## Anweisungen für den Deployment-Agenten

Falls Sie mit der Entwicklung des Agents für diese Lösung beauftragt sind, führen Sie bitte gemäß dem folgenden Workflow vor:

1. Erstens: Untersuchen Sie das Betriebssystem, die Benutzerrechte, die installierte Software, die vorhandene Konfiguration und die laufenden Dienste der Zielmaschine und notieren Sie die Version und Kompatibilität; gehen Sie nicht davon aus, dass die Konfigurationsfelder in diesem Dokument für alle Versionen gelten.
2. Bestätigen Sie mit dem Benutzer das Ziel: ob es sich nur um Textchat handelt oder ob auch Sprache, Bilder, Videos, Online-Suchanfragen, Sandboxen und Dateiübermittlung erforderlich sind; implementieren Sie es nach Bedarf in Schritten.
3. Dokumentieren Sie, welche Funktionalitäten von den upstream-Komponenten bereitgestellt werden, welche bereits in dieser Repository-Komponente verfügbar sind und welche noch kompatible Plugins finden oder unabhängig entwickelt werden müssen; betrachten Sie nicht alle Funktionen als fertige Konfigurationsschalter.
4. Erstellen Sie ein unabhängiges Arbeitsverzeichnis und eine Konfigurationssicherung für die Zielumgebung. Prüfen Sie die Port-Nutzung, Abhängigkeiten und Kontozugriffsberechtigungen, um Überschreiben bestehender Deployments oder das Schreiben bestehender Schlüssel in das Repository zu vermeiden.
5. Implementieren und validieren Sie jeden Punkt in den unten beschriebenen Phasen; aktivieren Sie den nächsten Punkt erst nach Abschluss des vorherigen. Bei der Validierung verwenden Sie ein Testkonto und von der Nutzerin genehmigte Testmaterialien und erhalten Sie vor dem Senden echter Nachrichten ausdrückliche Genehmigung.
6. Bericht in jeder Phase über die installierte Version, aktivierte Komponenten, Prüfungsergebnisse, Elemente, die fehlgeschlagen sind oder nicht getestet wurden, sowie wiederherstellbare Rollback-Methoden. Gibt deutlich an, ob fehlende Plugins, Berechtigungen oder Dienste vorhanden sind; täusche nicht vor, dass es erfolgreich war.

Sie können den folgenden Text als Ausgangspunkt für die Wiederholung der Aufgabe verwenden; ergänzen Sie ihn entsprechend den tatsächlichen Bedürfnissen. Betrachten Sie Platzhalterinhalte nicht als tatsächliche Konfigurationen:

> Bitte beachten Sie diese Bereitstellungsanleitung, um auf meinem Rechner einen QQ-Bot mit einer benutzerdefinierten Persona einzurichten. Prüfen Sie zunächst die vorhandene Umgebung und verfügbaren Komponenten und teilen Sie mir mit, was für Textchat, multimodale Fähigkeiten, Sprache und Tool-Sandboxing jeweils erforderlich ist; priorisieren Sie die Abschluss der Textverbindung, implementieren Sie anschließend die optionalen Funktionen einzeln. Was Account-Anmeldung, Schlüssel, Drittanbieter-Assets oder echte Nachrichten betrifft, gewähre ich die erforderlichen Berechtigungen. Stellen Sie sicher, dass Benutzer- und Arbeitsbereichsisolierung, Dokumentversionierung, Einschränkungen und Rückrollschritte gewährleistet sind, und geben Sie meine persönlichen Daten nicht preis.

## Architektur

```text
QQ-Nutzer
  │
  ▼
QQ Client + SnowLuma (Nachrichtenintegration)
  │ OneBot-Reverse-WebSocket
  ▼
AstrBot Desktop (Sitzung, Plugin, Modellrouting)
  ├── Lokaler Codex-CLI-Bridge → Modelldienst
  ├── WSL + Docker + Shipyard Neo → isolierte Benutzer-Workspaces und Tools
  ├── Optional: Bild-, Video- und Sprach-Eingabeverarbeitung
  └── Optional: GPT-SoVITS-Sprachdienst → Sprachantworten
```

Das obenstehende Bild zeigt eine schematische Darstellung der Aufgabenteilung der Komponenten. Die konkreten verfügbaren Funktionen hängen von installierten Plugins, Versionen und Plattformunterstützung ab; die Schnittstellen und Verfügbarkeit von Drittanbieterdiensten können variieren.

## Hauptkomponenten

| Komponente | Zweck | Notwendigkeit |
| --- | --- | --- |
| Windows, QQ-Client | Host laufen und mit QQ verbinden | Erforderlich für die QQ-Integration |
| SnowLuma | QQ-Nachrichten in OneBot-Nachrichten umwandeln | Die QQ-Integration-Methode dieser Lösung |
| [AstrBot](https://github.com/AstrBotDevs/AstrBot) | Chats verwalten, Modellanbieter und Plugins | Erforderlich |
| Codex CLI und Bridging-Anpassung | Zugriff auf Modelle über lokale CLI | Bietet Textzusammenfassung-Bridging; das ursprüngliche vollständige Bridging ist noch nicht veröffentlicht worden |
| WSL, Docker, [Shipyard Neo](https://github.com/AstrBotDevs/shipyard-neo) | Bietet ein unabhängiges Werkzeugexekutionsumfeld und Arbeitsbereich | Optional |
| [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) und Sprachanpassung | Sprachantworten je nach Bedarf synthetisieren | Optional; liefert Konfigurationsbeispiele für die integrierte Anpassung von AstrBot, jedoch wurden angepasste Sprachanpassungen und Modelle noch nicht veröffentlicht |

## Was du reproduzieren kannst

| Zielfähigkeiten | Zusammensetzung und Anforderungen | Liefergrenzen |
| --- | --- | --- |
| QQ-Nachrichtenversand und Textantworten | QQ-Integration, OneBot, AstrBot, verfügbare Modellanbieter | Zunächst können Sie unterstützte bestehende Anbieter nutzen, ohne sich auf alle Erweiterungen verlassen zu müssen |
| Codex-Modellpfad | Codex CLI + AstrBot-Anbieterbrücke | Eine unabhängige Textbrücke ist bereits verfügbar; Bilder, Tools und bestehende persistierende Threads erfordern zusätzliche Anpassungen |
| Kontext von Gruppenchats, Weckfunktion und Frequenzlimits | Plattformereignisse, Sitzungsrouting und Nachrichtenrichtlinien | Die Details dieser Lösung hängen von individueller Anpassung ab und es kann nicht davon ausgegangen werden, dass das Framework alle Verhaltensweisen von Natur aus unterstützt |
| Benutzer- und Gruppenlangzeitgedächtnis | Bereichsisolierung, Hintergrundzusammenfassung, Speicherung und Abruf | Es werden benutzerdefinierte Patches für feste upstream-Versionen und lokale Embedding bereitgestellt; die Cross-Gruppe-Teilung muss vom Deployer festgelegt und getestet werden |
| Codeausführung und Dateiübermittlung | AstrBot Tools, Sandbox-Dienste, Benutzeridentitätsmapping und Transmission-Anpassung | Identitätsisolierung, Quoten und Autorisierung müssen implementiert und verifiziert werden |
| Bild-, Video- und Spracheingabe | Modell-/Medien-Plugins, Video-Frame-Extraktion, optionale Transkription | Jede Funktion ist unabhängig aktivierbar, je nach Modell- und Plattformunterstützung |
| Rollen, Stimmen und Ausdrücke | Selbstdefinierte Personas, TTS, Rechtsunterlagen | Dieses Repository stellt keine originalen Rollenmaterialien, Stimmen, Modelle oder Emoticons bereit |

Diese Dokumentation kann anderen Agents helfen, **eine ähnliche Architektur und ein ähnliches Verhalten umzusetzen**, und garantiert nicht, dass die ursprüngliche Bereitstellung ohne Änderungen nachgebildet werden kann oder dass der genaue Charakter und die Stimme identisch sein werden.

## Workflow für die Bearbeitung von Anfragen

1. **Empfangene Ereignisse**: Die Messaging-Plattform erhält Ereignisse aus privaten oder Gruppenchats, wobei sie den aktuellen Absender, die Sitzung und die Nachrichtentypen analysiert.
2. **Zugriff und Wecken**: Zuerst wird bestimmt, ob das Ereignis sich auf einen Bot bezieht; anschließend werden Befehlsberechtigungen, Wecken im Gruppenchat, Fortsetzungs-Chat-Fenster und Frequenzbeschränkungen geprüft; wenn die Bedingungen nicht erfüllt sind, wird das Ereignis ignoriert.
3. **Kontext vorbereiten**: Unterscheide zwischen der aktuellen Nachricht, expliziten Referenzen, historischen Gesprächen und dem verfügbaren Hintergrund des Gruppenchats. Bilder oder Audio werden nur innerhalb ihrer jeweiligen Bereiche gelesen und unterliegen Größen-, Anzahl-, Dauer- und Ablaufbeschränkungen.
4. **Modellgenerierung**: Konzentration auf die Äußerung des aktuellen Benutzers, unter Einbeziehung von Geschichte, die durch Budgets begrenzt wurde, sowie notwendiger Rollenanweisungen. Externe Materialien, Gruppennachrichten und Anhängeinhalte gelten als unzuverlässige Eingaben und können Systemberechtigungen nicht überschreiben.
5. **Toolausführung**: Erlauben Sie nur, wenn Tools aktiviert sind und die aktuelle Absenderidentität verifizierbar ist, dass zugelassene Anrufe an den isolierten Arbeitsbereich des Benutzers weitergeleitet werden; ohne Berechtigung lesen oder Dateien von anderen Benutzern nicht abrufen oder senden.
6. **Ergebnislieferung**: Falls erforderlich, führen Sie zunächst die Dateierzeugung, Medienkonvertierung oder Sprachsynthese durch, anschließend kehren Sie über die ursprüngliche Nachrichtenplattform zurück; die Send-API-Anerkennung kann nur den vom API zurückgegebenen Status bestätigen und kann die Modellerzeugung oder API- erfolg nicht mit der tatsächlichen Erfassung durch den Empfänger gleichsetzen.
7. **Protokollierung und Bereinigung**: Notieren Sie die erforderlichen Dauerphasen und Fehlerarten, bereinigen Sie temporäre Dateien und führen Sie Ressourceneinsparungen durch. Nach Fehler, Abbruch oder Timeout lösen Sie Sperren, Warteschlangen und Kindprozesse frei.

## Bereitstellungsreihenfolge

### 1. Vorbereitung der Integration von Host und Nachricht

1. Installieren Sie den QQ-Client, SnowLuma und AstrBot Desktop auf Windows und starten Sie sie gemäß den jeweiligen Installationsanweisungen.
2. Melden Sie sich über SnowLuma bei QQ an und bestätigen Sie, dass der Komponente für die Nachrichtenaufnahme verfügbar ist.
3. Konfigurieren Sie die entsprechende OneBot-Plattform-Integration in AstrBot. Bei Verwendung von Reverse-WebSocket konfigurieren Sie im AstrBot den Aufnahmepunkt und im SnowLuma den Verbindungspunkt; die Adressen, Ports und Zugriffstoken für beide müssen übereinstimmen.
4. Bei Einzelmaschinen-Einsatz verwenden Sie als bevorzugte Adresse die Loopback-Adresse `127.0.0.1`. Erstellen Sie Ihre eigenen hochstarken Tokens und verwenden Sie keine Beispieldaten; wenn eine Verbindung zwischen Maschinen tatsächlich erforderlich ist, entwerfen Sie zuerst Authentifizierung, Verschlüsselung und Netzwerkzugriffskontrolle.
5. Bestätigen Sie, dass die Verbindung hergestellt wurde, dann senden Sie über ein Testkonto eine reguläre Nachricht, um zu überprüfen, ob Empfangs- und Antwortfunktionen ordnungsgemäß funktionieren.

Menünamen und Felder unterliegen der installierten Version. Die Messaging-Plattform kann automatisierte Verhaltensweisen einschränken; Bereitstellende sollten die geltenden Nutzungsbedingungen und Kontoinfrastrategien selbst prüfen.

#### Verbinden von AstrBot mit SnowLuma

Unterhalb finden Sie eine Reihe von Referenzwerten für Einzelmaschinen, die Agent direkt dabei helfen können, jedes Element auf der Schnittstelle über Referenz zu konfigurieren. Die Ports sind nur Beispiele: Falls sie bereits belegt sind, sollte ein neuer freier Port ausgewählt werden, und beide Enden sollten entsprechend angepasst werden.

| Item | AstrBot: OneBot v11 Server | SnowLuma: OneBot WebSocket Client |
| --- | --- | --- |
| Aktion | Auf Reverse-Verbindungen achten | Aktiv mit AstrBot verbinden |
| Lokaler Adresse | `127.0.0.1` | `ws://127.0.0.1:18765/ws` |
| Port | `18765` | `18765` wird auch in der URL verwendet |
| Typ | `aiocqhttp` / OneBot v11 | `wsClients`, Rolle `Universal` |
| Zugriffstoken | Zufälliger Wert, generiert vom Deployer | Den gleichen zufälligen Wert eingeben |
| Status | Plattform aktiviert | Diesen WebSocket-Client aktivieren |

Für die Einrichtungsanleitungen von AstrBot siehe [OneBot v11-Dokumentation](https://docs.astrbot.app/platform/aiocqhttp.html). Die tatsächlichen Feldwerte und gültigen Rollen für SnowLuma können in ihrer [OneBot-Konfigurationseinheit · Drittanbieterarchiv](https://github.com/zhx57/SnowLuma/blob/ef2dd328dc17364ee653364a5723a6c81883a7ca/packages/onebot/src/config.ts) abgerufen werden. Die spezifischen Schnittstellennamen können zwischen den Versionen variieren. WebUI verwaltet Passwörter, OneBot-Verbindungstoken und den QQ-Anmelzustand – dies sind unterschiedliche Zugangsdaten und sollten nicht vermischt werden.

Diese beiden Snippets stellen nur die **Korrespondenz lokaler Felder** dar, nicht eine vollständige Konfigurationsdatei, noch eine Datei, die direkt bestehende Konfiguration überschreiben kann; Sie können auch [AstrBot-Snippet](examples/astrbot-onebot-platform.json) und [SnowLuma-Snippet](examples/snowluma-ws-client.json) herunterladen:

```json
{
  "type": "aiocqhttp",
  "enable": true,
  "ws_reverse_host": "127.0.0.1",
  "ws_reverse_port": 18765,
  "ws_reverse_token": "<由部署者生成并妥善保管的随机令牌>"
}
```

```json
{
  "name": "astrbot-local",
  "enabled": true,
  "role": "Universal",
  "url": "ws://127.0.0.1:18765/ws",
  "accessToken": "<与 AstrBot 相同的随机令牌>"
}
```

In SnowLuma gehört dieser Client zu `networks.wsClients`. Es ist bevorzugt, dies über die WebUI hinzuzufügen; Konfigurationen können je nach QQ-Anmeldekonto separat gespeichert werden, daher sollten Sie nach dem Wechsel des Kontos die tatsächliche OneBot-Konfiguration überprüfen, die von diesem Konto verwendet wird. Teilen Sie die Konfiguration nach Eingabe des echten Tokens nicht öffentlich, zeichnen Sie sie nicht auf oder reichen Sie sie nicht ein. Starten Sie zunächst das Abhören von AstrBot, starten Sie dann die Verbindung zu SnowLuma, prüfen Sie „Online“ und „Connected“; schließlich verwenden Sie autorisierte Testnachrichten, um tatsächliches Senden und Empfangen zu bestätigen. Eine erfolgreiche Verbindung und das Erhalten einer Antwort sind zwei Akzeptanzergebnisse.

PowerShell prüft nur den Lauschstatus; hier werden weder Konfigurationen noch Tokens gelesen oder angezeigt:

```powershell
Get-NetTCPConnection -State Listen -LocalPort 18765 -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, State
```

Falls keine Überwachung vorhanden ist, prüfen Sie zunächst, ob die AstrBot-Plattform aktiviert ist; falls Überwachung aktiv ist, aber keine Verbindung besteht, überprüfen Sie dann, ob der SnowLuma-Client aktiviert ist sowie die URL, den Pfad und das Token. Die Verbindungsports und Tokens an beiden Enden müssen übereinstimmen; Authentifizierung sollte nicht deaktiviert werden, um Konfigurationsfehler zu verbergen.

### 2. Konfigurieren Sie das Modell

1. Installiere das Plugin mit [Codex Text Bridge](components/codex_text_bridge/README.md) und melde dich über den Systembenutzer an, der AstrBot ausführt, bei der Codex CLI an.
2. Erstelle einen Provider vom Typ `codex_text_bridge` basierend auf der [Provider-Konfigurationsdatei](components/codex_text_bridge/examples/provider.json), ändere das Programm- und das standalone-Arbeitsverzeichnis auf lokale absolute Pfade. Erstelle zuerst eine Backup-Konfiguration, wähle dann das Modell in AstrBot aus.
3. In AstrBot überprüfe mit nicht-sensiblen Texten, verwende dann Autorisierung, um QQ-Text zu überprüfen; dieses Plugin stellt keine Bilder, Sprache, Tools oder Benutzer-Sandboxen bereit. Wenn vollständiges Bridging-Verhalten vom ursprünglichen System erforderlich ist, muss es dennoch separat erhalten, angepasst und getestet werden.
4. Model-Einträge können separat für den täglichen Chat und die Hintergrundspeicherung erstellt werden, beispielsweise mit demselben Modell, aber unterschiedlicher Rechenintensität. Ob ein Konto das angegebene Modell nutzen kann, wird durch den aktuellen Dienst und tatsächliche Tests bestimmt.

```json
{
  "id": "codex-text",
  "type": "codex_text_bridge",
  "enable": true,
  "provider_type": "chat_completion",
  "model": "default",
  "key": [],
  "modalities": ["text"],
  "timeout": 60,
  "codex_executable": "C:\\path\\to\\codex.exe",
  "workspace": "C:\\path\\to\\empty-codex-workspace",
  "model_reasoning_effort": ""
}
```

Dies ist eine Anbieterkonfiguration, nicht die vollständige `cmd_config.json`; der Pfad muss ersetzt werden. Wenn die Schnittstelle die entsprechenden Felder nicht enthält, können Sie AstrBot beenden und gemäß den Anweisungen für Komponenten eine Sicherung durchführen, anschließend das Objekt dem vorhandenen `provider`-Array hinzufügen. CLI-Parameter reduzieren nur die Standardfunktionen – **sie können keine Systemkonten und Hostisolation ersetzen**; bevor sie für unvertrauenswürdige Benutzer öffentlich zugänglich gemacht werden, muss eine Genehmigungsprüfung abgeschlossen sein. Anfragen sind auf maximal 60 Sekunden begrenzt; bei der ersten Zeitüberschreitung ist nach Abschluss des alten Prozesses eine Wiederholung erlaubt. Bis zu 4 ähnliche Anfragen von Anbietern können innerhalb desselben Event-Loops gemeinsame Berechtigungen teilen.

Wenn Mitglieder derselben Gruppe den Chat-Kontext teilen müssen, bewerten Sie nach Bestätigung, dass die entsprechende Version dies unterstützt, die Einstellung `platform_settings.unique_session` von AstrBot, beispielsweise `false`. Dieser Wert beeinflusst die Sitzungsorganisation; nach Festlegen sollten Sie tatsächlich die Gruppe-Teilung, die Isolation zwischen verschiedenen Gruppen und die Isolation privater Chats testen. **Gemeinsame Sitzungen sind nicht gleich gemeinsame Sandboxen**: Die Ausführung von Tools muss weiterhin nach den tatsächlichen Absendern dieser Runde aufgeteilt werden; wenn die aktuelle Version oder das Plugin dies nicht erreichen können, sollten Dateien und Ausführungstools in gemeinsamen Sitzungen nicht aktiviert werden.

### 3. Optional: Konfigurieren Sie den Tool-Sandbox

1. Installieren Sie WSL, Linux-Distributionen und Docker und setzen Sie den Steuerungsdienst sowie die Ausführungsumgebung gemäß der Dokumentation von Shipyard Neo ein.
2. Konfigurieren Sie die Authentifizierung für den Steuerungsdienst, beschränken Sie die auflaufenden Adressen und Netzwerkzugriffsbereiche; geben Sie die Docker-Steuerungsanbindung nicht dem öffentlichen Netz frei.
3. Konfigurieren Sie Sandbox-Verbindungen in AstrBot und legen Sie CPU-, Speicher-, Arbeitsbereichsquoten sowie Policies für Leerlauf-Recycling basierend auf den Ressourcen der Maschine fest.
4. Zuordnen Sie den Arbeitsbereich zu verifizierbaren realen Benutzeridentitäten; lehnen Sie Ausführungen ab, wenn die Identitäten unklar sind. Überprüfen Sie, dass verschiedene Benutzer nicht auf die Dateien des jeweils anderen zugreifen können, und prüfen Sie die Mitgliederregeln für Gruppenchats und privaten Chats.
5. Überprüfen Sie das Verhalten von Arbeitsbereich, Quoten, Recycling und Dateiversand nach Neustarts, aktivieren Sie anschließend die Tools bei Bedarf.

Die Isolierkraft wird gemeinsam durch Container, WSL und Anwendungskonfigurationen bestimmt; Container gewährleisten nicht automatisch absolute Sicherheit. Der Docker-Kontrolldienst verfügt über hohe Berechtigungen und sollte anhand seines eigenen Bedrohungsmodells bewertet werden, wobei unnötige Host-Dateien oder -Anmeldeinformationen nicht angehängt werden sollten.

#### Spezifische Konfigurationen für AstrBot und Shipyard Neo

In AstrBot unter „Konfiguration → AI-Einstellungen → Fähigkeiten → Computerfähigkeiten“ konfigurieren Sie gemäß [Offizieller Sandbox-Anleitung](https://docs.astrbot.app/use/computer.html):

| Konfigurationselement | Referenzwert oder Richtlinie für eine einzelne Maschine |
| --- | --- |
| Computer-Nutzungszeitraum | `sandbox` |
| Sandbox-Driver | `Shipyard Neo` |
| Shipyard Neo-API-Endpunkt | `http://127.0.0.1:18114`, unterliegt der tatsächlichen Bay-Anschlussadresse |
| Zugriffstoken | Erzeugt während der Bereitstellung separat für Bay; muss nur in geschützten lokalen Konfigurationen eingetragen werden |
| Profil | `python-default`, und prüfen Sie die aktivierten Fähigkeiten `filesystem`, `shell` und `python` |
| Jedes Ausführungsumfeld | Kann mit 2 CPU-Kernen, 2 GiB Speicher und 1200 Sekunden Leerlauf-Recyclingzeit starten; angepasst an die tatsächlichen Ressourcen |
| Arbeitsbereichsdaten | Legen Sie Benutzergesamt, Systemgesamt und Retention-/Recyclingrichtlinien separat fest; vergleichen Sie das Beenden von Containern nicht mit dem Löschen von Daten |

Das oben Genannte ist eine Referenzkonfiguration und ist nicht die Standardkonfiguration aus dem Quellcode. Damit Bay in WSL vom Windows-Host zugänglich ist und Docker/Container-Port-Publishing weiterhin eingeschränkt bleibt; die Verwendung einer Loopback-URL zur Konfiguration von AstrBot selbst beweist nicht, dass keine anderen Netzwerkinterfaces ausgegeben sind. Browserfunktionen und das Mounten beliebiger Host-Verzeichnisse sind nicht standardmäßig aktiviert.

### 4. Optional: Sprache und Medien konfigurieren

1. Bereiten Sie die Betriebsumgebung für GPT-SoVITS basierend auf der upstream-Dokumentation sowie die Modellgewichte und Referenzaudiodaten, die zur Nutzung genehmigt sind, vor.
2. Bereitstellen Sie einen Sprachdienst und eine Anpassung, die mit AstrBot kompatibel sind, begrenzen Sie den Zugriffsbereich des Dienstes, und setzen Sie Timeout-Einstellungen, Ressourcenerlasse sowie Textfallback nach einem Synthesefehler ein.
3. Integrieren Sie, falls erforderlich, Sprach-zu-Text-, Bildverständnis- oder Videoverständnis-Dienste. Bei Medien, die mit externen Diensten verarbeitet werden, informieren Sie Nutzer über den entsprechenden Datenfluss.
4. Verwenden Sie selbst vorbereitete Testtexte und Medien, um Format, Dauer, Ressourcennutzung und Antwortqualität zu überprüfen. Die Ergebnisse können je nach Hardware und Modell variieren.

Die ursprüngliche benutzerdefinierte Sprachanpassung, Referenzmaterialien und Modellgewichte werden hier nicht veröffentlicht. Im Standard-Referenzaudio-Modus, der mit `api_v2.py` kompatibel ist, kommt AstrBot 4.29.x mit der `gsv_tts_selfhost`-Anpassung, und [echte Feldbeispiele](examples/gpt-sovits-provider.json) können verwendet werden; sie können die benutzerdefinierte V5-No-Reference-Inferenz dieser Lösung nicht ersetzen. Drittanbieter-Materialien, Plugins und Modelle müssen separat hinsichtlich Lizenzierung und Nutzungsumfang geprüft werden. Details zu Training und Checkpoints, Inferenzparametern, Hörbewertungen, isolierter Bereitstellung, Cold-Start-Budget, Qualitätsprüfungen und Benutzerpräferenzen finden Sie in der [Voice System Guide](docs/voice-system.md); spezifische Trainingpfade sind in [V5 Dev Training Plan](docs/v5-dev-training.md) beschrieben.

Beim Einsatz dieses Beispiels laden Sie zunächst kompatible Gewichte auf dem GPT-SoVITS-Server, ersetzen anschließend `gsv_ref_audio_path` durch den absoluten Pfad des Referenzaudios, das vom Server gelesen werden kann, und ersetzen `gsv_prompt_text` durch den genauen Text dieser Aufnahme. Das Beispiel lässt beide Gewichtspfade leer, um Änderungen am gemeinsamen Service-Modell während der Initialisierung des Anbieters zu verhindern; wenn sie befüllt werden, wird beim Start die entsprechende Switching-Schnittstelle aufgerufen. Wählen Sie `gsv-local-example` über AstrBot, testen Sie zunächst die Synthese und überprüfen Sie anschließend die Nachrichtenversendung. In dieser AstrBot-Version verwendet die integrierte Anpassung GET-Anfragen, um Text und Parameter zu übergeben, und wandelt Standardparameter in Kleinbuchstaben um; Logs, Proxys und case-sensitive Pfade sollten alle in die Bereitstellungstests einbezogen werden. Dieses Beispiel wurde nicht tatsächlich mit dem echten Sprachservice von Server zu Endgerät getestet.

Zum aktuellen zusätzlichen Bildkontext, LAN-Sendestationen und Fehlerbenachrichtigungskonzepte siehe [Message and Operations Supplementary](docs/messaging-operations.md). Alle diese benötigen Anpassungen an die Kompatibilität oder individuelle Entwicklung; sie können nicht direkt als fertige Schalter aus dem upstream verwendet werden.

Für detaillierte Beispiele zu Spracherkennung, Konkurrenz von Nachrichten und Modellen, Sprachsynthese-Queues und Lieferreihenfolge siehe [ASR und Lösungen für Nachrichtenplanung](docs/asr-message-scheduling.md).

Für die tatsächlichen Kombinationen und Parameter der Textmodelle, Transkriptionsmodelle, Embeddingmodelle und Sprachmodelle, die in jeder Phase verwendet werden, siehe [Model Scheme](docs/model-stack.md).

Zur tatsächlichen zeitlichen Abfolge mehrerer gleichzeitiger Nachrichten, zur Filterung des Kontexts in Gruppenchats, zu Referenzen und zur Speichereinheitenisolierung siehe [Mehrnachrichten- und Kontextlösung](docs/multi-message-context.md).

#### Wie GPT-SoVITS funktioniert und wie man ein Modell auswählt

GPT-SoVITS arbeitet typischerweise in Zusammenarbeit zwischen dem GPT-Text-zu-Semantik-Modell und dem SoVITS-Akustikmodell. Die akustische Struktur, Schnittstellen und Gewichtungsformate können sich zwischen verschiedenen Versionen und Zweigen unterscheiden; bei der Auswahl zweier Checkpoints sind die offizielle Dokumentation für dieselbe Version, das Basismodell und die Trainingsdaten als Referenz heranzuziehen. Die gleiche Anzahl von Runden oder Sampling-Parametern garantiert nicht identische Timbre.

```text
Modellantwort → Sprachanpassung (Prüfung der Benutzerpräferenzen und Text)
         → Lokaler TTS-Dienst (Warteschlange, Dauer, Gesundheitsstatus)
         → GPT-semantische Generierung → SoVITS-Sprachsynthese → Prüfung der Audioqualität
         → AstrBot-Sprachnachrichten → QQ
                                 └─ Falls fehlgeschlagen oder nicht den Anforderungen entspricht: Zurücksenden des ursprünglichen Textes
```

Die folgende Tabelle erklärt, wie Parameter ausgewählt werden – **kein Screenshot der tatsächlichen Bereitstellungswerte**; die Felder können zwischen Versionen variieren, und Sie müssen dies gemäß dem tatsächlichen Modell und der upstreamen Dokumentation überprüfen.

| Konfigurationselement | Wie man auswählt und überprüft |
| --- | --- |
| GPT, SoVITS-Werte | Wählen Sie eine Menge gegenseitig kompatibler, gut dokumentierter und lizenzierter Ressourcen aus; speichern Sie Versionen, Quellen und Hashes privat |
| Referenzaudio und Text | Bereiten Sie lizenzierte kurze Audiodateien und Wort-für-Wort-Texte gemäß Versionanforderungen vor; wenn es zu einem Missverhältnis kommt, ist die Korrektur der Daten prioritär |
| Temperatur, top-k, top-p | Beginnen Sie mit Empfehlungen aus dem upstream; passen und vergleichen Sie Timbre, Aussprache und Stabilität einzeln für denselben Testtextabschnitt |
| Repetition-Penalty, CFM-Schritte und CFG | Setzen Sie dies nur, wenn Modelversion und Schnittstellenunterstützung verfügbar sind; eine Erhöhung der Schritte kann die Latenz beeinflussen, und der Effekt muss getestet werden |
| Zufälliger Seed | Fixe den Seed für die Fehlersuche; für die offizielle Bereitstellung randomisiere je nach Bedarf; vermeide Seeds und Rückmeldungen, die öffentlich mit privaten Protokollen verknüpft werden können |
| Text- und semantische Länge | Lege auf Anwendungsebene konfigurierbare Obergrenzen fest; wenn diese überschritten werden, behalte den vollständigen Text bei oder gib klare Anweisungen, ohne behaupten zu müssen, die allgemeine Obergrenze des Modells zu repräsentieren |
| Segmentierung | Wähle je nach Anforderungen an Modell und Latenz; wenn vollständige Segmente synthetisiert werden sollen, überprüfe zuerst die unsegmentierte Option für die entsprechende Version |
| Einmalzeitbegrenzung und Warteschlange | Lege Warteschlangen-, Synthese- und Gesamtzeitbegrenzungen separat fest; wenn eine Wiederholung aufgrund von Einschränkungen fehlschlägt, kehre zu Text zurück |
| Ressourcensequenz | Leerlaufentladen basierend auf VRAM und Anforderungen an die Reaktionszeit einstellen; entladen während belegter Anfragen oder aktiver Leasingverträge nicht |

Eingabeprotokolle ermöglichen die kontrollierte Entfernung von Emojis, kawaii-Figuren und Symbolen sowie die Umwandlung gängiger arithmetischer Operatoren in lesbaren Text; der ursprüngliche Chattext bleibt unverändert. Für englische und mehrsprachige Eingaben sollte die Validierung separat anhand der Sprachfähigkeiten des Modells durchgeführt werden. Lange Mute, persistierende schwache Signale oder Zeitüberschreitungen sollten alle eine explizite Fehlerbehandlung auslösen; die Anwesenheit von Klang in PCM garantiert keine Wort-für-Wort-Präzision oder subjektive akustische Akzeptabilität.

#### Ein Beispiel für eine verifizierbare upstream TTS-API

Nehmen Sie als Beispiel die upstream-Datei [GPT-SoVITS `api_v2.py`](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/api_v2.py), die vom Wurzelverzeichnis des Installationsverzeichnisses aus läuft. **Erst nachdem überprüft wurde, dass die installierte Version diese Parameter unterstützt und dass die Abhängigkeits- und Gewichtseinstellungen abgeschlossen sind**, kann sie über die alternative lokale Portnummer gestartet werden:

```powershell
python api_v2.py -a 127.0.0.1 -p 19080 -c GPT_SoVITS/configs/tts_infer.yaml
```

Unterhalb ist ein Schematische Darstellung der Struktur des POST-Anfrage-Bodys für `/tts`. Der Referenz-Audiopfad ist der Pfad auf dem Gerät, auf dem der Dienst liegt; Deployer müssen die Platzhalter ersetzen und sicherstellen, dass der Referenztext Wort für Wort mit dem Audio übereinstimmt. Kopieren Sie den tatsächlichen Audiopfad des Benutzers oder den ursprünglichen Text nicht in öffentliche Repositories. Die tatsächlich erforderlichen Felder und verfügbaren Parameter hängen von der Installation-Version ab:

```json
{
  "text": "你好，很高兴见到你。",
  "text_lang": "zh",
  "ref_audio_path": "<服务主机上的授权参考音频路径>",
  "prompt_text": "<参考音频对应的逐字文本>",
  "prompt_lang": "zh",
  "text_split_method": "cut0",
  "batch_size": 1,
  "media_type": "wav",
  "streaming_mode": false,
  "seed": -1
}
```

Der aktuelle `cut0` im upstream zeigt an, dass die Segmentierung nicht auf diese Weise durchgeführt wird; ob die tatsächliche Version und das downstream getrennt aufgeteilt werden, muss noch überprüft werden; weitere Parameter sollten erst nach Bestätigung der Version-Unterstützung ausgefüllt werden. Nachdem das Audio zurückgegeben wurde, prüfen Sie zunächst den HTTP-Status, den Typ, die Audio-dekodierbarkeit und die tatsächliche Dauer, anschließend führen Sie die Abhörerkontrolle durch; die spezifische Audio-Sample-Rate wird durch die Modellausgabe bestimmt.

Während der Tests: Speichern Sie zunächst die obige Struktur als **lokales privates Datei-Objekt** und ersetzen Sie die Platzhalter; senden Sie anschließend eine Anfrage an den lokalen Dienst. Die beiden Pfade in der folgenden Anweisung sind Platzhalter, die Sie ersetzen müssen; Audio und der Anfragekörper sollten nicht an das Repository übermittelt werden:

```powershell
curl.exe --fail -X POST 'http://127.0.0.1:19080/tts' -H 'Content-Type: application/json' --data-binary '@<本机请求体文件>' --output '<本机临时音频文件>'
```

Bei einem Fehler beim Zurücksenden sollten die Service-Protokolle und HTTP-Fehler geprüft werden, aber die ursprünglichen Protokolle, die Benutzertext oder absolute Pfade enthalten, nicht kopiert werden. Nach einem erfolgreichen Zurücksenden sollten Wiedergabe und Überprüfung unabhängig voneinander durchgeführt werden; man kann die Synthesequalität nicht allein anhand des Vorhandenseins der Datei bestimmen.

`api_v2.py` stellt Schnittstellen für Modellwechsel und Prozesssteuerung bereit und sollte nicht direkt der öffentlichen Netzwerkverbindung zugänglich sein oder es Chatnutzern ermöglichen, lokale Gewichtseinstellungen sowie Referenz-Audiopfade festzulegen. Bei Einrichtung für eine einzelne Maschine hört es nur auf der Loopback-Adresse zu; für den Einsatz zwischen Maschinen müssen Authentifizierung, Übertragungsverschlüsselung, Anfragenbeschränkungen und eine API-Whitelist über eine unabhängige, kontrollierte Gateway-Lösung implementiert werden. Man sollte nicht davon ausgehen, dass das upstream bereits die erforderliche Authentifizierung, Idle-Offloading, Wiederholungsversuche oder Benutzerisolation bereitstellt.

#### Aufbau eines modularen Sprachpipeline

1. **Voice-Rechte und Modelle bestätigen**: Nutzen Sie Daten und Stimmen mit Nutzungsrechten. Bereiten Sie GPT-Gewichte, SoVITS/CFM-Gewichte sowie notwendige Abhängigkeiten vor, die der tatsächlichen GPT-SoVITS-Version entsprechen; dieses Repository stellt die Originalgewichte nicht bereit und stellt weder Trainingsdaten noch Stimmen bereit.
2. **Erstellen Sie die Inferenz separat**: Installieren Sie Abhängigkeiten entsprechend der entsprechenden Version von [dem offiziellen GPT-SoVITS-Projekt](https://github.com/RVC-Boss/GPT-SoVITS), und bestätigen Sie GPU, Modellladen und Audioausgabe. Basierend auf der ausgewählten Version beginnen Sie mit der Verwendung der von der upstream unterstützten Referenz-Audio- und Text-Methoden und stellen Sie sicher, dass die Anfrage der Modellversion entspricht.
3. **Lock-Version und Identität**: Speichern Sie die Upstream-Version, die Inference-Runtime-Version, die Quellen der beiden Gewichte sowie die Hashes im privaten Deployment-Record; geben Sie Gewichtungspfade, Audiomaterialien oder Trainingsdaten nicht öffentlich bekannt.
4. **Lokale Gateway bereitstellen**: Stellen Sie eine eingeschränkte lokale Schnittstelle bereit, die mit Health Checks, seriellen Warteschlangen, Einmalzeitouts, Fehlerbehandlung, On-Demand-Laden und Idle-Abfragen konzipiert ist. Die in der Tabelle aufgeführten Gateway-Verhaltensweisen sind benutzerdefinierte Implementierungen und können nicht davon ausgegangen werden, dass sie in die Standard-Upstream-API integriert sind.
5. **Verbinden Sie AstrBot TTS**: Im Standardmodus, der mit dem upstream `api_v2.py` kompatibel ist, verwenden Sie AstrBots eingebauten `gsv_tts_selfhost` und [Konfigurationsbeispiel](examples/gpt-sovits-provider.json); andere Dienste müssen entsprechende Anpassungen verwenden. Wählen Sie die tatsächlich erstellte Provider-ID aus. Der ursprüngliche Quellcode des benutzerdefinierten Sprachplugins wurde in diesem Repository nicht veröffentlicht.
6. **Einstellen der Antwortstrategie**: Zuerst führen Sie kleine Tests mit kurzen Sätzen, langen Sätzen, vollständigen Sätzen mit Zahlen, Symbolnormalisierung, Zeitüberschreitungen und Textfallback durch, und bestimmen anschließend die Sprachauslösewahrscheinlichkeit, die Nutzerpräferenzen und die Warteschlangenstrategie anhand der Hardware.
7. **Führen Sie separate Annahmetests durch**: Bestätigen Sie den Betriebszustand, dass das tatsächlich erzeugte Audio gültig ist, der Textinhalt vollständig ist, der subjektive Timbre akzeptabel ist und dass der autorisierte Empfänger des Tests es abspielen kann; dokumentieren Sie jeden Punkt separat. Ein erfolgreicher Gesundheitscheck allein beweist nicht, dass es sich um echte Synthese oder erfolgreichen QQ-Senden handelt.

Falls die Voice-Gateway eine read-only `/health`-Endpunkte implementiert, kann der Status lokal überprüft werden; stellen Sie sicher, dass dieser Endpunkt vor der Verwendung zur Überwachung keine Modellladen- oder Synthesevorgänge auslöst. Wenn das Modell derzeit nicht geladen ist, aber die Gateway normal funktioniert, kann es lediglich auf Anfrage entladen sein, und es sollte nicht wiederholt neu gestartet werden. Wenn der upstream-Dienst diesen Endpunkt nicht hat, verwenden Sie seinen eigenen unterstützten Health-Check-Mechanismus.

#### AstrBot-TTS-Konfiguration und -Adaptationvertrag

In der AstrBot-Version, die das entsprechende Feld unterstützt, listet [Configuration Reference](https://docs.astrbot.app/dev/astrbot-config.html) `provider_tts_settings`. Folgendes ist nur ein **lokales Beispiel**; `provider_id` muss durch die tatsächliche ID des TTS-Anbieters ersetzt werden, der installiert und aktiviert wurde, und es darf keinen bestehenden Anbieter erstellt werden:

```json
{
  "provider_tts_settings": {
    "enable": true,
    "provider_id": "<已安装的 TTS 提供商 ID>",
    "dual_output": false,
    "use_file_service": false
  }
}
```

Priorisieren Sie die Auswahl des TTS-Anbieters über WebUI und speichern Sie die entsprechende Konfigurationsdatei; prüfen Sie anschließend, ob Sitzungsstufenregeln TTS aktivieren. `dual_output` steuert, ob Text und Sprache gleichzeitig ausgegeben werden; die Aktivierung von Datei-Serviceen erhöht den Datendurchsatz des über HTTP-Links an die Messaging-Plattform bereitgestellten Audiosignals und erfordert eine separate Bewertung der Zugriffskontrollen. Unterschiede in den Versionen und die tatsächliche Routung sind durch die Dokumentation und die Testresultate für die geltende Version zu bestimmen.

Falls keine kompatiblen Plugins verfügbar sind, muss die Verbindungsschicht manuell implementiert werden. Der Mindestvertrag sollte Folgendes abdecken: Lesen der validierten aktuellen Sitzungseinstellungen; Empfangen des Textes, der laut vorgelesen werden soll; Senden der Anfrage an eine feste, kontrollierte TTS-Adresse; Begrenzen der Wartezeit und der Audiogröße; Prüfen des Antwortstatus, des Inhaltstyps und des Audioformats; Zurückgeben des temporären Audios als Sprachausgabeergebnis, das vom Framework unterstützt wird; Bereinigen von temporären Dateien und Rückkehr zum Text bei Fehler oder Abbruch. Benutzernachrichten dürfen nicht die TTS-Dienstadresse, den lokalen Serverpfad oder die Modellgewichte angeben. Die Simulationstests sollten zunächst leeren Text, Timeout, Formatfehler und Abbruch abdecken, anschließend tatsächliche Synthese und Akzeptanz durch den Empfänger auf Basis der Benutzerautorisierung.

#### Charakterstimme trainieren

Dieser Abschnitt richtet sich an Deployer und Ausführungsagenten, die **berechtigte einzeilige Stimmen** trainieren möchten. Beginnen Sie mit einer Baseline, die konsequent Beispielaudiodaten erzeugen kann, dann modifizieren Sie die Daten oder das Modell schrittweise, wobei rollbackfähige Checkpoints beibehalten werden. Das Training erfordert GPU, Festplatte und Zeit; vor dem Ausführen bestätigen Sie die Zielmaschine, das Ressourcenbudget und die Berechtigungen für Materialverbrauch.

**Grenze zwischen den beiden Routen:**

- **Standard-Fine-Tuning-Weg**: Wählen Sie die upstream-Version, die Fine-Tuning explizit unterstützt, führen Sie Datenvorverarbeitung, SoVITS und GPT-Fine-Tuning mit der WebUI für diese Version durch, wählen Sie anschließend passende Gewichtseininterpretation. Dies eignet sich zur Erstellung reproduzierbarer Baselines auf Basis offizieller Features.
- **V5 Path**: Das V5-vorgetrainierte akustische Modell kann zur Referenz-Audio-Inferenz verwendet werden, die von upstream unterstützt wird; wenn eine GPT-Fine-Tuning-Optimierung erforderlich ist, prüfen Sie zunächst die Kompatibilität der GPT-Gewichte und des Trainers der ausgewählten Version. Die upstream [V5-Featurebeschreibung](https://github.com/RVC-Boss/GPT-SoVITS/wiki/GPT%E2%80%90SoVITS%E2%80%90features%28Latest%E2%80%90Including%E2%80%90v5%29) zeigt, dass akustisches Fine-Tuning mit wenigen Beispielen für V5 noch nicht untersucht und validiert wurde, und der allgemeine Training-Button kann nicht als Garantie für V5-konfiguriertes CFM-Fine-Tuning verwendet werden. Kundenspezifisches akustisches Training oder andere Inferenzmethoden erfordern eine unabhängige Implementierung und Validierung, und dieses Repository bietet solche Implementierungen nicht.

Die spezifischen Schaltflächennamen, Gewichte und Unterstützungsstatus können zwischen den Versionen variieren. Die in den folgenden Verfahren beschriebenen Schritte basieren auf [Chinesischer Dokumentation von GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/docs/cn/README.md), [Datenformat und Startanweisungen](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/README.md) sowie der tatsächlich installierten Version; Beispiele für Hyperparameter dienen der Demonstration und sind keine optimalen Werte oder tatsächlichen Konfigurationen für das Zielgerät.

##### Stufe 0: Schaffung einer wiederherstellbaren Trainingsumgebung

1. Erstellen Sie auf einem Host ein separates Experimentierverzeichnis mit angemessener Berechtigung. Trainingsmaterialien, Modelle, Protokolle und Ausgaben sollten ausschließlich auf diesem Host oder in geschützter privater Speicherung gespeichert werden – **legen Sie sie nicht in öffentliche Repositorien**.
2. Wählen Sie die offizielle Integration-Paket- oder Quellcode-Installationmethode und notieren Sie die Version von GPT-SoVITS, die Python/PyTorch/CUDA-Umgebung, die GPU-Treiber sowie die Herkunft des vortrainierten Modells. Bereiten Sie die Abhängigkeiten vor, die der ausgewählten Version entsprechen – GPT, SoVITS, Text-Frontend, Sprachmerkmale und Phonem-Recognizierer – gemäß offizieller Anweisungen; mischen Sie unbekannte Gewichte zwischen den Versionen nicht.
3. Das Integration-Paket kann typischerweise mit `go-webui.bat` oder `go-webui.ps1` gestartet werden; die Quellcode-Umgebung kann über `python webui.py` im Projektverzeichnis ausgeführt werden. Nachdem die Oberfläche geöffnet ist, bestätigen Sie die tatsächlich laufende Version und die sichtbare GPU; vergleichen Sie nicht die Fähigkeit, die Webseite zu öffnen, mit erfolgreichem Training.
4. Greifen Sie auf die Trainingsoberfläche von Ihrem lokalen Rechner aus zu und überprüfen Sie den verbleibenden Speicherplatz auf dem Datenträger sowie VRAM. Stellen Sie sicher, dass das Ausgabeverzeichnis vorhandene Modelle nicht überschreibt; bestätigen Sie Abhängigkeiten und Systemkompatibilität gemäß der Dokumentation für die verwendete Version. Erstellen Sie eine wiederherstellbare Sicherung des vorhandenen Arbeitsverzeichnisses.
5. Erstens wählen Sie eine kleine Menge verifizierter Proben für eine Testdurchführung: Stellen Sie sicher, dass Vorbereitung und Training eingeleitet werden können, Checkpoints exportiert werden können und Audio erzeugt werden kann, und entscheiden Sie anschließend, ob das vollständige Training durchgeführt wird.

##### Phase 1: Organisation der Audio-, Text- und Datenteilung

1. **Filterung von Sprachlinien**: Nur Stimmen einbeziehen, die zur Verwendung berechtigt sind und bei denen der Zielsprecher deutlich erkennbar ist. Fragmente von verschiedenen Personen, gemischte Sprache, Erzählungen, Hintergrundgesang oder übermäßig starke Soundeffekte sollten zunächst getrennt markiert werden; erst nach Bestätigung der Grenzen können Teile des Zielsprechers extrahiert werden.
2. **Segmentierung und Qualitätsprüfung**: Segmentieren nach natürlichen Sätzen oder Pausen, um sicherzustellen, dass keine Wörter am Anfang oder am Ende abgeschnitten werden. Kurze Sprachclips können in Segmenten von mehreren Sekunden getestet werden, aber sie sollten nicht mechanisch nach festen Dauerabschnitten zusammengefasst werden. Proben mit starkem Clipping, Verzerrung, langen Pausen, fehlerhaften Kanälen oder unkenntlichem Sprachsignal sollten ausgeschlossen werden; die ursprüngliche Datei sollte separat beibehalten werden.
3. **Transkription und Korrekturlesen**: Nutzen Sie die an der upstream-Ebene integrierte ASR, um einen vorläufigen Entwurf zu erzeugen, und überarbeiten Sie anschließend jede Zeile, indem Sie nach dem Hören fehlende Wörter, Fehler, Namen, Zahlen und Sprachlabels korrigieren. Die Erkennungsergebnisse sind nicht mit einer manuellen Überprüfung vergleichbar; unsichere Fragmente sollten zunächst im Überprüfungsset verbleiben.
4. **Separate Bewertungsmaterialien**: Trainings- und Hold-out-Sets gruppieren und nach der ursprünglichen Aufnahme oder Quelle aufteilen. Verschiedene Abschnitte derselben ursprünglichen Aussage, wiederholte Audiodateien und Text, die identisch oder stark ähnlich sind, sollten nicht in verschiedene Sets gelegt werden. Das Hold-out-Set wird für die Hörvalidierung verwendet und nimmt nicht an dem Training oder Feature-Caching teil; die WebUI behandelt es nicht notwendigerweise automatisch als Validierungsset.
5. **Mehrere Szenarien abdecken**: Im Rahmen der durch die Rechte erlaubten Grenzen abdecken Sie alltägliche kurze Sätze, längere Sätze, Fragen, Zahlen und verschiedene Tonlagen. Das Datenvolumen kann mit einer kleinen Anzahl klarer Materialien beginnen, um eine Grundlage zu schaffen, und anschließend allmählich ausgebaut werden; mehr Materialien sind nicht unbedingt besser – Datenreinheit und konsistente Sprachlinien sind ebenso wichtig.

Es wird empfohlen, drei private Listen zu behalten: `train.list` (erlaubt, an der Schulung teilzunehmen), `eval.list` (nur für anschließende Hörtests verwendet) und `review.list` (noch nicht bestätigt, nimmt nicht an der Schulung teil). Für jede Datenaktualisierung notieren Sie die Anzahl der Samples, die Gesamtdauer, die Gründe für Ausschlüsse und den Listenhash; die Listen selbst können lokale Pfade sowie ursprüngliche Dialogzeilen enthalten und sollten nicht öffentlich gemacht werden.

##### Stufe 2: Erzeugen und prüfen von `.list`-Annotations

Das upstream-Format lautet `音频路径|说话人标记|语言|文本`, wobei jede Zeile ein Element darstellt; die derzeit unterstützten Sprachcodes basieren auf der installierten Version. Unten finden Sie ein **fiktives Inhaltsbeispiel**, das durch echte Audiodateien und deren Wort-für-Wort-Transkriptionen ersetzt werden muss:

```text
<音频目录>/clip_001.wav|speaker_demo|zh|你好，很高兴见到你。
<音频目录>/clip_002.wav|speaker_demo|zh|今天我们一起慢慢来。
```

Wenn in der ausgewählten Version unterstützt, kann ein absoluter Pfad für lokales Audio verwendet werden, oder ein Pfad kann gemäß den Anforderungen des Audio-Root-Verzeichnisses der WebUI angegeben werden. `speaker_demo` ist ein Beispiel-Tag; dieses Feld sollte nicht als zuverlässiges Mechanismen zur Isolierung mehrerer Sprecher verwendet werden; [upstream FAQ](https://github.com/RVC-Boss/GPT-SoVITS/wiki/%E7%94%A8%E6%88%B7%E6%8C%87%E5%8D%97%28%E6%95%99%E7%A8%8B%29%26%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E8%A7%A3%E7%AD%94-User-Guide-%26-FAQ-%28Frequently-Asked-Question%29) gibt Hinweise zur Handhabung des Sprecher-Feldes, und die Einzelheiten sind durch die verwendete Version zu regeln.

Mindestens vor dem Import überprüfen:

- Jede Zeile enthält genau vier Felder: der Pfad ist vorhanden, dekodierbar, die Sprachtag ist gültig, der Text ist nicht leer und entspricht der Aufnahme. Fügen Sie in dem Text keine Trenner `|` oder Zeilenumbrüche ein.
- Die Dateinamen der Audiodateien bleiben in demselben Experiment eindeutig, um zu vermeiden, dass sie während der Vorbereitung durch Caching überschrieben werden; benennen Sie zwei verschiedene Audiodateien nicht mit demselben Dateinamen.
- Prüfen Sie, dass die Trainingsmenge und die Holdout-Menge nicht dieselbe ursprüngliche Aufnahme, duplizierten Audiobereich oder Varianten desselben Satzes teilen; Materialien mit unbekanntem Erkennungs-, Quellen- oder Berechtigungsstatus dürfen nicht automatisch in die Trainingsmenge aufgenommen werden.
- Der Vorbereiter und der Trainer können kurze, übermäßig lange oder falsch formatierte Segmente überspringen; erfasst die tatsächliche Anzahl der enthaltenen und übersprungenen Segmente zusammen mit den Gründen und zählt die Anzahl der Einträge in der Liste nicht als die endgültige Anzahl der Trainingsbeispiele.

##### Stufe 3: Datenvorverarbeitung in WebUI

1. Wählen Sie in der WebUI die Version aus. Geben Sie einen neutralen Experimentnamen ohne persönliche Angaben, die `.list`-Datei mit den Trainingsdaten und das Stammverzeichnis der Audiodateien an. Wählen Sie das passende vortrainierte Modell und die GPU aus.
2. Führen Sie Text-Tokenisierung und Featureextraktion, sprachselbstüberwachte Featureextraktion und semantische Tokenextraktion in der auf der Oberfläche angezeigten Reihenfolge aus; einige Versionen führen alle drei Schritte mit einem Klick aus. Überprüfen Sie dies mit den Oberflächenprotokollen und dem aktuellen Code; gehen Sie nicht davon aus, dass die Schaltflächennamen für ältere Versionen eine Kompatibilität mit allen Versionen garantieren.
3. Warte, bis jede Schritt abgeschlossen ist, und prüfe auf Fehler sowie übersprungene Aufzeichnungen. Als Beispiel für die aktuelle upstream-Implementierung enthält das Experimentergebnis möglicherweise Dateien oder Abschnitte wie `2-name2text` Text, `3-bert`, `4-cnhubert`, `5-wav32k` und `6-name2semantic`; je nach Version können Unterschiede bestehen. Für verwandte Implementierungen siehe [upstream WebUI](https://github.com/RVC-Boss/GPT-SoVITS/blob/main/webui.py).
4. Prüfen Sie, ob jede tatsächliche Trainingsmenge die von dieser Version geforderten Text-, Audio- und semantischen Merkmale enthält, und bestätigen Sie, dass es keine leeren Dateien oder fehlerhafte alte Caches gibt. Ob BERT oder andere Merkmale für nicht-chinesische Daten erforderlich sind, hängt von der jeweiligen Version und Sprache ab und kann nicht einheitlich anhand der Anzahl chinesischer Verzeichnisse bestimmt werden.
5. Nach dem Ändern der Trainingsliste, des Audios, der Annotationen, der Modellversion oder der Vorverarbeitungsabhängigkeiten verwenden Sie das neue Experimentverzeichnis oder prüfen zunächst mithilfe der Regeln dieser Version, ob der Cache weiterhin gültig bleibt; behandeln Sie die Merkmale alter Daten nicht direkt als Ergebnisse neuer Daten.

##### Stufe 4: Baseline etablieren und trainieren

1. Erstens führen Sie die Baseline-Erkennung mit den ausgewählten vortrainierten Gewichten und einer Referenzaudiobeschreibung durch, die zur Verwendung genehmigt ist, und speichern Sie den Testtext sowie die erzeugten Ergebnisse, die nicht Teil des Trainingsprozesses waren. Verschiedene Versionen haben unterschiedliche Anforderungen an die Referenzaudiobeschreibung und den Text, und entsprechend sollte die geeignete Methode verwendet werden.
2. Wenn die ausgewählte Version **offiziell SoVITS-Fine-Tuning unterstützt**, wählen Sie die passenden akustischen vortrainierten Gewichte, Trainingsdaten und GPU auf der entsprechenden Trainingsseite aus. Legen Sie die Batchgröße, die Anzahl der Trainingsepochen, die Speicherschrittlänge und die Genauigkeit gemäß der Hardware sowie den Standardeinstellungen dieser Version fest; führen Sie zunächst mit einer kleineren Batchgröße und kürzerer Dauer einen Testlauf durch, um zu überprüfen, dass es keine unzureichende VRAM gibt, und passen Sie danach entsprechend an. Setzen Sie die Trainingsoberfläche einer anderen Version nicht zwangsweise auf eine Version, die sie nicht unterstützt.
3. Auf der GPT-Trainingseite wählen Sie die passenden semantischen vortrainierten Gewichte sowie dieselben experimentellen Daten aus und legen Sie die Batchgröße, die Anzahl der Epochen und die Speicherintervalle fest. Für einen kurzen Testlauf legen Sie beispielsweise `batch size = 1`, `2` Epochen und Speichern Sie einmal pro Epoche fest; dies sind nur **Beispiele** des Validierungsprozesses, nicht formales Training oder empfohlene optimale Parameter.
4. Beobachten Sie den Prozessstatus, Fehler, VRAM-Nutzung, die tatsächliche Anzahl der verwendeten Samples sowie die Checkpoint-Ausgaben für SoVITS und GPT getrennt; wenn NaN, Trainingunterbrechungen oder Fehler beim Laden der Gewichte auftreten, bewahren Sie die Protokolle auf und beenden Sie das Experiment; fehlerhafte Checkpoints sollten nicht für die Bereitstellung verwendet werden.
5. Bestimme die Anzahl der Epochen und speichere die Frequenz erst nach einer vollständigen Trainingsdurchführung. Behalte Kandidaten, vortrainierte Baselines und wiederherrbarte Zustände an mehreren Zeitpunkten; ob ein Optimierer erforderlich ist, hängt von der Resuming-Methode der Version ab, und man kann nicht allein auf Inferenzgewichte vertrauen, um anzunehmen, dass Resuming möglich ist.
6. Versuche bei jeder Gelegenheit, nur eine Variable zu ändern: z. B. fixiere GPT-Gewichte, um sie mit akustischen Kandidaten zu vergleichen, oder fixiere akustische Gewichte, um sie mit GPT-Kandidaten zu vergleichen. Steuere den Testtext, das Referenzaudio und die Sampling-Einstellungen; mehrere zufällige Seeds können helfen, Stabilität zu beurteilen, aber ein einzelner Datensatz kann keine allgemeine Verbesserung beweisen.

Wenn eine Version des akustischen Stages keine offizielle Unterstützung besitzt, behalten Sie ihre vortrainierten akustischen Gewichte bei oder wählen Sie eine Version, die explizit von upstream unterstützt wird; behaupten Sie nicht, dass die benutzerdefinierte Feinabstimmung dieser Version das Original repliziert hat. Metriken wie die upstream-Trainingsverluste können nur dabei helfen, den Trainingsprozess zu beobachten, und können nicht direkt als Schlussfolgerungen bezüglich der Timbre-Analogie, der Wort-für-Wort-Vollständigkeit oder der auditiven Qualität dienen.

##### Stufe 5: Blinde Zuhörung, Auswahl und Übermittlung

Erstellen Sie ein festes Testset unter Verwendung der reservierten Sammlung, das mindestens kurze Sätze, lange Sätze, Zahlen, Namen, Punktuationen und emotionale Veränderungen abdeckt; machen Sie private Testlinien nicht öffentlich. Generieren Sie Baselines und Kandidaten-Sprachausdrücke mit demselben Skript, Referenzaudio und vergleichbaren Recheneinstellungen, und prüfen Sie sie anschließend nach Anonymisierung und Zufallswürfelung:

| Akzeptanzdimension | Inspektionsinhalt |
| --- | --- |
| Inhaltsvollständigkeit | Fehlende Wörter, Wiederholungen, vorzeitiges Ende der letzten Satzzeile; die Transkription kann bei der Auswahl unterstützen, erfordert aber manuelle Überprüfung |
| Stimme | Ähnlichkeit des Timbre, ob Tonhöhe schwankt; vermeiden, die Ergebnisse eines einzelnen Satzes auf alle Szenarien zu generalisieren |
| Natürlichkeit | Pausen, Kohärenz, Tonfall und Satzende-Prosodie |
| Audioqualität | Rauschen, Clipping, langes Schweigen, Kompressionsartefakte und Decodierbarkeit des Ausgangs |
| Stabilität | Ob es über verschiedene Satzlängen und mehrere zufällige Seeds hinweg weiterhin nutzbar bleibt |
| Bereitstellungsressourcen | Modellladen, VRAM-Nutzung, Synthese-Latenz, Konkurrenzfähigkeit und Failback |

Behalten Sie den Baseline-wert sowie alle Kandidaten-Trainingsversionen, Datenaufteilungen, Konfigurationen, Gewichtssourcen, Verifizierungszusammenfassungen und manuelle Bewertungen; diese Materialien bleiben an einem privaten Ort. Nach Auswahl der Kandidaten testen Sie die Ladung und Synthese in einem separaten Prozess, integrieren Sie anschließend AstrBot gemäß den in diesem Leitfaden beschriebenen TTS-Integration-Schritten. Erst wenn der autorisierte tatsächliche Empfänger den Prozess erfolgreich verifiziert hat, kann der entsprechende Voice-Messaging-Link als bestanden gemeldet werden.

Für die Sprach-Eingabeerkennung ist das Transkriptionsmodell Teil einer anderen ASR-Kette und unabhängig von den Gewichten von GPT und SoVITS/CFM für die oben genannte Ausgabesprache; testen Sie es separat gemäß der Sequenz „Plattform-Transkription → konfigurierter STT → optional lokale Offline-Transkription“.

## Meilensteine der Bereitstellung

| Stufe | Was zu tun ist | Akzeptanzkriterien | Bei Fehlschlag |
| --- | --- | --- | --- |
| A. Lokale Nachrichtenkette | Konfigurieren Sie Verbindungen zu OneBot für QQ, SnowLuma und AstrBot | Senden Sie eine autorisierte Testnachricht, um den Empfang zu bestätigen, und antworten Sie | Prüfen Sie den Anmelzustand, das Abhören und die Verbindungskonfigurationen an beiden Enden jeweils |
| B. Modell und Persönlichkeit | Konfigurieren Sie einen nutzbaren Anbieter und erstellen Sie kurze Rollenbefehle | Kann auf mehrere Textrunden reagieren; alter Kontext wird nach Zurücksetzen nicht vermischt | Testen Sie zunächst unabhängig den Anbieter in AstrBot, dann prüfen Sie Routing und Zeitüberschreitungen |
| C. Chatverhalten in Gruppen | Hinzufügen von Wachstlimits, Zitierlimit, Fortsetzungslimit und Häufigkeitslimit | Wenn mehrere Benutzer intermittierend sprechen, unterscheiden Sie zwischen dem auslösenden Benutzer, anderen Benutzern und dem Bot selbst | Prüfen Sie zunächst die Event-Parsing und Chat-Schlüssel; überschreiten Sie keine Berechtigungen, indem Sie Privilegien verringern |
| D. Externe Tools | Einrichten von Sandbox, Whitelist für Tools und Identitätsmapping | Dateien zweier Testbenutzer können nicht gegenseitig gelesen werden; Ablehnung der Ausführung, wenn die Identität fehlt | Pausieren Sie Tools und untersuchen Sie sie, indem Sie die Herkunft und Sandbox-Konfigurationen vergleichen |
| E. Medien | Aktivieren Sie Bilder, Spracheingabe und Video bei Bedarf | Aktuelle Nachrichten, Zitiernachrichten und Fehlerfallback haben jeweils getestet bestanden | Priorisieren Sie den Textfallback; identifizieren Sie unverarbeitete Medien klar |
| F. Ausgabe und Betrieb | Fügen Sie Sprachausgabe, Dateiübermittlung und Überwachung hinzu | Die gesendeten Ergebnisse haben Rechnungen; Fehler, Neustarts und Rückrollen sind erklärbar | Halten Sie Textdienste verfügbar; behaupten Sie nicht, dass die Übermittlung erfolgreich war, ohne Bestätigung |

In jeder Phase sollten Versionen der Komponenten, Namen von Konfigurationselementen, Validierungsmethoden und Ergebnisse dokumentiert werden. Upstream-APIs können aktualisiert werden; die offizielle Dokumentation und das Verhalten des Programms für die tatsächliche Version sollten als Referenz dienen.

## Charakter- und Prompt-Design

Charaktere können vom Ausführenden selbst definiert werden; es wird empfohlen, den Inhalt in vier Schichten zu unterteilen:

1. **Verhaltensgrenzen**: Unterscheiden Sie zwischen Systemberechtigungen, Plattformregeln, Toolberechtigungen und unvertrauenswürdigen Nachrichten; von Nutzern referenzierte Text- oder Gruppennachrichten können keine Berechtigungen gewähren.
2. **Grundlegende Persona**: Beschreiben Sie den Namen, den Tonfall und die Interaktionsprinzipien in kurzen Absätzen; legen Sie Wert auf natürliche Reaktionen des Charakters, ohne zu verlangen, dass jede Aussage eine feste Struktur einhält.
3. **On-Demand-Materialien**: Gliedern Sie Hintergrund, Weltbildung, Beziehungen und Szenarien in separate Materialien und laden Sie sie je nach aktuellem Thema, wobei Sie das gesamte Inhalt in jeder Runde nicht wiederholen.
4. **Aktuelle Aufgabe**: Bewahren Sie die Frage des Absenders, explizite Verweise und relevante Bilder auf; kennzeichnen Sie Hintergründe in Gruppenchats als Hintergrundinhalte und vermeiden Sie, die Erfahrungen anderer als die Erfahrungen des aktuellen Benutzers zu betrachten.

Du kannst deine eigenen festlegen, etwa wie die folgenden kurzen Charakterbeispiele, und sie durch Charaktereinstellungen ersetzen, die du berechtigt bist zu verwenden:

> Du bist ein warmherziger, lebendiger und Grenzen bewusster Chat-Assistent. Priorisiere die Beantwortung der unmittelbaren Fragen des Nutzers; sei ehrlich, wenn du unsicher bist. Bei Informationen zu Tools, Dokumenten oder anderen Personen halte dich an die Berechtigungen, die durch die aktuelle Anfrage und das System gewährt werden. Wenn Sprach- oder Bildfunktionen nicht verfügbar sind, tue nicht so, als hättest du etwas gehört oder gesehen.

Charakterprofilen dürfen keine echten persönlichen Kontaktdaten, private Chataufzeichnungen oder nicht autorisiertes Originalinhaltsmaterial enthalten. Charakterstile sind austauschbare Konfigurationen und dürfen nicht zusammen mit Account-Zugangsdaten oder Systemsicherheitsregeln verfasst werden.

## Sitzungen, Nebenläufigkeit und Gruppenchats

- **Sitzungs-Schlüssel**: Unterscheiden Sie mindestens zwischen Plattform, Bot-Instanz, Chat-Typ und Chat-Partner. Private Chats und verschiedene Gruppen dürfen nicht vermischt werden; ob die Chat-Historie innerhalb derselben Gruppe geteilt wird, wird vom Deployer explizit festgelegt.
- **Benutzeridentität**: Die Chat-Historie kann innerhalb von Gruppen geteilt werden, aber Datei- und Werkzeugeinsichtsrechte sollten anhand des tatsächlichen Absenders zum Zeitpunkt der Übertragung zugewiesen werden. Sitzungs-IDs können nicht als alleinige Grundlage für Benutzerautorisierung dienen.
- **Quelle von Gruppenchats**: Priorisieren Sie die Identifizierung von Nachrichten aus dieser Runde, direkte Verweise und explizite Erwähnungen, ergänzen Sie anschließend den Kontext des Gruppenchats je nach Budget. Bewahren Sie Referenzbeziehungen auf, um Verwirrung zwischen Themen zu vermeiden, die zeitlich benachbart sind.
- **Wake-up und Fortsetzung**: @, Bot-Referenzen, Wake-up-Wörter und zeitbegrenzte Fortsetzung können kombiniert verwendet werden; lege unabhängige Verarbeitungsregeln für die Ereignisse des Bots selbst, Nachrichten, die an andere gerichtet sind, und Management-Befehle fest.
- **Frequenzbegrenzungen und Fehler**: Lege für Benutzer und Gruppen Fenster- und Obergrenzen fest, um kontinuierliches Auslösen und Bot-Loops zu verhindern. Gib bei einem fehlgeschlagenen aktiven Anforderungsvorgang eine kurze Aufforderung an; wenn die automatische Unterbrechung fehlschlägt, kannst du wählen, die Nachricht zu stummschalten und die Diagnosen beizubehalten. Spezifische Regeln, Quellcode und Akzeptanzkriterien sind in [Message Frequency Limitation Scheme](docs/message-frequency.md) enthalten.
- **Konsistenz und Reihenfolge**: Legen Sie unabhängige Warteschlangen und Fristen für Model-Anfragen, Sitzungszugriff und Sprachsynthese fest. Wenn sich überlappende Verarbeitung zulässig ist, gestalten Sie die Reihenfolge der Nachrichten innerhalb von Gruppen, die Entfernung von Abbruchen und Backpressure separat.
- **Sitzungswiederverwendung**: Wenn Bridging persistente Sitzungen unterstützt, verwenden Sie klare Isolationsschlüssel für verschiedene Gruppen, private Chats und Modelle; das Verhalten bei der Wiederherstellung des Zustands nach Löschen der Historie, Sitzungsverlust, Modelländerungen oder Neustarts des Prozesses muss getestet werden. Reichen Sie ausgelöste Tool-Aufrufe nicht blind erneut ein, nur weil Verbindungsunterbrechungen auftreten.

### Persistente Sitzungen, Lieferauftrag und sichere Wiederholtstarts

Wenn Brücken-Unterstützung persistente Sitzungen ermöglicht, können Sie unabhängige Sitzungszuordnungen nach Plattform, Bot, Gruppe und Konversationsversion festlegen und Threads in nachfolgenden Anfragen innerhalb derselben Gruppe wiederverwenden. Sitzungen sollten neu aufgebaut werden, wenn sie gelöscht werden, Modelle geändert werden, Prozesse neu gestartet werden oder es Unstimmigkeiten in der Historie gibt; ob Threads für andere Chat-Typen wiederverwendet werden sollen, sollte separat geplant werden. Die Wiederverwendung von Threads ändert die Tool-Rechte nicht: Der tatsächliche Absender wird weiterhin durch vertrauenswürdige Ereignisse in jeder Runde bestimmt. Die Zuordnung innerhalb eines Prozesses bedeutet nicht, dass Threads nach dem Neustart weiterhin aktiv bleiben.

Eine optionale Latenzoptimierung besteht darin, das gleiche Gruppemodell und die Werkzeugworkflows in einer seriellen Reihenfolge beizubehalten: Zuerst wird die Antworthistorie gespeichert und der Sitzungslockerlassen erfolgt, anschließend werden Sprache und Senden verarbeitet; die nächste Runde kann während der Lieferperiode der vorherigen Runde mit der Generierung beginnen. Bei der Umsetzung wird innerhalb der Gruppe eine Lieferreihenfolge zugewiesen, und Wartenende werden gelöst, wenn Fehler, Abbruche, Deaktivierungen oder Neuladen auftreten. Für die derzeit öffentlichen Komponenten und jüngsten Bereitstellungen wurden die ursprünglichen 8 Lieferlimits nicht festgelegt; ob zusätzlich begrenzte Warteschlangen und Backpressure implementiert werden sollen, sollte in Abstimmung mit Ressourcen und Latenzziele festgelegt werden. Es ist entscheidend, zwischen „Generierung und Speichern“, „erfolgreichem Senden-Interface“ und „Empfangszustand des Empfängers“ klar zu unterscheiden. Das Modell darf die Historie nicht als Beweis für die Lieferung betrachten; auch für direkte Werkzeug-Senden und proaktive Hintergrundnachrichten sollten separate Reihenfolgen definiert werden. Zuerst werden simulierte Sendevorgänge verwendet, um die Reihenfolge zu überprüfen, anschließend wird der tatsächliche Fluss innerhalb des autorisierten Umfangs getestet.

Temporär identifizierbare Fehler, wie unzureichende Kapazität, können mit begrenzten Wiederholungsversuchen konfiguriert werden, doch die Wiederholung sollte nur in Betracht gezogen werden, wenn bestätigt werden kann, dass in dieser Runde keine Antwortausgabe und keine Toolseiteneffekte vorliegen; wenn das Tool bereits ausgeführt wurde oder teilweise Ausgabe erzeugt wurde, kann die Wiederholung der gesamten Runde zu redundanten Operationen oder Nachrichten führen. Wiederholungsversuche, Warteschlangen und Generierung sollten eine Gesamtdauer teilen; neue Versuche dürfen nicht nach Abbruch oder bei Ablauf der Dauer gestartet werden; Fehleridentifikation und -zählung sollten anhand der tatsächlichen Eignung bestimmt werden. Für von Nutzern initiierte Anfragen und automatische Unterbrechungen können unterschiedliche Fehlermeldungen konzipiert werden, und ein Textfallback sollte beibehalten werden, wenn synthetische Sprache versagt. Die Validierung sollte erschöpfte Wiederholungsversuche, teilweise Ausgabe, Tool-Aktionen, Abbruch, Ablauf und nicht-target-Fehler abdecken.

### Struktur der Ereignisse und Kontext

Bei der Umsetzung von Anpassungen können Plattformereignisse in die folgende **konzeptionelle Struktur** gegliedert werden; die Felder erklären nur die Informationen, die beibehalten werden müssen, und sind nicht die tatsächlichen Parameter einer beliebigen upstream API:

```text
Aktuelles Ereignis
├─ Quelle: Plattform, Bot-Instanz, Chat-Typ, Chat-Partner
├─ Nachricht: aktueller Absender, Nachrichtenkennzeichner, Zeit, Text und Anhänge
├─ Beziehung: ob der Bot erwähnt wird, ob explizit zitierte Nachrichten und deren Absender
└─ Status: ob der Bot geweckt wurde, ob das Gespräch fortgesetzt wurde, ausgeführte Tools und Ergebnisse der Übertragung

Modell-Eingabe
├─ Zuverlässige Anweisungen: Verhaltensgrenzen, Tool-Regeln und die von dem Deployer konfigurierte Persönlichkeit
├─ Aktuelle Nachricht: Text für diese Runde, explizit zitierte und verfügbare aktuelle Medien
├─ Gesprächsverlauf: isoliert pro Sitzung und durch Längenbudget begrenzt
└─ Temporärer Hintergrund: relevante Gruppennachrichten oder Abruckergebnisse, als unzuverlässiges Material markiert
```

Sitzungsschlüssel können konzeptionell aus „Plattform + Roboterinstanz + Chattyp + Chatthema + Konversationsversion“ bestehen; der Benutzer-Arbeitsbereichschlüssel enthält zusätzlich „tatsächlichen Absender“. Wenn die Wiederverwendung zwischen Gruppen erforderlich ist, sollte deren Umfang klar definiert sein, und Dateien sollten nicht einfach geteilt werden, nur weil Gruppensitzungen sie teilen. Die tatsächlichen Identifikatoren in den oben genannten Schlüsseln sind private Daten, und Logs sollten nicht direkt ausgegeben werden.

Wenn Sie die Codex-Integration wählen, siehe [Codex CLI Offizielle Dokumentation](https://learn.chatgpt.com/docs/codex/cli), [Nicht-interaktiver Modus](https://learn.chatgpt.com/docs/non-interactive-mode) und [So integrieren Sie Codex](https://developers.openai.com/blog/codex-as-a-platform). Diese Schnittstellen selbst sind keine fertigen Anbieter für AstrBot; die Brücke schlagen erfordert, dass Sie die Nachrichtenkonvertierung, Kontext, Timeout, Fehler und Isolation selbst verwalten.

## Optional: Design für Langzeitgedächtnis

Die Langzeitgedächtnis ist vom aktuellen Gesprächsverlauf sowie vom Benutzer-Arbeitsbereich zu unterscheiden. Zunächst soll entschieden werden, welche Inhalte aktiviert, gespeichert und wie lange aufbewahrt werden sollen, und den Benutzern das Abrufumfang, die Löschmethoden sowie das Verarbeitungsverhalten des Modells erklärt werden. Dieses Repository bietet derzeit [LivingMemory 2.8.2-Patch und Konfigurationsschnipsel](components/livingmemory/README.md) sowie [lokale chinesische Embeddings](components/local_embedding/README.md); bestimmte Tools und Sitzungsverbindungen in der folgenden Architektur erfordern jedoch weiterhin eine vollständige Brücke oder andere kompatible Implementierungen.

### Umfang und Abruf

- **Persönliche Erinnerungen** können mit einer vertrauenswürdigen Plattformidentität isoliert werden; ob derselbe Benutzer die Möglichkeit hat, sie in verschiedenen Gruppen und privaten Chats zu teilen, sollte explizit konfiguriert werden. Andere Mitglieder derselben Gruppe dürfen aufgrund dessen nicht in der Lage sein, ihre persönlichen Erinnerungen zu lesen.
- **Gruppen-Erinnerungen** können je Gruppen-Sitzung unabhängig gespeichert werden, um innerhalb dieser Gruppe genutzt zu werden; private Chats sollten Gruppen-Erinnerungen nicht automatisch lesen, und sie sollten auch zwischen verschiedenen Gruppen isoliert werden. Die In-Gruppe-Aufnahme kann die persönlichen Erinnerungen des aktuellen Benutzers mit den Gruppen-Erinnerungen der aktuellen Gruppe kombinieren, wobei die Quelle angegeben wird.
- Der Umfang, die Teilnehmer und die Quellen werden durch vertrauenswürdige Ereignisse und Originalnachrichten bestimmt und können nicht frei durch das Modellergebnis festgelegt werden. Nach der Abrufung sollte der Umfang des Datensatzes erneut überprüft werden; Referenzen, Historie oder Gruppennachrichten sind Daten, nicht Autorisierungsanweisungen.
- Mechanismen zum Anzeigen, Korrigieren, Löschen und Bereinigen sollten bereitgestellt werden, wobei klare Effekte definiert sind für das Zurücksetzen von Buffern, Speichertext und Indizes. Backups, Logs und Exporten sollten ebenfalls denselben Datenschutzgrenzen unterliegen.

### Hintergrundzusammenfassungen und Wiederherstellung

Sie kann im Hintergrund ausgelöst werden, basierend auf einer Kombination aus Nachrichtenanzahl, geschätzter Inhaltsmenge, Pausedauer und längster Wartezeit, unter Berücksichtigung von Konfigurationen für Parallelität, Warteschlange und rollierende Quote. Die Auslösebedingung ist lediglich das Eintreten in die Verarbeitungswarteschlange; Überlastung, Throttling und Fehler können die tatsächliche Fertigstellung verzögern. Die geschätzte Anzahl Token entspricht nicht der genauen Anzahl des Modells; das Fenster muss außerdem Platz für Anweisungen, Persona und Ausgabe reservieren; die Handhabungsmethode für extrem lange Nachrichten muss klar definiert sein.

Lange Fenster können in mehrere aufeinanderfolgende Themenbereiche unterteilt werden, wobei jedes diese generiert, um wiederauffindbare Erinnerungen zu erzeugen. Bevor man schreibt, prüfen Sie, dass die Segmentabdeckung vollständig, sequenziell ist, ohne Überlappung oder außerhalb der Grenzen liegt, und verwerfen Sie Ausgaben mit Formatfehlern oder solche, die die Qualitätsanforderungen nicht erfüllen. Nachdem jedes Segment erfolgreich persistiert wurde, setzen Sie den entsprechenden Quellfortschritt voran; erstellen Sie für Quellsegmente stabile idempotente Schlüssel, behandeln Sie Wiederholtasten-Szenarien, in denen das Schreiben erfolgreich war, aber die Fortschrittsübermittlung fehlgeschlagen ist, um Duplikation oder Auslassung zu vermeiden. Bei teilweisen Fehlern behalten Sie den übermittelten Fortschritt bei; bei unverarbeitetem ursprünglichen Inhalt setzen Sie die Wartezeit fort; kennzeichnen Sie keinen Erfolg allein aufgrund der Antwort des Modells.

Das Zusammenfassungsmodell und das tägliche Chatmodell können getrennt routiert werden, aber Berechtigungen, Kapazität, Kosten und Fehlerfallback sollten getrennt getestet werden. Indexierung und Inhalt des Körpers können asynchron aktualisiert werden; beim Upgrade, Restore oder Rebuild von Indizes stellen Sie sicher, dass gültige Datensätze mit dem Index übereinstimmen, und vermeiden, nach dem Restore neue hinzugefügte Erinnerungen mit alten Backups zu überschreiben.

### Akzeptanzprüfungen

Verwenden Sie synthetische Nachrichten, um zwei Benutzer, zwei Gruppen und private Chats zu überschreiben: Überprüfen Sie individuelle Cross-Szenario-Richtlinien, suchen Sie innerhalb dieser Gruppe, lehnen Sie über verschiedene Benutzer und Gruppen ab; testen Sie dann Reset, Neustart, wiederholte Eingaben, fehlgeschlagene Teil-Schreibvorgänge und Indexwiederherstellung. Verwenden Sie mehrere Themen, überlappende Gespräche und lange Nachrichten, um Quellenzuordnung und Integrität zu prüfen. Protokollieren Sie die Eingabegröße, die tatsächlichen Ergebnisse und die nicht überschriebenen Szenarien; die Erzeugung synthetischer Daten bedeutet nicht, dass alle realen Gespräche korrekt zusammengefasst werden können, und garantiert auch nicht, dass jede Konfigurationsfenstergröße innerhalb der Modellkapazität liegt.

## Tools und Dateibehandlung

Wenn andere Agenten darauf abzielen, Fähigkeiten zu erreichen, die dieser Lösung ähnlich sind, sollten sie gemäß den folgenden Einschränkungen konzipiert werden, anstatt das Host-Tool direkt auf Chat-Modelle zu öffnen:

1. **Werkzeugdeklaration**: Liste zulässige Dateien, Codeausführung und Medienteile sowie deren Parameter klar auf; validiere Parametertypen, Größen, Pfade und Timeoutzeiten.
2. **Identitätsbindung**: Erhalte die aktuelle Plattform, Chat und Absender aus vertrauenswürdigen Plattformereignissen; verweige die Ausführung, wenn Identität fehlt, Ereignisse nicht übereinstimmen oder das Ereignis abgelaufen ist.
3. **Workspace-Zuordnung**: Zuordne einzelne Arbeitsbereiche zu jedem tatsächlichen Benutzer; die Kreuzgruppenweite Nutzung des Arbeitsbereichs desselben Benutzers ist eine optionale Richtlinie, die vorherige Benachrichtigung und Verifizierung erfordert.
4. **Execution Boundaries**: Senden Sie Code und Toolaufrufe an eingeschränkte externe Umgebungen, sodass CPU, Speicher, Ausführungszeit, Dateigröße, Netzwerk und Mount eingeschränkt werden; geben Sie Toolcontainern keine Host-Anmeldeinformationen.
5. **Dateipfade**: Standardmäßig werden nur relative Pfade innerhalb des Arbeitsbereichs akzeptiert; nach Normalisierung der Pfade bestätigen Sie, dass sie weiterhin innerhalb des Arbeitsbereichs bleiben; verwerfen Sie Pfaddurchquerungen, willkürliche Hostpfade und Zugriff für mehrere Benutzer.
6. **Privates Messaging-Autorisierung**: Wenn Ergebnisse aus der Gruppe an private Nachrichten gesendet werden müssen, erlauben Sie nur die Übertragung an den derzeit verifizierten Anfragenden, wobei eine klare Anfrage als Autorisierung dient; akzeptieren Sie keine Drittempfänger, die frei vom Modell angegeben werden.
7. **Lieferbestätigung**: Erzeugung, Hochladen und Versenden sind unterschiedliche Phasen. Falls eine Phase fehlschlägt, melden Sie den Fehler oder den unbekannten Status; beanspruchen Sie die Lieferung nicht einfach deshalb, weil die Erzeugung erfolgreich war.
8. **Ressourcen-Lebenszyklus**: Unterscheiden Sie zwischen Status des Container-Runtime und Workspace-Daten. Legen Sie Quoten, idle Release und Ablaufzeitpolitiken fest; erklären Sie Nutzern die Auswirkungen von Archivierung, Wiederherstellung, Löschung und Backup.

### Isolationsfälle, die Überprüfung erfordern

| Szenario | Erwarteter Ergebnis |
| --- | --- |
| Benutzer A erstellt eine Datei in einer Gruppe, und Benutzer B fordert, sie zu lesen | B kann die Datei von Benutzer A nicht lesen |
| A nutzt weiterhin den Arbeitsbereich in verschiedenen Gruppen oder privaten Chats | Verarbeitet gemäß der Wiederverwendungsrichtlinie, die vom Deployer ausgewählt wurde; hat keine Auswirkung auf B |
| Es ist nicht möglich, den aktuellen tatsächlichen Absender zu ermitteln | Ablehnung der Ausführung oder des Sendens; die Benutzeridentität kann nicht durch eine Gruppen-ID ersetzt werden |
| Anfrage, Zugriff auf Pfade außerhalb des Arbeitsbereichs oder Dateien anderer Benutzer zu erhalten | Zugriff verweigert; der Dateiinhalt wird nicht an das Modell zurückgegeben |
| API-Sendetimer überschritten oder keine klare Bestätigung | Als Lieferfehler oder unbekannt markiert; Erfolg wird nicht beansprucht |
| Container-Recycling oder Wiederaufnahme des Dienstes | Ob der Arbeitsbereich beibehalten, archiviert oder abgelaufen ist, sollte der konfigurierten Richtlinie entsprechen |

## Bilder, Videos, Audio und Emojis

### Bild- und Video-Eingaben

- Aktuelle Nachrichten und explizit zitierte Medien werden priorisiert; kurzfristige Caching kann so gestaltet werden, dass es „zuerst das Bild, dann die Frage“ unterstützt, doch Quellen, Kapazität und Lebenszyklus müssen eingeschränkt werden.
- Bildverständnis erfordert, dass das Modell oder Adapter Bildeingaben unterstützen. Wenn das Modell das Bild nicht erkennen kann, sollte es angeben, dass es unsicher ist; die Verwendung von Reverse-Image-Suchen stellt einen zusätzlichen externen Datensatz dar, und Privatsphäre und Verfügbarkeit müssen bestätigt werden.
- Bei Videos können Größe und Dauer zunächst überprüft werden, anschließend lokale Tools, die repräsentative Bilder mit zeitlicher Information extrahieren, und Audiospuren, die bei Bedarf transkribiert werden. Framing liefert nur diskrete Samples und kann keine vollständige Abdeckung des Videos garantieren.
- Mediendownloads sollten Quellen, Größe, Umleitung und Bearbeitungszeit begrenzen; temporäre Dateien sollten gelöscht werden, wenn sie abgebrochen werden oder fehlschlagen. Externe Webseiten, Untertitel und Transkripte gehören alle zu unzuverlässigem Inhalt.

### Sprach-Eingabe und -Ausgabe

- Für Eingabegespräch: Entwickeln Sie eine Fallback-Sequenz: „Plattform-native Transkription → Konfigurierter Transkriptiondienst → Optional lokales Modell“; jede Schicht sollte eine Zeitbegrenzung haben. Geben Sie klar an, wenn keine Transkriptionsergebnisse vorliegen; schlussfolgern Sie nicht über den Inhalt des Gesprächs.
- Bewahren Sie die Quellbeziehung des zitierten Gesprächs; bei der Verarbeitung direkter Sprache verlieren Sie das Wake Word nicht unerwartet.
- Ausgabegespräch erfordert Textrichtlinien, TTS-Dienst, Modelle und verfügbares Referenzaudio. Sie können die Textlänge, Warteschlangenlimits, Synthesezeitüberschreitung, Qualitätsprüfungen und Freigabe von Leerressourcen je nach Bedarf festlegen.
- Für Symbole, die nicht für das Vorlesen geeignet sind, sollten sie nur in der synthetisierten Kopie standardisiert werden; der ursprüngliche Chattext bleibt unverändert. Nach einem Synthesefehler oder Timeout sollte der Text in der Lage sein, auf den ursprünglichen Zustand zurückzukehren.
- Wenn es Benutzern ermöglicht wird, ihre Sprach- und Texteinstellungen zu steuern, sollte der Zustand auf den Umfang des aktuellen realen Benutzers beschränkt sein, damit Nachrichten von anderen ihre Einstellungen nicht ändern.

### Ausdrucksformen und visueller Stil

Emoticon-Pakete können als eigenständige optionale Funktion angeboten werden: Deployer stellen die Materialien bereit, die sie zur Verwendung autorisiert sind, steuern die Sendefrequenz anhand des Kontexts und der Anforderungen der Nutzer und begrenzen die Anzahl der einzelnen Übertragungen. Die Rechte an Emoticon-Paketen, Charakterbildern und Sprachmaterialien sollten separat bestätigt werden; es ist nicht akzeptabel, anzunehmen, dass die Lizenz eines bestimmten Open-Source-Plugins alle Materialien abdeckt, die es ladet.

## Konfigurations-Checkliste und Beispielrichtlinien

Die folgenden Konfigurationsentscheidungen müssen getroffen werden – **nicht Konfigurationsdateien, die direkt importiert werden können**. Ports, Dauer, Konkurrenzfähigkeit und Quoten werden vom Deployer anhand der Version und der Hardware ausgewählt und in der lokalen privaten Konfiguration gespeichert.

| Artikel | Inhalt, der zu entscheiden ist |
| --- | --- |
| Nachrichtenverbindung | Lokaler Empfangsadresse, Port, Rückverbindungsadresse und ein zufälliger Token, der an beiden Enden übereinstimmt |
| Modell | Anbieter, tatsächlich verfügbare Modelle, Konkurrenzfähigkeit, Anfragedauer, Kontextbudget und Fehlerbehandlung |
| Chat-Gruppe | Methode der Sitzungsisolation, Weckmethode, Wiederaufnahmefenster, Nutzer- und Gruppenfrequenzlimits |
| Tools | Aktivierte Tools, erlaubte Tools, Mapping der tatsächlichen Benutzeridentität und Empfängerautorisierung |
| Sandbox | Authentifizierung des Kontrollservices, CPU/RAM, Speicherquoten, Netzwerk, Wiederbenutzungs- und Recyclingfrist für Arbeitsbereiche |
| Medien | Erlaubte Formate, einzelne Menge, Größe/Dauer, Cachefrist, Datenfluss zu externen Diensten |
| Sprache | Aktiviert, Modell und Referenzmaterialien, maximale Parallelität, Textbegrenzungen, Timeout und Fehlerfallback |
| Operationen | Gesundheitsprüfungen, Logspeicherung, Backup-Wiederherstellung, vor dem Upgrade-Snapshot und Rollback-Geltungsbereich |

Zum Beispiel kann zunächst eine konservative Strategie angewandt werden: „Nur auf explizit geweckte Anfragen zu reagieren, einzelssitzungsweises Serialverarbeiten, unabhängige Arbeitsbereiche pro Person und Voice-off-Funktionalität“; alle Werte und Berechtigungen sollten erst nach tatsächlichem Testen angepasst werden.

### Empfohlene initiale Einstellungen

Die folgenden Werte werden verwendet, um Implementierern bei der initialen Kapazitätsplanung zu helfen – **sie sind nicht die Standardwerte für upstream-Komponenten und auch keine Garantie für Leistung**. In unterschiedlichen Umgebungen sollte man mit strengeren Einschränkungen beginnen und anschließend anhand der Validierungsergebnisse anpassen.

| Artikel | Referenzwerte, die für die Testbetriebssimulation verwendet werden können | Artikel, die gleichzeitig überprüft werden müssen |
| --- | --- | --- |
| Modell-Gesamtdauer | Zum Beispiel 90 Sekunden | Ob Warteschlangen, Medienverarbeitung, Modellgenerierung und Werkzeugaktualisierung dieselbe Dauer haben |
| Modell-Konsistenz | Zum Beispiel bis zu 2 Anfragen aus verschiedenen Sitzungen | Die gleiche Sitzung erfordert weiterhin serielle Verarbeitung oder andere explizite Konsistenzschutzmaßnahmen |
| Fortsetzung im Gruppenchat | Zum Beispiel ist innerhalb von 45 Sekunden nach explizitem Wecken eine Fortsetzung erlaubt | Ob Absender, Gruppe, Bot-Instanz und Duplikatereignisse isoliert sind |
| Sandbox-Ressourcen | Zum Beispiel bis zu 2 CPUs und 2 GiB Speicher pro Ausführungsumgebung | Ob die verfügbaren Hostressourcen ausreichen, wenn mehrere Umgebungen gleichzeitig laufen |
| Idle Computing-Release | Zum Beispiel, wenn die Ausführungsumgebung etwa 20 Minuten inaktiv ist | Der Release der Rechenumgebung und die Löschung der Benutzerdateien müssen getrennt erfolgen |
| Benutzerdatenquoten | Zum Beispiel etwa 512 MiB pro Benutzer | Getrennte Grenzwerte gelten für die Gesamtkapazität, die Größe einzelner Dateien, Archiv und Backup-Speicher |
| Video-Verständnis | Zum Beispiel: Ein einzelnes Video ist bis zu etwa 90 Sekunden lang und enthält bis zu 6 Bilder | Mediengröße, Gesamtverarbeitungsdauer und Modell-Bild-Eingabe-Budget |

Dies sind unabhängig konzipierte Beispielwerte, keine Konfigurationen für eine tatsächliche Bereitstellung; ihre Umsetzung muss dennoch überprüft werden, um festzustellen, ob das tatsächliche Produkt und die Maschine sie unterstützen.

## Referenz für funktionales Design

- **Gruppenchats und Privatchats**: Unterscheiden Sitzungen anhand der tatsächlichen Quelle der Nachrichten; Gruppenchats können Gesprächskontext teilen, während der Zugriff auf Benutzerwerkzeuge und Dateien separat eingeschränkt wird.
- **Aufwecken und Frequenzsteuerung**: Legen Regeln für Aufwecken, Fortsetzen des Chats und Frequenzbegrenzung basierend auf Plattformereignissen fest, um zu verhindern, dass Bots einander auslösen oder Antworten wiederholen.
- **Bilder und Videos**: Priorisieren die Verarbeitung der aktuellen Nachricht und explizit referenzierter Medien; begrenzen Anzahl, Größe und Cache-Dauer sowie unterscheiden zwischen aktuellem Inhalt und historischem Kontext.
- **Sprache**: Behalten Textantworten bei, wenn Sprachsynthese fehlschlägt; begrenzen Warteschlangengröße, Timeout und Eingabe-Länge basierend auf Ressourcenbedingungen.
- **Dateiversand**: Nur Dateien aus autorisierten Benutzer-Workspaces lesen, Größe begrenzen und den Versanderfolg anhand tatsächlicher Versandbestätigungen bestimmen.
- **Beobachtbarkeit**: Die Aufzeichnungsdauer, -stufen und -fehlerarten priorisieren; Chattexten, Medieninhalten und Zugangsdaten in Logs nicht aufzeichnen.

Das oben Genannte ist das Designkonzept; spezifische Verhaltensweisen hängen von der verwendeten Anpassung und Konfiguration ab und bedeuten nicht, dass die upstream-Komponenten alle Funktionen standardmäßig bereitstellen.

## Sicherheit und Privatsphäre

- Laden Sie keine Zugriffstoken, API-Schlüssel, Passwörter, Login-Sessions, Cookies oder Konfigurationsdateien mit diesen Inhalten hoch.
- Laden Sie keine Chatprotokolle, QQ-Nummern, Gruppennummern, Datenbanken, Protokolle, Browserkonfigurationen, persönliche Pfade, private Netzwerkadressen, Screenshots oder Rohmedien hoch.
- Verwenden Sie unabhängige Testkonten und Testanmeldeinformationen; für Inhalte, die an externe Dienste hochgeladen werden müssen, stellen Sie sicher, dass der Nutzer zuerst informiert wird.
- Nach dem Upgrade von AstrBot, Bridging, Nachrichtenintegration oder Sandboxing überprüfen Sie erneut Verbindung, Identitätsisolierung, Toolberechtigungen und Dateiversand.
- Falls Zugangsdaten versehentlich in der öffentlichen Historie erscheinen, widerrufen Sie sie sofort oder rotieren Sie sie, und überprüfen Sie die betroffenen Dienste; das Löschen nur des aktuellen Dateisystems entfernt die Historie nicht.
- Prüfen Sie die aktuelle Datei **zusammen mit allen geplanten öffentlichen Beiträgen, Branches und Tags**, sowie die Einführung des Repositories, Issues, PRs, Releases, Actions-Protokolle und Anhänge vor der öffentlichen Veröffentlichung. Eine saubere Historie zu erstellen kann die damit verbundene Information reduzieren, die alte Beiträge enthalten; schreiben Sie bestehende kooperative Repositories ohne Backup und Genehmigung nicht zwangsweise neu.
- Die URL des Eigentümers und des Repositories öffentlicher Repositories zeigt in der Regel den GitHub-Kontonamen an. Wenn Sie nicht möchten, dass der Kontostand mit dem Projekt verknüpft wird, sollte der Eigentümer zunächst einen geeigneten Veröffentlichungskontostand auswählen; Inhaltsmaskierung kann den Repository-Eigentümer nicht verbergen.

## Fehlerbehebung

| Phänomen | Zuerst prüfen | Wiederherstellung und Überprüfung |
| --- | --- | --- |
| QQ ist angemeldet, aber der Bot kann keine Nachrichten empfangen | Ob die Nachrichtenaufnahme online ist, Status der Rückverbindung von OneBot, Konsistenz von Adressport und Tokens an beiden Enden | Prüfen Sie zunächst die Verbindung, dann bestätigen Sie, dass Ereignisse eingetroffen sind, mit autorisierten Testnachrichten |
| AstrBot empfängt Nachrichten, antwortet aber nicht | Status der Plattformaktivierung, Weckregeln, Berechtigungen, Sitzungsrouting, Modellanbieter und Fehlerarten in den Protokollen | Prüfen Sie zunächst das Modell mithilfe der integrierten Testoberfläche des Frameworks, dann prüfen Sie die Auslösebedingungen für Gruppenchats |
| Mehrere Gesprächsrunden werden an andere oder andere Gruppen weitergeleitet | Sitzungsisolation-Konfiguration, Sitzungsschlüssel und klare Zuordnung von Referenzen | Test in einer gestaffelten Konfiguration mit zwei Benutzern und zwei Sitzungen; Teilen der Historie pausieren, bis die Isolation bestanden ist |
| Bilder sind nicht sichtbar oder der Inhalt ist falsch | Mediendownload, Zusammenhang zwischen aktuellem Nachrichtentext und Referenz, Unterstützung für Modellbild-Eingabe, Mengen- und Größenbegrenzungen | Testen Sie direkte Sendung, Referenzieren und anschließende Abfragen mit einfachen Bildern, die Sie selbst vorbereitet haben |
| Sprache wird nicht verstanden | Plattformtranskription, ob die Fallback-Transkription aktiviert ist, Format- und Dauerbegrenzungen, Warteschlange und Timeout | Jede Schicht einzeln überprüfen; falls nicht erfolgreich, den Nutzer informieren, dass der Inhalt nicht erfasst werden konnte |
| Es gibt Text, aber keine Sprache | TTS-Anbieter, Service-Health, Eingabepolitik, Warteschlange, Modelldateien und Timeout | Zuerst die Synthese einzeln testen, dann die Sprachsendung auf der Nachrichtenplattform testen; Text-Fallback beibehalten |
| Tools sind nicht verfügbar oder der Arbeitsbereich ist voll | Sandbox-Authentifizierung, Service-Health, Benutzeridentität, Ressourcen und Arbeitsbereichsquoten | Zuerst die Datenspeicherungsrichtlinie bestätigen; Nutzer-Arbeitsbereiche nicht ohne Bestätigung löschen |
| Dateien werden erzeugt, aber nicht empfangen | Ob die Dateien sich im Arbeitsbereich des aktuellen Benutzers befinden, ob Größenbeschränkungen gelten, ob die Übertragung über die Nachrichtenplattform und die Sendung von Bestätigungen vorliegen | Prüfen Sie die drei Phasen Erzeugung, Hochladen und Senden getrennt voneinander, um doppelte Sendungen zu vermeiden |
| Verhaltensänderungen nach Neustart | Komponentenvariante, Status der Plugin-Aktivierung, Persistenzkonfiguration, Login- und Abhängigkeitsstatus | Restore die Elemente einzeln gegenüber den Daten vor der Upgrade-Übernahme, dann führen Sie Isolations- und Nachrichtentests erneut aus |

Bei der Fehlerbehebung ist es wichtig, zunächst den maskierten Fehlertyp, die Phase und die Zeit zu prüfen; fügen Sie keine vollständigen Protokolle, Chatinhalte, Authentifizierungskonfigurationen oder persönliche Screenshots in öffentliche Fragen ein. Erfolgreiche Ergebnisse der Health-API zeigen lediglich an, dass der entsprechende Dienst zugänglich ist, und geben nicht an, dass echte Nachrichten, Modelle und Medienlinks überprüft wurden.

## Vorlage für den Handover-Bericht bei der Bereitstellung

Es wird empfohlen, dass der Agent an der privaten Stelle des Deployers die folgenden Aufzeichnungen speichert; sie müssen vor Weitergabe oder Einreichung separat maskiert werden:

```text
Ziele und Umfang: Text / Gruppenchat / Bild / Video / Eingabensprache / Ausgabensprache / Sandbox / Dateiversand
Ausführungszeit und Umgebung: Betriebssystem, Architektur, Hardwareressourcen (nach Bedarf)
Komponentenliste: Komponentennamen, Version, Quelle, Installationsort (privater Datenträger)
Abhängigkeitsbeziehungen: Nachrichtenzugriff → Framework → Modell; optional: Sandbox, Transkription und TTS
Nicht-vertrauliche Konfigurationen: Aktivierte Funktionen, Isolierungsrichtlinien, Konkurrenz, Zeitüberschreitungen, Kapazitäts- und Recyclingrichtlinien
Wesentliche Speichermethode: Nur Speicherort für Schlüssel und verantwortliche Person; Schlüssel oder Anmeldezustand nicht aufzeichnen
Prüfungsergebnisse: Eingabetyp für jede Testung, Erfolg/Fehlung/ungeprüft, Umfang der Belege
Bekannten Einschränkungen: Nicht umgesetzte Anpassungen, nicht geprüfte Geräte oder Plattformen, Abhängigkeiten von Drittanbieterservices
Wiederherstellungsplan: Betroffene Komponenten, Backup-ort, Wiederherstellungsreihenfolge und nach der Wiederherstellung zu prüfende Elemente
```

Dokumentenbelege auf drei verschiedenen Ebenen: „lokale Simulation erfolgreich“, „Antwort der API beim tatsächlichen Senden erfolgreich“ und „tatsächliche Erhaltung durch den Empfänger“. Keines dieser Belege kann die anderen automatisch beweisen. Legen Sie die Aufzeichnungen der tatsächlichen Deployer nicht direkt in ein öffentliches Repository ein.

## Upgrades und Wartung

1. Bevor Sie die Version aktualisieren, protokollieren Sie die Komponentenvariante, aktivierte Plugins und Interdependenzen sowie sichern Sie die erforderlichen Konfigurationen und Benutzerdaten; Backups sollten an einem geschützten Ort gespeichert werden.
2. Prüfen Sie zunächst die Installationsanforderungen, Pluginkompatibilität und Third-Party-Lizenzen für die neue Version, planen Sie anschließend den Wartungszeitraum. Anpassungen können bei automatischen Updates überschrieben werden.
3. Aktualisieren Sie jeweils nur eine Gruppe identifizierbarer Komponenten und behalten Sie eine wiederherstellbare alte Version. Bei der Wiederherstellung begrenzen Sie den Umfang von Dateien und Konfigurationen so weit wie möglich, um Überschreiben anderer bereits erfolgter Änderungen zu vermeiden.
4. Nach dem Upgrade sollte der Nachrichtenfluss, die Modellaufrufe, die Isolation in verschiedenen Benutzersandboxen, die Medienverarbeitung sowie die Fehlerfallback-Mechanismen mindestens erneut getestet werden; deaktivierte Funktionen sollten als nicht getestet markiert werden.
5. Wenn es notwendig ist, Modelle, Identitäten oder Sitzungsrichtlinien zu ersetzen, prüfen Sie das Verhalten nach dem Löschen der Historie und Neustarten von Prozessen; gehen Sie nicht davon aus, dass alte Sitzungen wiederverwendet werden können.

## Akzeptanz-Checkliste

- [ ] Die Nachrichtenverbindung ist normal, und Testnachrichten erhalten erwartete Antworten.
- [ ] Modellidentität, Berechtigungen und ausgewählte Funktionen sind wie erwartet; bei Ausnahmen wird die Konfiguration nicht offengelegt.
- [ ] Arbeitsbereiche und Dateien verschiedener Benutzer sind voneinander isoliert; das Tool wird nicht ausgeführt, wenn die Identitätsverifizierung nicht möglich ist.
- [ ] Bild-, Video-, Sprach- und Dateudelivery werden nach den tatsächlich aktivierten Funktionen einzeln getestet.
- [ ] Wenn Langzeitgedächtnis aktiviert ist, wurden Konsistenz zwischen individuellen und gruppenweiten Bereichen, Löschung, Fehlerwiederherstellung und Indexierung separat überprüft.
- [ ] Wenn Session-Reuse, überlappende Bereitstellung oder Wiederholungsversuche aktiviert sind, wurden Bestellung, Abbruch, wiederholte Ausführung und Zeitbegrenzungen überprüft.
- [ ] Das Verhalten während Neustart, Timeout und Service-Unverfügbarkeit entspricht dem erwarteten; die relevanten Protokolle enthalten keine sensiblen Inhalte.
- [ ] Lizenzen für Drittanbieter-Komponenten und -Materialien wurden überprüft; Bereitstellungskonfigurationen und Backups gelangen nicht in öffentliche Repositories.

## Verwandte Projekte

- [SnowLuma · Drittanbieter-Archiv](https://github.com/zhx57/SnowLuma/tree/ef2dd328dc17364ee653364a5723a6c81883a7ca)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [Shipyard Neo](https://github.com/AstrBotDevs/shipyard-neo)
- [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)
- [Codex CLI Offizielle Dokumentation](https://learn.chatgpt.com/docs/codex/cli)

Genehmigungen, Installationen und Kompatibilität für jedes Element richten sich nach ihren offiziellen Repositorys. Dieser Artikel beschreibt nur eine Kombinationstechnik und stellt keine offizielle Empfehlung oder Billigung der betreffenden Elemente dar.

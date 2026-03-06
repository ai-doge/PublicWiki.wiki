<!-- lang-nav -->
🌐 [English](SSHPortForwarder-Support-Doc.md) · [العربية](SSHPortForwarder-Support-Doc.ar-SA.md) · **Deutsch** · [Español](SSHPortForwarder-Support-Doc.es-ES.md) · [Français](SSHPortForwarder-Support-Doc.fr-FR.md) · [Italiano](SSHPortForwarder-Support-Doc.it.md) · [日本語](SSHPortForwarder-Support-Doc.ja.md) · [한국어](SSHPortForwarder-Support-Doc.ko.md) · [Nederlands](SSHPortForwarder-Support-Doc.nl-NL.md) · [Português (BR)](SSHPortForwarder-Support-Doc.pt-BR.md) · [Русский](SSHPortForwarder-Support-Doc.ru.md) · [ภาษาไทย](SSHPortForwarder-Support-Doc.th.md) · [Türkçe](SSHPortForwarder-Support-Doc.tr.md) · [简体中文](SSHPortForwarder-Support-Doc.zh-Hans.md) · [繁體中文](SSHPortForwarder-Support-Doc.zh-Hant.md)

---
<!-- /lang-nav -->

# SSH Port Forwarder Support-Dokument

## Erste Schritte

SSH Port Forwarder (SSHPortForwarder) ist eine macOS-App, die SSH-Portweiterleitungen und SOCKS-Proxys erstellt. Sie konfigurieren Remote-Hosts, Ports und Authentifizierung (Passwort oder privater Schlüssel), starten dann eine Weiterleitung und erhalten einen lokalen Port oder SOCKS-Proxy, ohne das Terminal zu verlassen oder Ihre SSH-Konfiguration zu ändern. Die App kann in der Menüleiste laufen, um schnell zu starten/stoppen. Ihre Konfigurationen, Passwörter (in der Keychain) und der Zugriff auf Schlüsseldateien bleiben auf Ihrem Mac; die App lädt Ihre Daten nicht hoch.

## So starten Sie mit SSH Port Forwarder

1. Laden Sie die App herunter und installieren Sie sie (vom App Store oder Ihrem Vertriebskanal).
2. Starten Sie die App. Sie können das Hauptfenster zur Verwaltung von Konfigurationen oder das Menüleistensymbol für schnellen Zugriff verwenden.
3. Fügen Sie eine Weiterleitungskonfiguration hinzu oder wählen Sie eine aus:
   - Geben Sie einen Namen, Remote-Host, SSH-Port (Standard 22) und Benutzernamen ein.
   - Wählen Sie **Passwort** oder **Privater Schlüssel** für die Authentifizierung. Wenn Sie einen privaten Schlüssel verwenden, nutzen Sie die Schaltfläche **Durchsuchen** neben dem Schlüsselpfad, um Ihre Schlüsseldatei auszuwählen (erforderlich, damit die App unter Sandbox darauf zugreifen kann).
   - Wählen Sie **SOCKS-Proxy** (lokaler SOCKS-Proxy) oder **Lokale Weiterleitung** (einen bestimmten Remote-Port auf einen lokalen Port weiterleiten) und legen Sie den lokalen Port (und für Lokale Weiterleitung den Remote-Port) fest.
4. Verwenden Sie optional **Test**, um die SSH-Verbindung vor dem Start zu überprüfen.
5. Klicken Sie auf **Start**, um die Weiterleitung zu beginnen. Verwenden Sie das Menüleistensymbol, um Weiterleitungen schnell zu starten oder zu stoppen.
6. Speichern Sie Ihre Konfiguration, damit sie erhalten bleibt; wenn Sie ein Passwort verwenden, wird es in der System-Keychain gespeichert.

## Wichtig: Private Schlüsseldatei und erneute Auswahl

Wenn Sie die Authentifizierung mit **Privatem Schlüssel** verwenden und eine Schlüsseldatei in der App auswählen:

- Die App merkt sich den Zugriff auf diese Datei über ein System-Bookmark (Pfad + Dateiidentität).
- **Wenn Sie diese Schlüsseldatei löschen und dann eine neue Datei mit demselben Namen (oder Pfad) erstellen, zeigt die App weiterhin auf die alte Datei.** Das Bookmark kann ungültig werden oder auf die falsche Datei zeigen.
- **Sie müssen die Schlüsseldatei im Client erneut auswählen:** Öffnen Sie die Konfiguration, klicken Sie auf **Durchsuchen** neben dem Schlüsselpfad, wählen Sie die neue Schlüsseldatei aus und klicken Sie dann auf **Speichern**. Andernfalls kann die App die Verbindung möglicherweise nicht herstellen oder Berechtigungsfehler anzeigen.

## Fehlerbehebung

- **Verbindung oder Authentifizierung schlägt fehl**
  - Überprüfen Sie Remote-Host, SSH-Port und Benutzernamen.
  - Für Passwort-Authentifizierung: Stellen Sie sicher, dass das Passwort korrekt und gespeichert ist (Keychain).
  - Für privaten Schlüssel: Stellen Sie sicher, dass Sie den Schlüssel über **Durchsuchen** ausgewählt haben, das Schlüsselformat unterstützt wird (OpenSSH oder PEM) und wenn der Schlüssel eine Passphrase hat, geben Sie sie bei Aufforderung ein. Wenn Sie die Schlüsseldatei ersetzt haben (z.B. gelöscht und eine neue mit demselben Namen erstellt), wählen Sie die Schlüsseldatei in der App erneut aus und speichern Sie.

- **„Keine Berechtigung zum Lesen der Schlüsseldatei“ oder schlüsselbezogene Fehler**
  - Verwenden Sie die Schaltfläche **Durchsuchen**, um Ihre private Schlüsseldatei erneut auszuwählen, und speichern Sie dann. Dies ist auch erforderlich, nachdem Sie die Schlüsseldatei ersetzt haben (z.B. neuer Schlüssel mit demselben Pfad/Namen).

- **Lokaler Port wird verwendet**
  - Wählen Sie einen anderen lokalen Port in der Konfiguration oder stoppen Sie die Anwendung, die den aktuellen Port verwendet.

- **Weiterleitung startet nicht oder bleibt „verbindet“**
  - Führen Sie **Test** aus, um die SSH-Konnektivität zu überprüfen. Überprüfen Sie Firewall und Netzwerk. Stellen Sie sicher, dass der Remote-Host SSH erlaubt und, für Lokale Weiterleitung, dass der Remote-Port korrekt ist.

- **Menüleistensymbol oder Hauptfenster**
  - Die App kann nur mit dem Menüleistensymbol laufen. Verwenden Sie das Menü, um das vollständige Fenster für die Konfiguration oder zum Starten/Stoppen von Weiterleitungen zu öffnen.

## Feedback und Vorschläge

Wir schätzen Ihr Feedback und Ihre Vorschläge zur Verbesserung von SSH Port Forwarder.  
Wenn Sie Ideen oder Vorschläge haben, senden Sie diese bitte an **aidoge@yeah.net**.

Vielen Dank, dass Sie SSH Port Forwarder verwenden!
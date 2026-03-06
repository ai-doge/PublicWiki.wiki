<!-- lang-nav -->
🌐 [English](SSHPortForwarder-Support-Doc.md) · [العربية](SSHPortForwarder-Support-Doc.ar-SA.md) · [Deutsch](SSHPortForwarder-Support-Doc.de-DE.md) · [Español](SSHPortForwarder-Support-Doc.es-ES.md) · [Français](SSHPortForwarder-Support-Doc.fr-FR.md) · [Italiano](SSHPortForwarder-Support-Doc.it.md) · [日本語](SSHPortForwarder-Support-Doc.ja.md) · [한국어](SSHPortForwarder-Support-Doc.ko.md) · **Nederlands** · [Português (BR)](SSHPortForwarder-Support-Doc.pt-BR.md) · [Русский](SSHPortForwarder-Support-Doc.ru.md) · [ภาษาไทย](SSHPortForwarder-Support-Doc.th.md) · [Türkçe](SSHPortForwarder-Support-Doc.tr.md) · [简体中文](SSHPortForwarder-Support-Doc.zh-Hans.md) · [繁體中文](SSHPortForwarder-Support-Doc.zh-Hant.md)

---
<!-- /lang-nav -->

# SSH Port Forwarder Ondersteuningsdocument

## Aan de slag

SSH Port Forwarder (SSHPortForwarder) is een macOS-app die SSH-poortdoorverbindingen en SOCKS-proxies aanmaakt. Je configureert externe hosts, poorten en authenticatie (wachtwoord of privésleutel), start vervolgens een doorverbinding en krijgt een lokale poort of SOCKS-proxy zonder de terminal te verlaten of je SSH-configuratie aan te passen. De app kan in de menubalk draaien voor snelle start/stop. Je configuraties, wachtwoorden (in Keychain) en toegang tot sleutelbestanden blijven op je Mac; de app uploadt je gegevens niet.

## Om te beginnen met SSH Port Forwarder

1. Download en installeer de app (van de App Store of je distributiekanaal).
2. Start de app. Je kunt het hoofdvenster gebruiken om configuraties te beheren of het menubalkpictogram voor snelle toegang.
3. Voeg een doorverbindingsconfiguratie toe of selecteer er een:
   - Voer een naam, externe host, SSH-poort (standaard 22) en gebruikersnaam in.
   - Kies **Wachtwoord** of **Privésleutel** voor authenticatie. Als je een privésleutel gebruikt, gebruik dan de knop **Bladeren** naast het sleutelpad om je sleutelbestand te selecteren (vereist voor de app om er toegang toe te krijgen binnen de sandbox).
   - Kies **SOCKS-proxy** (lokale SOCKS-proxy) of **Lokale doorverbinding** (verbind een specifieke externe poort door naar een lokale poort), en stel de lokale poort in (en de externe poort voor Lokale doorverbinding).
4. Gebruik optioneel **Testen** om de SSH-verbinding te verifiëren voordat je start.
5. Klik op **Start** om de doorverbinding te beginnen. Gebruik het menubalkpictogram om snel doorverbindingen te starten of stoppen.
6. Sla je configuratie op zodat deze blijft bestaan; als je een wachtwoord gebruikt, wordt dit opgeslagen in de systeem-Keychain.

## Belangrijk: Privésleutelbestand en opnieuw selecteren

Als je **Privésleutel**-authenticatie gebruikt en een sleutelbestand in de app selecteert:

- De app onthoudt toegang tot dat bestand via een systeemboekmerk (pad + bestandsidentiteit).  
- **Als je dat sleutelbestand verwijdert en vervolgens een nieuw bestand met dezelfde naam (of hetzelfde pad) aanmaakt, wijst de app nog steeds naar het oude bestand.** Het boekmerk kan ongeldig worden of naar het verkeerde bestand wijzen.  
- **Je moet het sleutelbestand opnieuw selecteren in de client:** open de configuratie, klik op **Bladeren** naast het sleutelpad, kies het nieuwe sleutelbestand, klik dan op **Opslaan**. Anders kan de app mislukken bij het verbinden of toestemmingsfouten tonen.

## Probleemoplossing

- **Verbinding of authenticatie mislukt**
  - Controleer externe host, SSH-poort en gebruikersnaam.
  - Voor wachtwoordauthenticatie: zorg dat het wachtwoord correct is en opgeslagen (Keychain).
  - Voor privésleutel: zorg dat je de sleutel hebt geselecteerd via **Bladeren**, dat het sleutelformaat wordt ondersteund (OpenSSH of PEM), en dat als de sleutel een wachtwoordzin heeft, je deze invoert wanneer daarom gevraagd wordt. Als je het sleutelbestand hebt vervangen (bijvoorbeeld verwijderd en opnieuw aangemaakt met dezelfde naam), selecteer het sleutelbestand opnieuw in de app en sla op.

- **“Geen toestemming om het sleutelbestand te lezen” of sleutelgerelateerde fouten**
  - Gebruik de knop **Bladeren** om je privésleutelbestand opnieuw te selecteren, sla dan op. Dit is ook nodig na het vervangen van het sleutelbestand (bijvoorbeeld een nieuwe sleutel met hetzelfde pad/dezelfde naam).

- **Lokale poort in gebruik**
  - Kies een andere lokale poort in de configuratie, of stop de toepassing die de huidige poort gebruikt.

- **Doorverbinding start niet of blijft “verbinden”**
  - Voer **Testen** uit om de SSH-connectiviteit te verifiëren. Controleer firewall en netwerk. Zorg dat de externe host SSH toestaat en, voor Lokale doorverbinding, dat de externe poort correct is.

- **Menubalkpictogram of hoofdvenster**
  - De app kan draaien met alleen het menubalkpictogram. Gebruik het menu om het volledige venster te openen voor configuratie of om doorverbindingen te starten/stoppen.

## Feedback en Suggesties

We waarderen je feedback en suggesties voor het verbeteren van SSH Port Forwarder.  
Als je ideeën of suggesties hebt, stuur ze dan naar **aidoge@yeah.net**.

Bedankt voor het gebruiken van SSH Port Forwarder!
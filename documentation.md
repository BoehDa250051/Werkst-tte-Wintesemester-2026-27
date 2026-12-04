# Dokumentation

# 27.11.2026

## IP-Adressen Arbeitsrechner

Phillip Jech: 10.25.0.11  
Daniel Böhm: 10.25.0.12

## Tafelschrift

### IP-Adressen System

CIDR: 10.25.0.0/24

#### Netzwerk-Speicher

smb://10.25.0.250  
Username: litec  
Passwort: abc

IPv4 -> 2³² ≈ 4,3 Mrd.  
IPv6 -> 2¹²⁸ ≈ 3,4 × 10³⁸

## Übung 1

Rechner auf eigene private IP-Adresse umstellen, die NICHT mit 10. beginnt:

1. **Netzwerkeinstellungen öffnen**  
   Navigiere auf deinem System zu den globalen Netzwerkeinstellungen.

2. **Aktive Schnittstelle auswählen**  
   Suche nach der Schnittstelle mit dem **schwarzen Logo**, welches die aktuell aktive Verbindung kennzeichnet.

3. **Einstellungen aufrufen**  
   Klicke bei dieser Schnittstelle auf das **Zahnrad-Symbol**, um die Konfiguration zu öffnen.

4. **IPv4-Protokoll anwählen**  
   Wechsle in den Reiter oder Menüpunkt **IPv4**.

5. **Manuelle Konfiguration aktivieren**  
   Stelle die Methode von "Automatisch (DHCP)" auf **Manuell** um.

6. **Daten anpassen**  
   Trage die gewünschten IP-Adressen und Netzwerkdaten bei Bedarf ein oder ändere die bestehenden Werte.

7. **Schnittstelle neu starten**  
   Schalte die Netzwerkschnittstelle einmal **aus und wieder ein**, damit die neuen Einstellungen übernommen und aktiv geladen werden.

## Übung 2: Ventoy unter Linux einrichten

1. **USB-Stick vorbereiten**  
   Die Anwendung **Laufwerke** über das Anwendungsmenü oder die Suche öffnen. Den angeschlossenen USB-Stick in der linken Liste auswählen. Die bestehende Partition in der Mitte anklicken und auf das **Minus-Symbol (—)** klicken, um sie zu löschen.

2. **Ventoy herunterladen**  
   Die offizielle Webseite [www.ventoy.net](https://ventoy.net) aufrufen und zum Bereich **Downloads** navigieren. Auf den Link für die **Linux-Version** klicken. Die Datei mit der Endung `.tar.gz` herunterladen.

3. **Archiv entpacken**  
   Den Download-Ordner öffnen. Die heruntergeladene `.tar.gz`-Datei per Rechtsklick auswählen und über den Archivmanager **entpacken**.

4. **Ventoy-Installation starten**  
   Den entpackten Ventoy-Ordner öffnen. Einen Rechtsklick in den freien Bereich des Ordners ausführen und die Option **Im Terminal öffnen** wählen. Folgenden Befehl in das Terminal eingeben, um die grafische Benutzeroberfläche zu starten:

   ```bash
   sudo ./VentoyGUI.x86_64
   ````

5. **Fertigstellen**
   Wenn die ISO-Dateien "fertig" kopiert sind, im Terminal ```sync```eingeben. Warten bis der Command fertig ist, dass ist der Stick fertig

---

# 04.12.2026

## Allgemeine Infos

- Server Firma: Supermicro (f hinten dran)
- Port über den 2-USB Anschlüsse: Dedicated IPMI LAN, andere ganz normale LAN

![Anschlüsse des Motherboards](assets/anschluesse.png)

### Management-Netz

- 192.168.SV-Nr.12
- für uns: 192.168.1.12
- Subnet-Mask: /24

## IP-Adresse am Server umstellen

### Am Server (IPMI)

1. Server starten und mit **F11** ins BIOS wechseln
2. Zum Menüpunkt **IPMI** navigieren
3. **Update IPMI LAN Configuration** auf **Yes** setzen
4. IP-Adresse auf `192.168.001.012` ändern
5. Mit **F4** speichern und beenden
6. USB-Stick anstecken

### Am PC

- IP-Adresse des PCs auf eine freie Adresse im selben Netz setzen, **nicht** `.12` (z. B. `192.168.1.10`)
- Router-IP: `10.25.0.254`
- Verbindung prüfen: `ping 192.168.1.12`

## Server neu aufsetzen

### Zugriff über die IPMI-Weboberfläche

1. Sobald der Ping funktioniert: im Browser `https://192.168.1.12` aufrufen
2. Warnung wegen unsicherer Verbindung ignorieren und fortfahren
3. Mit den Standard-Zugangsdaten anmelden:

   | Feld     | Wert    |
   |----------|---------|
   | User     | `ADMIN` |
   | Passwort | `ADMIN` |

4. **Remote Control** öffnen und **iKVM/HTML5** auswählen

### Vom USB-Stick booten

1. Sobald der Startscreen sichtbar ist: oben **Power Control** → **Set Power Off**
2. Danach **Set Power On**
3. Über die virtuelle Tastatur (unten) **F11** drücken
4. USB-Stick auswählen → **Ventoy** → **Windows-SERVER-2025_EVAL_x64FRE_de-de.iso** → erste Option **Boot in normal mode**

### Windows-Server-Installation

1. Uhrzeit- und Währungsformat auf **Deutsch (Österreich)** ändern
2. Alle weiteren Schritte mit den Standardoptionen bestätigen, bis zur Image-Auswahl
3. Image wählen: **Windows Server 2025 Standard Evaluation (Desktopdarstellung)**
4. Vorhandene Partitionen löschen (falls möglich) und **Datenträger 0** auswählen

## Windows Server

### Zugangsdaten

| Feld     | Wert            |
|----------|-----------------|
| User     | `Administrator` |
| Passwort | `Litec123!`     |

### Produktiv-Netz

- Schema: `172.20.<SV-Nr>.<Monat>`
- Für uns: `172.20.1.12`
- Unser PC: `172.20.1.10`

### Remote-Zugriff einrichten

1. Am Windows Server die IP-Adresse auf `172.20.1.12` ändern
2. In der **Serververwaltung** **Remote Desktop** aktivieren
3. Am PC den Remote-Desktop-Client vorbereiten:
   - **Linux:** **Remmina** installieren
   - **Windows:** Remotedesktopverbindung ist bereits vorinstalliert

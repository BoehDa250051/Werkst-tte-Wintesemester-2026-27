# Dokumentation

# 27..11.2027

### IP-Adressen Arbeitsrechner:
Jech: 10.25.0.11  
Daniel: 10.25.0.12


## Tafelschrft

### IP-Adressen System:  
CIDR: 10.25.0.0/24

#### Netzwerk-Speiher:  
smb://10.25.0.250  
Username: litec  
Passwort: abc

IPv4 -> 2³² ≈ 4,3 Mrd.  
IPv6 -> 2¹²⁸ ≈ 3,4 × 10³⁸

## Übung 1:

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

# Übung 2: Ventoy unter Linux einrichten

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

4. **Fertigstellen**  
   Wenn die ISO-Dateien "fertig" kopiert sind, im Terminal ```sync```eingeben. Warten bis der Command fertig ist, dass ist der Stick fertig



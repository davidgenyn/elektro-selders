# Schema lab met IP-adressen (stand 03-12-2026)

```
                    INTERNET
                        |
                        |  publiek IP (Proximus)
          +-------------+-------------+
          |   Proximus b-box (thuis)  |
          |   LAN: 192.168.1.1        |
          |   DMZ-host -> 192.168.1.5 |
          +-------------+-------------+
                        |
        thuisnetwerk 192.168.1.x (laptop, gsm, printer, ...)
                        |  kabel
          +-------------+-------------+
          |   ASUS RT-AX55 (lab)      |
          |   WAN: 192.168.1.5 (vast) |
          |   LAN: 192.168.50.1       |
          |   firewall, AiProtection  |
          +------+-------------+------+
                 |             |
     wifi ElektroSelders    wifi ElektroSelders-Gast
     192.168.50.x           gescheiden, alleen internet
                 |
          +------+------------------+
          |  VM Win11-Lab           |
          |  192.168.50.245         |
          |  gateway 192.168.50.1   |
          +-------------------------+
```

Bij een klant: de ASUS-rol wordt gespeeld door de providerrouter (dan geen DMZ, en beperkte instellingen), of door een eigen router achter de providerrouter (dan DMZ of bridge-modus, anders doet de eigen router niets aan de grens).

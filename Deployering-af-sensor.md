KommuneCERTs offentlige honeypotnetværk er baseret på [T-Pot projektet](https://github.com/telekom-security/tpotce).

For at kunne deployere en sensor hos kommunen, skal en offentlig tilgængelig maskine sættes op af kommunen. Denne maskine skal være baseret på [Ubuntu Server 24.04 LTS](https://ubuntu.com/download/server) og i øvrigt overholde nedenstående krav.

## Hardware
T-Pot kan deployeres på både fysiske såvel som virtuelle maskiner.

| T-Pot Type | RAM  | Storage   |
| :--------- | :--- | :-------- |
| Sensor     | 8GB  | 128GB SSD | 

T-Pot kræver...
- en IPv4 addresse via DHCP eller statisk tildelt.
- en ikke-proxy'et internetforbindelse (til management og opdateringer).   

... for kunne drives sikkert af KommuneCERT.

## Netværk
Udover det, der skal benyttes til OS'et f.eks. for at få en DHCP lease, DNS ol. er der brug for at maskinen kan lave følgende indgående / udgående forbindelser: 

| Port                                                                                                                                  | Protokol | Retning | Beskrivelse                                                                                         |
| :------------------------------------------------------------------------------------------------------------------------------------ | :------- | :-------- | :-------------------------------------------------------------------------------------------------- |
| 80, 443                                                                                                                               | tcp      | udgående  | T-Pot Management: Installering, opdatering, logs (i.e. OS, GitHub, DockerHub, Sicherheitstacho, etc.        |
| 64295                                                                                                                                 | tcp      | indgående  | T-Pot Management: Adagang til SSH fra [INDSÆT EKSTERN HIVEIP HER]                                   |
| 22, 23                                                                                                                                | tcp      | indgående  | Honeypot: Cowrie                                                                                    |
| 21, 42, 135, 443, 445, 1433, 1723, 1883, 3306, 8081                                                                                   | tcp      | indgående  | Honeypot: Dionaea                                                                                   |
| 69                                                                                                                                    | udp      | indgående  | Honeypot: Dionaea                                                                                   |
| 80, 443                                                                                                                               | tcp      | indgående  | Honeypot: H0neytr4p                                                                                 |
| 21, 22, 23, 25, 80, 110, 143, 443, 993, 995, 1080, 3389, 5432, 5900                                                                         | tcp      | indgående  | Honeypot: Heralding                                                                                 |
| 5060                                                                                                                                  | tcp/udp  | indgående  | Honeypot: SentryPeer                                                                                |
| 80                                                                                                                                    | tcp      | indgående  | Honeypot: Snare (Tanner)                                                                            |
| 8090                                                                                                                                  | tcp      | indgående  | Honeypot: Wordpot                                                                                   |

(Det er muligt, at der senere vil komme flere services på efterhånden som vi bliver klogere...)

## Adgang(e)
Der skal oprettes en ssh-bruger med sudo-rettighed og brugernavn / kode skal oplyses sikkert til KommuneCERT. Denne bruger benyttes til installation og administration af systemet (efter opsætning af systemet benyttes kun certifikatbaserede ssh-forbindelser). 

KommuneCERT skal kunne nå ssh-porten fra ip-adressen [INDSÆT EKSTERN HIVEIP HER].
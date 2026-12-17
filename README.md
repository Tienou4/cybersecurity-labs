# Labs de cybersécurité

Les labs réseau, défense et attaque que je réalise surtout sur la plateforme Proxmox VE de l'INSA Centre Val de Loire.

## Les labs

| Lab | Ce que j'y travaille | Outils |
|---|---|---|
| Routage et NAT | pare-feu entre des segments isolés | OPNsense, Proxmox |
| Services réseau | serveur DHCP dédié, DNS | isc-dhcp-server, BIND9 |
| Analyse de trafic | échanges DHCP, traduction d'adresses | Wireshark, tcpdump |
| Attaques sur réseau local | usurpation DHCP et DNS, puis contre-mesures | Kali Linux |
| Durcissement | SSH, règles de pare-feu | OpenSSH, iptables, nftables |
| TryHackMe | rooms d'entraînement | TryHackMe |

> Les comptes rendus de ces labs ne sont pas encore en ligne.

## Déjà en ligne

- [Réseau de conteneurs sur Proxmox](https://github.com/Tienou4/insa-cvl-sti/tree/main/reseaux/tp/tp01-proxmox-note) : routage, NAT, DHCP et DNS, avec les configurations et les scripts de test (rapport en cours).
- [Client NTP durci en C](https://github.com/Tienou4/insa-cvl-sti/tree/main/programmation-reseaux/td/td01-client-ntp) : il est testé contre un faux serveur.

Toutes les attaques sont faites dans des environnements isolés, à but pédagogique.

---

[Brayanne Ulrich](https://github.com/Tienou4), élève-ingénieur en cybersécurité à l'INSA Centre Val de Loire (filière STI). Je cherche une alternance de 2 ans dès septembre 2027 : [LinkedIn](https://www.linkedin.com/in/ulrich-tienou).

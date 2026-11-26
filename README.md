# 🌐 Architecture Réseau d'Entreprise 3-Tiers & Routage Multi-AS (eBGP / iBGP)

![Cisco IOS](https://img.shields.io/badge/Cisco-IOS%20%2F%20IOL-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![BGP-4](https://img.shields.io/badge/BGP--4-eBGP%20%26%20iBGP-FF6F00?style=for-the-badge)
![OSPFv2](https://img.shields.io/badge/IGP-OSPFv2%20Area%200-2E7D32?style=for-the-badge)
![EVE-NG](https://img.shields.io/badge/Lab-EVE--NG-00A86B?style=for-the-badge)

Conception, implémentation et validation d'une infrastructure réseau complète combinant un **cœur d'opérateur externe (`AS 10000`)** et une **architecture d'entreprise hiérarchique à trois couches (`AS 65400`)** sous Cisco IOS et **EVE-NG**. Ce laboratoire intègre le routage inter-domaines et intra-domaine **BGP**, la translation d'adresses **PAT**, le routage interne maillé **OSPFv2**, l'agrégation de liens **LACP**, la redondance de passerelles **VRRP**, le partage de charge **MSTP / Rapid-PVST+** ainsi que des services **DHCP** redondants.

---

## 📑 Table des Matières

1. [Architecture & Topologie](#-architecture--topologie)
2. [Technologies & Protocoles Déployés](#-technologies--protocoles-déployés)
3. [Plan d'Adressage IP Complet](#-plan-dadressage-ip-complet)
4. [Structure du Dépôt](#-structure-du-dépôt)
5. [Commandes de Vérification](#-commandes-de-vérification)
6. [Auteur & Encadrement](#-auteur--encadrement)

---

## 📐 Architecture & Topologie

![Topologie du réseau](topologie.png)

L'infrastructure s'articule autour de **12 équipements réseau Cisco** répartis sur **5 couches fonctionnelles** et **2 Systèmes Autonomes** :

* **Couche FAI (`AS 10000`) :** Deux routeurs fournisseurs (`FAI-1`, `FAI-2`) interconnectés en **iBGP** (`172.17.4.0/24`) et raccordés en **eBGP** aux routeurs de bordure de l'entreprise.
* **Couche Edge (`AS 65400`) :** Deux routeurs de bordure (`EDGE1`, `EDGE2`) assurant le peering **eBGP** vers les FAI, le peering **iBGP** interne (`192.168.1.0/24`), la translation **PAT** et l'injection de la route par défaut dans **OSPFv2**.
* **Couche Cœur (*Core*) :** Deux commutateurs multicouches (`CORE1`, `CORE2`) interconnectés en L3 via un agrégat **LACP (`Port-channel 20`)** et maillés en **OSPF Area 0** avec les couches *Edge* et *Distribution*.
* **Couche Distribution :** Deux commutateurs multicouches (`DIS1`, `DIS2`) assurant le routage inter-VLAN, la redondance **VRRP**, le service **DHCP** redondant, le rôle de serveur **VTPv2** et le partage de charge **MSTP**.
* **Couche Accès :** Quatre commutateurs L2 (`ACAD1` à `ACAD4`) raccordés en double attachement 802.1Q vers `DIS1` et `DIS2`, hébergeant les postes clients (`VPC13` à `VPC20`) sur 4 VLANs métiers.

---

## 🛠️ Technologies & Protocoles Déployés

### 1. Routage Inter-Domaines & Sortie WAN (BGP & PAT)
* **eBGP (`AS 10000` $\leftrightarrow$ `AS 65400`) :**
  * `FAI-1` (`193.0.2.4`) $\leftrightarrow$ `EDGE1` (`193.0.2.1`) sur `193.0.2.0/24`.
  * `FAI-2` (`192.0.3.5`) $\leftrightarrow$ `EDGE2` (`192.0.3.2`) sur `192.0.3.0/24`.
  * Annonce de la route par défaut (`default-originate`) par `FAI-1` et `FAI-2` vers `EDGE1` et `EDGE2`.
* **iBGP :**
  * Dans `AS 10000` entre `FAI-1` et `FAI-2` (`172.17.4.0/24`).
  * Dans `AS 65400` entre `EDGE1` et `EDGE2` (`192.168.1.0/24`).
* **NAT / PAT Multi-Homed :** Translation dynamique avec surcharge (`ip nat inside source list 1 interface e0/3 overload`) sur `EDGE1` et `EDGE2` pour l'ensemble du bloc interne `172.17.0.0/16`.

### 2. Routage Interne & Agrégation (OSPFv2 & LACP)
* **OSPFv2 (`Process 1`, `Area 0`) :** Déployé entre `EDGE1`, `EDGE2`, `CORE1`, `CORE2`, `DIS1` et `DIS2` avec interfaces configurées en `ip ospf network point-to-point` et diffusion de la route par défaut (`default-information originate always`) depuis la couche *Edge*.
* **EtherChannel LACP (`Port-channel 20`, mode `active`) :** Agrégation L3 (`172.17.0.16/30`) sur les interfaces `e0/0-1` entre `CORE1` et `CORE2`.

### 3. Commutation, Redondance & Sécurité (MSTP, VRRP, DHCP, VTP)
* **VRRP (Virtual Router Redundancy Protocol) :** Partage de charge actif/passif des passerelles :
  * **`DIS1` (Master — Priorité 150, `preempt`) :** VLANs **100 (`HN`)** et **120 (`CIN`)**.
  * **`DIS2` (Master — Priorité 150, `preempt`) :** VLANs **130 (`ICD`)** et **140 (`MSI`)**.
* **MSTP (`TPE4_BGP`, Révision 1) & Rapid-PVST+ :**
  * **Instance MST 1 (`DIS1` Root — prio 4096) :** VLANs `88, 99, 100, 111, 120`.
  * **Instance MST 2 (`DIS2` Root — prio 4096) :** VLANs `130, 140`.
  * Mode `rapid-pvst` activé sur la couche accès (`ACAD1` à `ACAD4`).
* **Pools DHCP Redondants :** Plages d'adresses réparties sans conflit entre `DIS1` (`.4` à `.149`) et `DIS2` (`.150` à `.249`) avec passerelles virtuelles VRRP et DNS `8.8.8.8` / `8.8.4.4`.
* **VTPv2 (`TPE4_ACADENSPY`) & Sécurité L2 :** `DIS1` et `DIS2` en mode *Server*, `ACAD1` à `ACAD4` en mode *Client* ; trunks 802.1Q sécurisés (`native vlan 88`, `nonegotiate`) et ports d'accès protégés par `PortFast`, `BPDU Guard` et `Port-Security` (`maximum 2`, `mac-address sticky`, `violation shutdown`).

---

## 📊 Plan d'Adressage IP Complet

### 1. Plan des VLANs, SVI et Groupes VRRP

| VLAN | Nom | Sous-réseau | SVI `DIS1` | SVI `DIS2` | Passerelle (VIP VRRP) | Rôle VRRP |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| **88** | `NATIF` | — | — | — | — | VLAN Natif 802.1Q |
| **99** | `MGMT` | `172.17.99.0/24` | `.1` | `.2` | — | Administration |
| **100** | `HN` | `172.17.100.0/24` | `.2` | `.3` | `172.17.100.254` | `DIS1` Master / `DIS2` Backup |
| **111** | `PARC` | — | — | — | — | Isolation ports inutilisés |
| **120** | `CIN` | `172.17.120.0/24` | `.2` | `.3` | `172.17.120.254` | `DIS1` Master / `DIS2` Backup |
| **130** | `ICD` | `172.17.130.0/24` | `.2` | `.3` | `172.17.130.254` | `DIS2` Master / `DIS1` Backup |
| **140** | `MSI` | `172.17.140.0/24` | `.2` | `.3` | `172.17.140.254` | `DIS2` Master / `DIS1` Backup |

### 2. Équipements L3, Loopbacks & Interconnexions

| Couche / AS | Équipement | Router-ID (`Lo0`) | Interfaces & Adresses IP |
| :--- | :--- | :---: | :--- |
| **FAI (`AS 10000`)** | `FAI-1` | `1.1.1.101/32` | `e0/0`: `193.0.2.4/24` (EDGE1) \| `e0/1`: `172.17.4.4/24` (FAI-2) |
| **FAI (`AS 10000`)** | `FAI-2` | `1.1.1.102/32` | `e0/0`: `192.0.3.5/24` (EDGE2) \| `e0/1`: `172.17.4.5/24` (FAI-1) |
| **Edge (`AS 65400`)** | `EDGE1` | `1.1.1.1/32` | `e0/3`: `193.0.2.1/24` (FAI-1) \| `e0/2`: `192.168.1.1/24` (EDGE2) \| `e0/0`: `172.17.0.1/30` (CORE1) \| `e0/1`: `172.17.0.5/30` (CORE2) |
| **Edge (`AS 65400`)** | `EDGE2` | `1.1.1.2/32` | `e0/3`: `192.0.3.2/24` (FAI-2) \| `e0/2`: `192.168.1.2/24` (EDGE1) \| `e0/1`: `172.17.0.9/30` (CORE1) \| `e0/0`: `172.17.0.13/30` (CORE2) |
| **Cœur (`AS 65400`)** | `CORE1` | `1.1.1.11/32` | `e1/0`: `172.17.0.2/30` (EDGE1) \| `e1/3`: `172.17.0.10/30` (EDGE2) \| `Po20`: `172.17.0.17/30` (CORE2) \| `e1/1`: `172.17.0.21/30` (DIS1) \| `e1/2`: `172.17.0.25/30` (DIS2) |
| **Cœur (`AS 65400`)** | `CORE2` | `1.1.1.12/32` | `e1/3`: `172.17.0.6/30` (EDGE1) \| `e1/0`: `172.17.0.14/30` (EDGE2) \| `Po20`: `172.17.0.18/30` (CORE1) \| `e1/2`: `172.17.0.29/30` (DIS1) \| `e1/1`: `172.17.0.33/30` (DIS2) |
| **Distribution** | `DIS1` | `1.1.1.21/32` | `e1/1`: `172.17.0.22/30` (CORE1) \| `e1/2`: `172.17.0.30/30` (CORE2) |
| **Distribution** | `DIS2` | `1.1.1.22/32` | `e1/2`: `172.17.0.26/30` (CORE1) \| `e1/1`: `172.17.0.34/30` (CORE2) |

---

## 📁 Structure du Dépôt

```text
├── README.md                                                     # Documentation technique complète du laboratoire
├── topologie.png                                                 # Schéma complet de l'architecture BGP & 3-Tiers
├── TPE04.unl                                                     # Fichier de topologie EVE-NG prêt à importer
├── Rapport_BOUM_LIKAK_JULES_DAROLD_23P065_TPE_04_BGP.pdf         # Rapport détaillé (configurations & captures de tests)
└── config/                                                       # Configurations Cisco IOS (.cfg) classées par couche
    ├── fai/
    │   ├── FAI-1.cfg                                             # Routeur FAI 1 (BGP AS 10000, iBGP, eBGP)
    │   └── FAI-2.cfg                                             # Routeur FAI 2 (BGP AS 10000, iBGP, eBGP)
    ├── edge/
    │   ├── EDGE1.cfg                                             # Routeur Bordure 1 (BGP AS 65400, OSPFv2, PAT)
    │   └── EDGE2.cfg                                             # Routeur Bordure 2 (BGP AS 65400, OSPFv2, PAT)
    ├── core/
    │   ├── CORE1.cfg                                             # Switch L3 Cœur 1 (OSPFv2 Area 0, LACP Po20)
    │   └── CORE2.cfg                                             # Switch L3 Cœur 2 (OSPFv2 Area 0, LACP Po20)
    ├── distribution/
    │   ├── DIS1.cfg                                              # Switch L3 Distribution 1 (VRRP 100/120, MST1 Root, DHCP, VTP)
    │   └── DIS2.cfg                                              # Switch L3 Distribution 2 (VRRP 130/140, MST2 Root, DHCP, VTP)
    └── access/
        ├── ACAD1.cfg                                             # Switch Accès 1 — VLAN 100 (HN)
        ├── ACAD2.cfg                                             # Switch Accès 2 — VLAN 120 (CIN)
        ├── ACAD3.cfg                                             # Switch Accès 3 — VLAN 130 (ICD)
        └── ACAD4.cfg                                             # Switch Accès 4 — VLAN 140 (MSI)

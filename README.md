# LAB8-SECURITE
#  Lab Sécurité Mobile — InsecureBankv2

> Analyse défensive d'une application Android pédagogique avec BeVigil et Yaazhini  
> **Analyste** : El Ouarzazi Aya | **Date** : 2026-05-20 | **Statut** :  Terminé

---

##  Table des matières

- [Contexte et périmètre](#contexte-et-périmètre)
- [Structure du workspace](#structure-du-workspace)
- [Setup — Tasks 0 & 1](#setup--tasks-0--1)
- [Préparation de l'artefact — Task 2](#préparation-de-lartefact--task-2)
- [Analyse BeVigil — Tasks 3 & 4](#analyse-bevigil--tasks-3--4)
- [Analyse Yaazhini — Tasks 5 & 6](#analyse-yaazhini--tasks-5--6)
- [Triage & Normalisation — Task 7](#triage--normalisation--task-7)
- [Mapping OWASP — Task 8](#mapping-owasp--task-8)
- [Résultats clés](#résultats-clés)
- [Outils utilisés](#outils-utilisés)

---

## 🎯 Contexte et périmètre

| Champ | Valeur |
|---|---|
| **Cible** | InsecureBankv2 — `com.android.insecurebankv2` v1.0 |
| **Type** | APK pédagogique open source |
| **Hash SHA-256** | `B18AF2A0E44D7634BBCDF93664D9C78A2695E050393FCFBB5E8B91F902D194A4` |
| **Outils** | BeVigil (web), Yaazhini 2.0.2 |
| **Cadre** | Analyse défensive — aucune exploitation |

<img width="765" height="295" alt="perimetre" src="https://github.com/user-attachments/assets/2020036c-4033-498a-92cf-19de0b7afc0a" />

<!-- IMAGE ICI : perimetre.png -->
<!-- Description : Capture du fichier scope.md créé dans 00-scope/ -->

---

##  Structure du workspace

```
lab-mobile-security/
├── 00-scope/          # Périmètre, APK, scope.md
├── 01-bevigil/        # Export et notes BeVigil
├── 02-yaazhini/       # Rapport et notes Yaazhini
├── 03-triage/         # triage.csv + owasp_mapping.md
├── 04-report/         # rapport_final.md
├── analyse_info.txt   # Métadonnées de l'analyse
├── commands.log       # Traçabilité des commandes
└── checklist_fin.md   # Clôture signée
```
<img width="758" height="277" alt="ARBORESCENCE" src="https://github.com/user-attachments/assets/32e228db-a003-4392-a387-b716c6aeab9b" />


---

## ⚙️ Setup — Tasks 0 & 1

Création de l'arborescence et des fichiers de traçabilité via PowerShell.

<img width="845" height="479" alt="step0" src="https://github.com/user-attachments/assets/7100b750-c18e-4780-86d8-f5552378ae2c" />
<img width="917" height="172" alt="step1" src="https://github.com/user-attachments/assets/65ad2983-15f8-4da0-9163-ea3e528655ad" />


---

##  Préparation de l'artefact — Task 2

Copie de l'APK dans `00-scope/` et calcul du hash SHA-256 pour garantir l'intégrité.

<img width="698" height="485" alt="step3" src="https://github.com/user-attachments/assets/b8b29cd0-a9f7-4983-b2a9-b79e12943fc1" />


---

## 🔍 Analyse BeVigil — Tasks 3 & 4

**Score de sécurité : 7.4/10 (AVERAGE)**

<img width="960" height="418" alt="BEVIGIL" src="https://github.com/user-attachments/assets/1db5fa4b-d56d-4fdd-b108-bf6c12df6145" />

<img width="960" height="419" alt="BEVIGIL2" src="https://github.com/user-attachments/assets/177e8ed1-b10a-4057-95ab-31b47352c98f" />


**Résumé des assets détectés :**

| Catégorie | Quantité |
|---|---|
| Vulnérabilités | 23 LOW |
| Manifest issues | 4 LOW |
| Assets | 144 LOW (52 file paths, 61 URLs, 23 hostnames) |
| Strings (secrets) | 1 LOW |
| Trackers | 3 (AdMob, Analytics, Tag Manager) |
| Librairies | 15 |
| Permissions risquées | 5 |

<img width="788" height="220" alt="BEVIGIL-summary" src="https://github.com/user-attachments/assets/e636254d-6a05-4e7c-85d8-59f8776befa6" />


---

## 🛡️ Analyse Yaazhini — Tasks 5 & 6

### Lancement de l'analyse
<img width="677" height="452" alt="yaazhini" src="https://github.com/user-attachments/assets/c82068b0-f7a1-4b94-b160-be987c74206d" />


### Rapport Yaazhini
<img width="960" height="460" alt="yaazinhi" src="https://github.com/user-attachments/assets/ae7db8e4-63bd-42e0-8f2b-63bb8015307a" />


**13 findings identifiés :**

| # | Vulnérabilité | Sévérité |
|---|---|---|
| 1 | Insecure communication | 🔴 High |
| 2 | Insufficiently random values | 🟡 Medium |
| 3 | Android debuggable enabled | 🔴 High |
| 4 | Android backup vulnerability | 🔴 High |
| 5 | Improper export of providers | 🔴 High |
| 6 | Improper export of receivers | 🟡 Medium |
| 7 | Weak hash — MD5 | 🔴 High |
| 8 | Weak hash — SHA-1 | 🔴 High |
| 9 | Insecure signature SHA1withRSA | 🟡 Medium |
| 10 | JavaScript enabled in WebView | 🟡 Medium |
| 11 | Android external storage | 🟡 Medium |
| 12 | Missing copy/paste protection | 🟢 Low |
| 13 | Missing screenshot protection | 🟢 Low |

<img width="947" height="473" alt="step5" src="https://github.com/user-attachments/assets/cdef2697-1179-4b71-9f42-1bf187524085" />


---

## 📊 Triage & Normalisation — Task 7

Consolidation des résultats BeVigil + Yaazhini en **12 findings uniques** dans `triage.csv`.

<img width="950" height="330" alt="step7" src="https://github.com/user-attachments/assets/33b3732a-f9de-4097-9839-62ead7b3fca8" />


---

## 🗺️ Mapping OWASP — Task 8

Corrélation de 10 findings avec les standards MASVS.

<img width="900" height="488" alt="step8" src="https://github.com/user-attachments/assets/5e5b85f0-0624-4df6-8844-baccf846f59a" />


| Finding | Catégorie MASVS |
|---|---|
| FIND-001 Communication HTTP | MASVS-NETWORK-1 |
| FIND-002 Debug activé | MASVS-CODE-2 |
| FIND-003 Backup non protégé | MASVS-STORAGE-8 |
| FIND-004 Hash faible MD5/SHA-1 | MASVS-CRYPTO-4 |
| FIND-005 Providers exportés | MASVS-PLATFORM-2 |
| FIND-006 Random non crypto | MASVS-CRYPTO-6 |
| FIND-007 Signature faible | MASVS-CODE-1 |
| FIND-008 Trackers tiers | MASVS-PLATFORM-1 |
| FIND-010 Receivers exportés | MASVS-PLATFORM-2 |
| FIND-012 JS dans WebView | MASVS-PLATFORM-5 |

---

## 📈 Résultats clés

```
Total findings    : 12
🔴 High           : 5
🟡 Medium         : 5
🟢 Low            : 1
ℹ️  Info           : 1
```

**Top 3 recommandations prioritaires :**
1. 🔴 Corriger les 3 flags du manifest (`debuggable`, `allowBackup`, `exported`)
2. 🔴 Migrer vers une cryptographie moderne (SHA-256, SecureRandom, SHA256withRSA)
3. 🔴 Sécuriser toutes les communications réseau (TLS 1.2 + certificate pinning)

---

## 🛠️ Outils utilisés

| Outil | Version | Usage |
|---|---|---|
| **BeVigil** (CloudSEK) | Web | Analyse externe — assets, URLs, trackers, secrets |
| **Yaazhini** (VegaBird) | 2.0.2 | Analyse interne — décompilation, manifest, crypto |
| **PowerShell** | Windows | Automatisation, traçabilité, création des fichiers |

---

>  **FAIT PAR** : EL OUARZAZI AYA

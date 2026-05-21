# Rapport d'analyse de sécurité mobile
## A. Informations générales
- **Date**: 2026-05-21
- **Analyste**: EL OUARZAZI AYA
- **Cible**: InsecureBankv2 (com.android.insecurebankv2)
- **Hash SHA-256**: B18AF2A0E44D7634BBCDF93664D9C78A2695E050393FCFBB5E8B91F902D194A4
- **Outils utilisés**: BeVigil (web - score 7.4/10), Yaazhini (rapport HTML)
## B. Résumé exécutif
L'analyse de l'application InsecureBankv2 a révélé 12 constats de sécurité dont 5 de sévérité High, 5 Medium, 1 Low et 1 Info. L'application présente des vulnérabilités critiques typiques d'une application bancaire non sécurisée : communication en clair, mode debug activé, cryptographie faible et composants Android mal configurés. Le niveau de risque global est élevé. Aucune de ces vulnérabilités ne devrait être présente dans une application bancaire de production. Une remédiation prioritaire des findings High est indispensable avant tout déploiement.
## C. Top 5 constats
### 1. Communication non sécurisée HTTP - FIND-001
- **Sévérité**: High
- **Preuve**: BeVigil (Insecure HTTP Client x4) + Yaazhini Findings 1 - protocole hardcodé dans le code source
- **Impact**: Interception des credentials et données bancaires en transit par attaque MITM
- **Remédiation**: Forcer HTTPS/TLS 1.2 minimum sur toutes les communications + implémenter le certificate pinning
- **Référence OWASP**: MASVS-NETWORK-1
### 2. Mode Debug activé en production - FIND-002
- **Sévérité**: High
- **Preuve**: Yaazhini Findings 3 - AndroidManifest.xml : android:debuggable="true"
- **Impact**: Extraction de données sensibles et contournement des contrôles de sécurité via ADB sans nécessiter de root
- **Remédiation**: Mettre android:debuggable="false" dans AndroidManifest.xml pour tous les builds de production
- **Référence OWASP**: MASVS-CODE-2
### 3. Backup ADB non protégé - FIND-003
- **Sévérité**: High
- **Preuve**: Yaazhini Findings 4 - AndroidManifest.xml : android:allowBackup="true"
- **Impact**: Extraction de toutes les données privées de l'application via simple connexion USB sans root
- **Remédiation**: Mettre android:allowBackup="false" ou configurer android:fullBackupContent avec règles de backup sélectives
- **Référence OWASP**: MASVS-STORAGE-8
### 4. Algorithmes de hachage faibles MD5 et SHA-1 - FIND-004
- **Sévérité**: High
- **Preuve**: Yaazhini Findings 7 et 8 - ChangePassword.java utilise MD5 et SHA-1
- **Impact**: Récupération des mots de passe utilisateurs via rainbow tables ou attaques par force brute
- **Remédiation**: Utiliser SHA-256 minimum. Pour les mots de passe, utiliser PBKDF2, bcrypt ou Argon2 avec sel unique
- **Référence OWASP**: MASVS-CRYPTO-4
### 5. Content Providers exportés sans permission - FIND-005
- **Sévérité**: High
- **Preuve**: Yaazhini Findings 5 - AndroidManifest.xml : content providers avec android:exported="true" sans permission
- **Impact**: Toute application tierce installée sur l'appareil peut lire et modifier les données exposées par les providers
- **Remédiation**: Mettre android:exported="false" ou ajouter des permissions readPermission et writePermission explicites
- **Référence OWASP**: MASVS-PLATFORM-2
## D. Faux positifs notables
- **FIND-008 (Trackers Google)** : Les trackers Google AdMob, Analytics et Tag Manager sont des bibliothèques tierces légitimes. Dans le contexte pédagogique de l'APK, leur présence est attendue et non intentionnellement malveillante. Classé Medium et non High car ne constitue pas une vulnérabilité exploitable directement.
- **FIND-009 (Emails dans le code)** : Les 6 adresses email détectées par BeVigil appartiennent vraisemblablement aux développeurs du projet pédagogique open source. Classé Low car aucun risque immédiat dans ce contexte.
## E. Recommandations prioritaires
1. **Corriger immédiatement les 3 flags du manifest** : Mettre android:debuggable="false", android:allowBackup="false" et android:exported="false" sur tous les composants non publics dans AndroidManifest.xml - action rapide et impact sécurité maximal.
2. **Migrer vers une cryptographie moderne** : Remplacer MD5/SHA-1 par SHA-256, java.util.Random par java.security.SecureRandom, et la signature APK vers SHA256withRSA - nécessite une revue du code source de ChangePassword.java et des modules cryptographiques.
3. **Sécuriser toutes les communications réseau** : Implémenter TLS 1.2 minimum avec certificate pinning sur tous les endpoints, et interdire le trafic HTTP clair via la Network Security Configuration d'Android.
## F. Annexes
- 01-bevigil/bevigil_export_summary.txt
- 01-bevigil/bevigil_notes.md
- 02-yaazhini/yaazhini_report.html
- 02-yaazhini/yaazhini_notes.md
- 03-triage/triage.csv
- 03-triage/owasp_mapping.md

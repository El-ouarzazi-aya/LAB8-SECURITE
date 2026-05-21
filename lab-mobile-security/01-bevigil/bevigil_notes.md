# Notes d'analyse BeVigil - InsecureBankv2
## Ce qui est certain
- Score de sécurité : 7.4/10 (AVERAGE)
- Package : com.android.insecurebankv2 (version 1.0)
- 23 vulnérabilités LOW dans le code
- 4 activités exportées sans protection (AndroidManifest.xml)
- 1 secret possible détecté dans res/values/strings.xml
- 144 assets LOW détectés (fichiers, URLs, hostnames)
- 3 trackers présents : Google AdMob, Google Analytics, Google Tag Manager
- 15 bibliothèques tierces détectées
- 5 permissions risquées
## Ce qui est hypothèse
- Les secrets détectés dans strings.xml pourraient être des clés API ou credentials hardcodés
- Les activités exportées pourraient permettre un accès non autorisé depuis d'autres apps
- L'utilisation de HTTP non sécurisé (Insecure HTTP Client) expose potentiellement les données en transit
## Points d'intérêt
- CBC Padding Oracle Attack possible (3 occurrences) → vulnérabilité cryptographique sérieuse
- Storage of sensitive information in Shared Preferences (2 occurrences)
- Sensitive Information in Logs (2 occurrences)
- Non-parameterized SQL Query (1 occurrence) → risque d'injection SQL
- Check for rooted device mais pas de SafetyNet correctement implémenté
## Domaines et sous-domaines
- www.googleapis.com (4 occurrences)
- pagead2.googlesyndication.com (3 occurrences)
- www.google-analytics.com (2 occurrences)
- www.google.com
- googleads.g.doubleclick.net
- csi.gstatic.com
- schema.org
- www.googletagmanager.com
- ssl.google-analytics.com
- plus.google.com
- www.facebook.com
- accounts.google.com
- www.linkedin.com
- login.live.com
- www.paypal.com
- Total : 23 hostnames détectés
## Endpoints et APIs
- 2 REST API détectées
- 61 URLs détectées dans le code
## URLs HTTP/HTTPS
- 61 URLs au total dans le code source
- Présence d'Insecure HTTP Client (4 occurrences) → URLs en HTTP non chiffré
## Emails et identifiants
- 6 adresses email détectées dans le code
- 1 secret possible dans resources/res/values/strings.xml
## Technologies détectées
- Android Support Library
- Android Support v4 / v7
- Google Ads / Google Analytics / Google Tag Manager
- Google Mobile Services
- Google Cast
- Google Play Services Drive API
- Google Fit
- Google Maps API
- Google Play Services Nearby API
- Google Wallet
- Algorithmes crypto faibles (Weak Crypto Algorithms - 4 occurrences)
- CBC mode vulnérable au Padding Oracle
- Insecure Random (4 occurrences)

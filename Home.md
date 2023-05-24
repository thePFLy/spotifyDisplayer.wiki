## Mise en œuvre pratique de DNSSEC: Implémentation (bind9) et tests associés

### Introduction
L'intégrité et la confidentialité des informations échangées sur Internet sont des enjeux majeurs en matière de sécurité. Le protocole DNS (Domain Name System) joue un rôle crucial dans la résolution des noms de domaine en adresses IP, permettant ainsi la navigation sur le Web et la communication entre les différents services en ligne. Cependant, le DNS est vulnérable à diverses attaques telles que la falsification de réponses et la manipulation des données. Pour renforcer la sécurité du DNS, le DNSSEC (Domain Name System Security Extensions) a été développé. DNSSEC fournit une couche de sécurité supplémentaire en assurant l'authenticité, l'intégrité et la non-répudiation des données DNS.

Travail
I. Présentation des principes de DNSSEC :

    Rappel des objectifs de sécurité de DNSSEC
    Les clés cryptographiques utilisées dans DNSSEC : clé de zone, clés de signatures, clés de validation
    Les différentes étapes de la chaîne de confiance DNSSEC : signer la zone, publication des clés, mise en place des serveurs DNSSEC

II. Implémentation de DNSSEC au niveau d'un SOA (Start of Authority) :

    Configuration du serveur DNS pour supporter DNSSEC
    Génération et gestion des clés DNSSEC
    Signature des enregistrements de la zone DNS
    Publication des clés de signature (DS records) dans la zone parente

III. Implémentation de DNSSEC au niveau d'un résolveur DNS :

    Configuration du résolveur DNS pour effectuer la validation DNSSEC
    Récupération et vérification des clés de validation
    Validation des signatures DNSSEC lors de la résolution des requêtes DNS
    Gestion des erreurs de validation DNSSEC

IV. Les tests associés à DNSSEC :

    Méthodes de test et de validation de la configuration DNSSEC
    Utilisation d'outils et de services de test DNSSEC
    Interprétation et analyse des résultats des tests

Bibliographie

    Mockapetris, P. (1993). Domain names - concepts and facilities. [RFC 1034](https://tools.ietf.org/html/rfc1034).
    Eastlake 3rd, D., et al. (2005). DNS Security Introduction and Requirements. [RFC 4033](https://tools.ietf.org/html/rfc4033).
    Andrews, M., et al. (2005). Resource Records for the DNS Security Extensions. [RFC 4034](https://tools.ietf.org/html/rfc4034).
    Arends, R., et al. (2005). Protocol Modifications for the DNS Security Extensions. [RFC 4035](https://tools.ietf.org/html/rfc4035).
    Hardaker, W., et al. (2010). DNSSEC-Tools. https://www.dnssec-tools.org/.
    ISC BIND Documentation. https://www.isc.org/bind.



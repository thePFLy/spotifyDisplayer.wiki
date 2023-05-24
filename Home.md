## Mise en œuvre pratique de DNSSEC: Implémentation (Bind9) et tests associés
### Introduction

En tant qu'étudiant en sécurité informatique, je comprends l'importance du système de noms de domaine (DNS) dans la résolution des noms de domaine en adresses IP et dans la communication sur Internet. Le DNS est une infrastructure essentielle qui repose sur des concepts clés tels que les ressources records, la hiérarchie DNS, la délégation des zones et la sécurité des données.

Dans cette synthèse, je mettrai en évidence ma compréhension approfondie du DNS en explorant la mise en œuvre pratique de DNSSEC à l'aide du serveur DNS Bind9. Je m'efforcerai d'expliquer les concepts clés du DNS tout au long de ce travail, en soulignant leur pertinence pour assurer la sécurité et l'intégrité des données DNS.
Travail

### I. Compréhension approfondie du DNS :

Pour démontrer ma compréhension du DNS, je vais expliquer en détail les différents types de ressources records et leur rôle dans la résolution des noms de domaine. Je discuterai des enregistrements A, AAAA, CNAME, MX, NS et TXT, en mettant en évidence leur utilité dans le fonctionnement global du DNS. De plus, j'expliquerai la structure hiérarchique du DNS, en décrivant le rôle des serveurs racines, des serveurs TLD et des serveurs autoritaires.

### II. Configuration de DNSSEC dans Bind9 :

Dans cette section, je mettrai en pratique ma compréhension du DNS en détaillant les étapes nécessaires pour configurer DNSSEC avec Bind9. Je décrirai le processus de génération et de gestion des clés DNSSEC, en soulignant leur importance pour assurer l'authenticité et l'intégrité des données DNS. J'expliquerai également comment signer les enregistrements de la zone DNS et publier les clés de signature dans la zone parente.

### III. Tests et validation de DNSSEC :

Pour évaluer ma compréhension pratique de DNSSEC, je présenterai les différentes méthodes de test et de validation de la configuration DNSSEC. Je décrirai les outils et services de test DNSSEC disponibles, et j'expliquerai comment interpréter et analyser les résultats de ces tests. Je mettrai en évidence l'importance de ces tests pour garantir l'efficacité de la configuration DNSSEC.

### IV. Menaces courantes liées au DNS et mesures de protection :

Dans cette partie, je démontrerai ma compréhension des menaces courantes liées au DNS en mettant l'accent sur des attaques telles que le cache poisoning, le DNS spoofing et les attaques DDoS ciblant les serveurs DNS. Je discuterai des mesures de protection et des bonnes pratiques pour atténuer ces menaces, en mettant en avant les mécanismes de sécurité offerts par DNSSEC.
Bibliographie

    Mockapetris, P. (1993). Domain names - concepts and facilities. RFC 1034.
    Eastlake 3rd, D., et al. (2005). DNS Security Introduction and Requirements. RFC 4033.
    Andrews, M., et al. (2005). Resource Records for the DNS Security Extensions. RFC 4034.
    Arends, R., et al. (2005). Protocol Modifications for the DNS Security Extensions. RFC 4035.
    BIND 9 Administrator Reference Manual. https://bind9.readthedocs.io/
    DNSSEC.net. https://dnssec.net/
    DNSViz. https://dnsviz.net/
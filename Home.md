## Mise en œuvre pratique de DNSSEC: Implémentation (Bind9) et tests associés

### Introduction
Dans cette synthèse, je vais aborder différents aspects liés au système DNS en mettant l'accent sur les risques de sécurité auxquels il est confronté et la solution de sécurité DNSSEC (Domain Name System Security Extensions). 
Je présenterai également les étapes afin d'implémenter DNSSEC avec Bind9, ainsi que les tests associés pour vérifier son bon fonctionnement.

### I. Rappel :

Pour démontrer ma compréhension du DNS, je vais expliquer en détail les différents types de ressources records et leur rôle dans la résolution des noms de domaine. Je discuterai des enregistrements A, AAAA, CNAME, MX, NS et TXT, en mettant en évidence leur utilité dans le fonctionnement global du DNS. De plus, j'expliquerai la structure hiérarchique du DNS, en décrivant le rôle des serveurs racines, des serveurs TLD et des serveurs autoritaires.

### II. Menaces courantes liées au DNS et mesures de protection :

### III. Configuration de DNSSEC dans Bind9 :

### IV. Tests et validation de DNSSEC :

### IV. Menaces courantes liées au DNS et mesures de protection :

    Mockapetris, P. (1993). Domain names - concepts and facilities. RFC 1034.
    Eastlake 3rd, D., et al. (2005). DNS Security Introduction and Requirements. RFC 4033.
    Andrews, M., et al. (2005). Resource Records for the DNS Security Extensions. RFC 4034.
    Arends, R., et al. (2005). Protocol Modifications for the DNS Security Extensions. RFC 4035.
    BIND 9 Administrator Reference Manual. https://bind9.readthedocs.io/
    DNSSEC.net. https://dnssec.net/
    DNSViz. https://dnsviz.net/
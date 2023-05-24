# Mise en œuvre pratique de DNSSEC: Implémentation (Bind9) et tests associés + récapitulatif DNS

## Récapitulatif
### Le DNS en entreprise

Le réseau d'une entreprise comprend généralement, le résolveur placé en interne/Trusted zone avec un SOA interne et un SOA externe placé dans la DMZ.

Le rôle principal de résolveur placé en interne/Trusted zone est de recevoir les requêtes venant des utilisateurs et postes de travail en interne et de les transmettre aux SOA approprié pour obtenir les réponses adéquates. Il va interroger le SOA interne pour résoudre les noms de domaine internes, par exemple lorsque des clients envoient un requête pour le serveur web interne (ou autre), afin d'obtenir l'adresse ip qui correspond. Cela permet aux utilisateurs en interne d'accéder directement à ces services sans passer par internet et offrir du coup une meilleure performance et sécurité.
Le SOA interne permet donc de gérer les zones DNS internes, qui contiennent les infos spécifiques à l'entreprise. Il répond aux requêtes DNS internes en résolvant les noms de domaine internes et fournis les réponses adéquates. En plaçant ce serveur dans le réseau interne, ça permet de limiter l'accès aux informations sensibles et de renforcer la sécurité globale du réseau.

Quant à lui, le SOA externe est placé en DMZ. Pour rappel la DMZ est une zone conçue pour isoler les services accessibles publiquement.
Le SOA externe gère les zones DNS publiques de l'entreprise et est utilisé pour les services accessibles depuis l'Internet. Il répond aux requêtes DNS externes provenant des clients externes. En plaçant celui-ci dans la DMZ, on réduit les menaces et vulnérabilités car les attaquants ne peuvent pas accéder directement au réseau interne de l'entreprise.

### Les types de requêtes: 
Il existe trois types de requêtes DNS :

1. Récursive: Globalement, quand un pc ou un résolveur effectue une requête récursive, il demande au serveur DNS de lui fournir directement la réponse complète. Cela veut dire que le serveur DNS interroge les autres serveurs DNS de manière itérative jusqu’à quand il obtient la réponse souhaitée.

2. Itérative: la personne/pc qui fait la requête demande au serveur DNS de lui fournir la meilleure réponse qu'il possède, même si ce n'est pas la réponse complète. Si le serveur DNS ne trouve pas l'info demandée, il renverra une indication sur le serveur de noms ayant l'autorité sur le domaine. Le demandeur devra alors continuer à interroger des autres serveurs DNS pour obtenir la réponse complète.

3. Non récursive: Généralement utilisé par les résolveurs DNS pour chercher une IP spécifique qui n'est pas présente dans leur cache. Le résolveur envoie une requête à un serveur DNS spécifique et se contente d'une seule réponse. Il ne poursuit pas le processus de requête récursive pour obtenir une réponse complète, cela permet de limiter l'utilisation de la bande passante.

### Gestion des noms de domaine public et réservation via les registars :

Quand une entreprise souhaite réserver un nom de domaine accessible publiquement, elle doit passer par un registar (permet de gérer et réserver des noms de domaine) autorisé par le registry du TLD (Top Level Domain) qui correspond à son choix de nom de domaine. Les registars sont très important car ils permettent la gestion des noms de domaine en facilitant la réservation et le renouvellement des noms de domaine. C'est en fait des intermédiaires entre les entreprise et les registries (Registry: base de donnée de tout les sous domaines d'un TLD).

### Délégation de zone

Délégation de zone :

_"La délégation DNS est le processus par lequel un serveur DNS autorise un autre serveur DNS à effectuer des actions faisant autorité au nom de ce serveur. Cela permet une utilisation plus efficace des ressources, en particulier lorsqu'il s'agit de déploiements à grande échelle."_ (1)

C'est un mécanisme qui permet de diviser la gestion du DNS en différentes zones responsables de sous-domaines. Quand une entreprise va réserver un nom de domaine publique, elle doit configurer la délégation de zone pour indiquer au système DNS publique comment trouver la zone correspondante à son nom de domaine. Il faut pour cela ajouter des enregistrements NS au domaine parent.
Exemple: `domaineParent.com.   IN   NS   ns1.domaineParent.com.`

### Menaces courantes liées au DNS et mesures de protection (DNSSEC)

Parmi les menaces courantes liées au DNS, on retrouve:

* Cache poisoning: 

_"le cache poisonong est une technique permettant de leurrer les afin de leur faire croire qu'ils reçoivent une réponse valide à une requête qu'ils effectuent, alors qu'elle est frauduleuse."_ (4)

C'est en fait une attaque dans laquelle un attaquant modifie les infos stockées dans le cache du serveur DNS. L'objectif est de redirigé le trafic vers des sites Web malveillants. L'attaquant envoie des fausses réponses DNS au serveur DNS cible en les faisant passer pour des réponses légitimes provenant de serveurs DNS autoritaires. L'attaquant force donc le serveur DNS à stocker ces fausses informations dans son cache.

* Pharming:

Même principe que le cache poisoning, l'attaquant redirige le trafic d'un utilisateur vers un site Web malveillant en modifiant les paramètres DNS mais généralement utilisé pour voler des informations telles que les identifiants de connexion/données personnelles.

* ID spoofing:

Cette attaque vise à tromper un serveur DNS en modifiant l'identifiant (ID) des requêtes DNS. D'habitude, quand un client envoie une requête DNS à un serveur, celui-ci attribue un ID unique à cette requête. L'ID est utilisé pour faire correspondre les réponses aux requêtes correspondantes.
Lors d'une attaque d'ID spoofing, un attaquant essaie de prédire ou de deviner l'ID d'une requête DNS valide pour fournir une fausse réponse avant que le serveur DNS n'ait la chance de recevoir la véritable réponse. 
L'objectif reste de tromper les utilisateurs et de les rediriger vers des sites Web malveillants de l'attaquant.

* DoS: 

Attaque qui a pour but de rendre un service indisponible en submergeant le serveur DNS de requêtes.

* Tunneling DNS:

Méthode qui permet de contourner les firewalls en utilisant le trafic DNS pour établir des communications avec des machines infectées derrière le firewal en contournant la sécuritée.


Pour contrer ces menaces, des mesures de protection doivent être mises en place. Une solution efficace est l'utilisation du DNSSEC.

## Configuration de DNSSEC dans Bind9

### DNSSEC c'est quoi ?

Le DNSSEC est une sécuritée qui ajoute des mécanismes de protection supplémentaires au DNS. Il utilise des signatures pour garantir "l'intégrité et l'authenticité des données DNS".

En utilisant DNSSEC, les entreprise peuvent renforcer la sécurité de leurs infrastructures DNS et protéger les utilisateurs contre les attaques malveillantes. C'est pourquoi je vais expliquer comment configurer DNSSEC sur bind9...

### Configuration du DNSSEC (SOA externe)

Voici les étapes pour configurer DNSSEC sur bind9 de manière éfficace.

Avant tout, il faut activer DNSSEC dans les `options{ }` de votre fichier `named.conf.options` où `named.conf` en fonction de votre configuration:

`nano /etc/bind/named.conf.options`


## Tests et validation de DNSSEC

## Bibliographie
1. https://powerdmarc.com/fr/dmarc-subdomain-delegation/
2. https://www.varonis.com/fr/blog/dns-kezako
3. https://www.nameshield.com/ressources/lexique/dns-cache-poisoning/
4. https://fr.wikipedia.org/wiki/Empoisonnement_du_cache_DNS
5. http://praveensreenivas.blogspot.com/2016/03/dmz-computing.html
6. https://powerdmarc.com/fr/dns-types-queries-and-servers/amp/
7. https://help.one.com/hc/en-us/articles/115005588149-What-is-a-registry-registrar-and-registrant-
8. https://blog.netim.com/fr/news-netim/comprendre-la-hierarchie-des-institutions-registre-bureau-denregistrement-registrar-revendeur-reseller-et-registrant-1414/
9. https://uname.pingveno.net/blog/index.php/post/2019/03/02/La-d%C3%A9l%C3%A9gation-NS-d-un-sous-domaine%2C-cet-illustre-inconnu
10. https://www.informatiweb-pro.net/admin-systeme/win-server/ws-2012-2012-r2-creer-un-serveur-dns-et-deleguer-des-sous-domaines--4.html
11. https://www.kaspersky.fr/resource-center/definitions/pharming
12. https://fr.wikipedia.org/wiki/Pharming
13. https://www.inetdoc.net/guides/tutoriel-secu/tutoriel.securite.attaquesprotocoles.dns.html
14. https://www.imperva.com/learn/application-security/dns-spoofing/
15. https://en.wikipedia.org/wiki/DNS_spoofing
16. https://www.varonis.com/fr/blog/quest-ce-que-le-dns-tunneling-guide-de-detection
17. https://www.ambient-it.net/dns-tunneling-implementation/
18. https://www.icann.org/resources/pages/dnssec-what-is-it-why-important-2019-03-20-fr
19. https://fr.wikipedia.org/wiki/Domain_Name_System_Security_Extensions
20. https://www.cloudflare.com/fr-fr/dns/dnssec/how-dnssec-works/
21. https://www.digitalocean.com/community/tutorials/how-to-setup-dnssec-on-an-authoritative-bind-dns-server-2
22. https://computingforgeeks.com/secure-bind-dns-server-with-dnssec-keys/
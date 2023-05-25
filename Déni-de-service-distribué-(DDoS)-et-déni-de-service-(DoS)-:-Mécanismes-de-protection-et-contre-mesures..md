# Mécanismes de protection contre les attaques par déni de service distribué (DDoS)

## C'est quoi une attaque DDoS (en détail)

### Définition
Le déni de service distribué (DDoS) est une forme d'attaque informatique visant à rendre un service ou une ressource indisponible en submergeant les ressources d'un système ou d'un réseau avec un trafic excessif. Contrairement à une attaque de déni de service (DoS) classique, où un seul point d'origine est utilisé pour lancer l'attaque, une attaque DDoS implique la coordination d'un grand nombre de machines compromises, appelées « zombies » ou « botnets », réparties sur différents réseaux.

![image](https://github.com/thePFLy/spotifyDisplayer/assets/92318644/7d275b84-f4ed-4572-b3dc-c612ec2afafb)

### But
L'objectif principal des attaques DDoS est de perturber, voire d'interrompre, les services en ligne offerts par une organisation ciblée. Ces attaques peuvent toucher diverses industries, telles que les services bancaires, les fournisseurs de services Internet, les sites de commerce électronique, les plateformes de jeux en ligne, etc. L'ampleur croissante des attaques DDoS est une préoccupation majeure pour les organisations, car elles peuvent entraîner des pertes financières, une détérioration de la réputation, et une baisse de la confiance des utilisateurs.

![image](https://github.com/thePFLy/spotifyDisplayer/assets/92318644/763275e8-3ef0-468b-a618-758deeea249d)


### Techniques

Les différents types d'attaques DDoS ciblent des composants variables d'une connexion réseau. Afin de comprendre comment les différentes attaques DDoS fonctionnent, il est nécessaire de savoir comment la connexion réseau est établie.

Une connexion réseau sur Internet est constituée de nombreux composants distincts, appelés «couches». Comme c'est le cas lors de la construction d'une maison, des fondations à la toiture, chaque couche du modèle est conçue pour un objectif différent.

Le modèle OSI, illustré ci-dessous, est un cadre conceptuel utilisé pour décrire la connectivité réseau en sept couches distinctes.

![image](https://github.com/thePFLy/spotifyDisplayer/assets/92318644/39161eed-afb4-4c79-9bb7-f598f707998e)


Les attaques DDoS sont devenues plus sophistiquées au fil du temps, utilisant des techniques telles que l'amplification du trafic, l'utilisation de botnets de grande envergure, et la diversification des vecteurs d'attaque. Ces attaques peuvent provoquer une congestion du réseau, épuiser les ressources des serveurs ou des dispositifs réseau, et entraîner des temps de réponse excessivement longs pour les utilisateurs légitimes.


## Mécanismes de protection contre les attaques DDoS
Filtrage du trafic :
Le filtrage du trafic est une technique couramment utilisée pour détecter et bloquer les attaques DDoS. Il consiste à analyser le flux de données entrant et à filtrer les paquets en fonction de critères prédéfinis. Les filtres peuvent se baser sur des adresses IP, des protocoles, des ports ou des motifs de trafic suspects. Les solutions de filtrage du trafic peuvent être mises en place au niveau du réseau, des serveurs ou des dispositifs de protection DDoS. Les listes noires et les listes blanches sont également utilisées pour autoriser ou bloquer certaines adresses IP ou plages d'adresses, en fonction de leur réputation ou de leur légitimité.

Limitation de bande passante :
La limitation de bande passante consiste à contrôler la quantité de trafic autorisée sur un réseau ou un système. Cette technique permet de réduire l'impact des attaques DDoS en limitant la bande passante allouée à certains types de trafic, tels que les requêtes provenant de sources suspectes ou les requêtes excessives. Les mécanismes de contrôle du trafic peuvent être basés sur des politiques de gestion du trafic ou sur des systèmes de priorisation du trafic légitime.

Pare-feu :
Les pare-feu jouent un rôle essentiel dans la protection contre les attaques DDoS en surveillant et en contrôlant le flux de trafic entre les réseaux. Ils peuvent être configurés pour bloquer les connexions suspectes ou les requêtes excessives liées aux attaques DDoS. Les pare-feu utilisent des règles de filtrage pour autoriser ou bloquer le trafic en fonction de critères tels que les adresses IP source, les ports, les protocoles ou les motifs de trafic.

Équilibrage de charge :
L'équilibrage de charge est une technique utilisée pour répartir la charge du trafic sur plusieurs serveurs. En répartissant équitablement les requêtes entrantes, cette méthode réduit la vulnérabilité d'un serveur unique face à une attaque DDoS. Les solutions d'équilibrage de charge peuvent être basées sur des matériels ou des logiciels spécialisés qui répartissent le trafic en fonction de différents algorithmes, tels que le round-robin, la pondération ou la répartition basée sur la charge du serveur.

Distribution géographique des serveurs :
La distribution géographique des serveurs consiste à déployer des serveurs dans différentes régions géographiques, répartissant ainsi les ressources et réduisant la vulnérabilité aux attaques DDoS. En répartissant les serveurs dans des endroits géographiquement distincts, les attaques DDoS qui ciblent un seul emplacement sont moins susceptibles de réussir. De plus, cette approche permet de réduire la latence pour les utilisateurs éloignés et d'améliorer la résilience face aux attaques DDoS.

Il est important de noter que ces mécanismes de protection doivent être utilisés en complément les uns des autres pour renforcer la sécurité globale contre les attaques DDoS. Chaque technique a ses propres avantages et limites, et une approche multicouche est recommandée pour une protection efficace contre les attaques DDoS.


## Contre-mesures et bonnes pratiques
La planification et la préparation sont des éléments essentiels pour faire face aux attaques DDoS. Il est important d'établir des plans de continuité des activités et des plans d'intervention d'urgence qui définissent les actions à prendre en cas d'attaque. Ces plans devraient inclure des procédures de réponse aux incidents, des mécanismes de communication interne et externe, ainsi que des mesures de sauvegarde et de récupération des données. La planification préalable permet de réduire les temps d'arrêt et de minimiser l'impact des attaques sur les activités de l'organisation.

En ce qui concerne la configuration et la gestion des infrastructures réseau, certaines bonnes pratiques peuvent aider à réduire la vulnérabilité aux attaques DDoS. Il est recommandé de mettre à jour régulièrement les systèmes d'exploitation, les applications et les dispositifs réseau avec les derniers correctifs de sécurité. La segmentation du réseau en sous-réseaux peut également limiter la propagation des attaques. De plus, l'utilisation de listes blanches pour autoriser uniquement le trafic nécessaire et la désactivation des services inutilisés peuvent réduire les surfaces d'attaque potentielles.

La sensibilisation et la formation des utilisateurs sont des aspects cruciaux de la prévention des attaques DDoS. Les utilisateurs doivent être informés des risques liés aux attaques DDoS et des bonnes pratiques à suivre pour les éviter. Cela peut inclure l'identification des signes avant-coureurs d'une attaque DDoS, tels qu'une lenteur excessive du réseau ou des problèmes de disponibilité des services. Les utilisateurs doivent également être conscients des erreurs de configuration courantes, telles que l'utilisation de mots de passe faibles ou la négligence des mises à jour de sécurité, qui pourraient faciliter les attaques.

En résumé, la planification et la préparation, la configuration et la gestion des infrastructures réseau, ainsi que la sensibilisation et la formation des utilisateurs sont des éléments clés pour faire face aux attaques DDoS. En adoptant ces contre-mesures et bonnes pratiques, les organisations peuvent améliorer leur résilience face aux attaques DDoS et minimiser les perturbations potentielles sur leurs services et leurs activités.

## Études de cas et exemples réels

Les attaques DDoS ont eu un impact significatif sur de nombreuses organisations et services en ligne. Voici quelques exemples concrets d'attaques DDoS et les mesures de protection qui ont été mises en place :

* Attaque DDoS contre GitHub (2018) :
    Cette attaque a utilisé une technique d'amplification basée sur le protocole Memcached pour générer un trafic massif vers les serveurs de GitHub. L'attaque a atteint un pic de 1,35 térabits par seconde (Tbps), ce qui a rendu les services de GitHub indisponibles pendant plusieurs minutes. Pour se défendre contre cette attaque, GitHub a rapidement réagi en mettant en place un système de mitigation du trafic et en travaillant en étroite collaboration avec les fournisseurs de services Internet pour filtrer le trafic malveillant. Ils ont également mis en place une surveillance continue pour détecter et atténuer les futures attaques.

* Attaque DDoS contre Dyn DNS (2016) :
    Cette attaque a ciblé les serveurs DNS de Dyn, un important fournisseur de services DNS, et a perturbé l'accès à de nombreux sites Web populaires tels que Twitter, Reddit et Netflix. L'attaque a été réalisée en exploitant des milliers d'appareils IoT mal sécurisés, tels que des caméras de surveillance, pour inonder les serveurs DNS de requêtes. Les mesures de protection mises en place après cette attaque ont inclus l'amélioration de la sécurité des appareils IoT, la mise en place de mécanismes de détection des flux de trafic anormaux et la diversification des infrastructures DNS pour réduire l'impact potentiel d'attaques futures.

* Attaque DDoS contre le fournisseur de services Cloudflare (2014) :
    Cloudflare, un fournisseur de services de sécurité et de mise en cache, a été la cible d'une attaque DDoS d'une ampleur record de 400 Gbps. L'attaque a été principalement mitigée en utilisant des techniques d'analyse comportementale pour détecter les modèles de trafic malveillant et en utilisant des systèmes d'analyse en temps réel pour adapter les mécanismes de blocage. Cloudflare a également utilisé une infrastructure mondiale distribuée pour répartir la charge du trafic et minimiser les effets de l'attaque.

Ces exemples d'attaques DDoS mettent en évidence l'importance de la réactivité et de la mise en place de mécanismes de protection solides. Les organisations touchées ont adopté des mesures de mitigation, telles que le filtrage du trafic, la surveillance continue et la diversification des infrastructures, pour réduire l'impact des attaques et maintenir la disponibilité des services.

## Conclusion

En conclusion, les attaques DDoS représentent une menace sérieuse pour les organisations et les services en ligne. Il est essentiel de mettre en place des mécanismes de protection robustes, tels que le filtrage du trafic, la limitation de bande passante, l'utilisation de pare-feu, l'équilibrage de charge et la distribution géographique des serveurs. De plus, la planification et la préparation sont des aspects clés pour faire face aux attaques DDoS, ainsi que la sensibilisation et la formation des utilisateurs.

Il est important de rester à jour avec les dernières techniques d'attaque et de défense contre les attaques DDoS, car les attaquants continuent d'évoluer leurs tactiques. En suivant les bonnes pratiques et en tirant des leçons des études de cas et des exemples réels, les organisations peuvent améliorer leur résilience face aux attaques DDoS et maintenir la disponibilité de leurs services pour les utilisateurs légitimes.

## Bibliographie
1. Akamai ,[ Qu'est-ce qu'une attaque DDoS ? ](https://www.akamai.com/fr/glossary/what-is-ddos), consulté le 24/05/2023
2. Kaspersky ,[Qu'est-ce qu'une attaque DDoS ?](https://www.kaspersky.fr/resource-center/threats/ddos-attacks), consulté le 24/05/2023
3. Mathilde Saliou ,[C'est quoi, une attaque collective par saturation de service ?](https://www.numerama.com/cyberguerre/1099384-quest-ce-quune-attaque-ddos.html),  25 septembre 2022, consulté le 24/05/2023
4. Cloudfare ,[Comment fonctionne une attaque DDoS](https://www.cloudflare.com/fr-fr/learning/ddos/what-is-a-ddos-attack/), consulté le 24/05/2023
5. One ,[Qu’est-ce que le DDoS ?](https://www.one.com/fr/securite-de-site-web/qu-est-ceque-attaques-force-brute-ddos), consulté le 24/05/2023
6. Frandroid ,[Qu’est-ce qu’une attaque DDoS ?](https://www.frandroid.com/culture-tech/securite-applications/1628765_quest-ce-quune-attaque-ddos), 22 mai 2023, consulté le 24/05/2023
7. Combell ,[Qu’est-ce qu’une attaque DDoS, et comment puis-je m’en protéger ?](https://www.combell.com/fr/blog/comment-proteger-votre-site-web-contre-les-attaques-ddos/), 12 mai 2021, consulté le 24/05/2023
8. ANSSI ,[Comprendre et anticiper les attaques DDoS](https://www.ssi.gouv.fr/uploads/2015/03/NP_Guide_DDoS.pdf), consulté le 24/05/2023
9. Christophe Auberger ,[Comment se protéger des attaques DDoS](https://www.journaldunet.com/solutions/dsi/1150228-comment-se-proteger-des-attaques-ddos/),  17 février 2015, consulté le 24/05/2023
10. Ahona Rudra ,[Mesures à prendre pour prévenir les attaques DDoS](https://powerdmarc.com/fr/steps-to-prevent-ddos-attacks/), 29 septembre 2022, consulté le 24/05/2023
11. AfricaCyberMag ,[Comprendre et se protéger des DDoS](https://cybersecuritymag.africa/index.php/comprendre-et-se-proteger-des-ddos), 21 avril 2023, consulté le 24/05/2023
12. Cloudflare ,[Famous DDoS attacks | The largest DDoS attacks of all time](https://www.cloudflare.com/learning/ddos/famous-ddos-attacks/), consulté le 25/05/2023
13. Lily Hay Newman ,[GitHub Survived the Biggest DDoS Attack Ever Recorded](https://www.wired.com/story/github-ddos-memcached/), 1 mars 2018, consulté le 25/05/2023
14. Wikipedia ,[Cyberattaque de 2016 contre Dyn](https://fr.wikipedia.org/wiki/Cyberattaque_de_2016_contre_Dyn), 25 mai 2022, consulté le 25/05/2023
15. Jérôme Cartegini ,[GitHub subit une attaque DDoS massive sans précédent](https://www.lesnumeriques.com/informatique/github-subit-attaque-ddos-massive-sans-precedent-n72155.html), 6 mars 2018, consulté le 25/05/2023
16. Fabrice Clerc ,[Retour sur l’attaque DDoS contre DYN DNS](http://www.mtom-mag.com/article2905.html), octobre 2016, consulté le 25/05/2023
17. Jean Elyan ,[10 choses à savoir sur les attaques DDoS massives contre Dyn](https://www.lemondeinformatique.fr/actualites/lire-10-choses-a-savoir-sur-les-attaques-ddos-massives-contre-dyn-66325.html), 25 octobre 2016, consulté le 25/05/2023
18. Wikipedia ,[Cloudflare](https://fr.wikipedia.org/wiki/Cloudflare), 16 septembre 2022, consulté le 25/05/2023
19. DataNews ,[Cloudflare enregistre le plus grande attaque DDoS à ce jour](https://datanews.levif.be/actualite/cloudflare-enregistre-le-plus-grande-attaque-ddos-a-ce-jour/), 14 février 2022, consulté le 25/05/2023
20. OVH ,[ Qu’est-ce qu’une attaque DDoS ? ](https://www.ovhcloud.com/fr/security/anti-ddos/ddos-definition/), consulté le 25/05/2023
# Syllabus — Modèle OSI & TCP/IP

## 1. Fiche signalétique

| Élément | Valeur |
|---|---|
| Intitulé du module | Modèle OSI & TCP/IP |
| Titres RNCP visés | RNCP42463 — TP Technicien supérieur systèmes et réseaux<br>RNCP37680 — TP Administrateur d'infrastructures sécurisées |
| Blocs optionnels visés | Aucun |
| Durée | 0,5 jour, soit 3 h 30 |
| Langue | Français |
| Version du cours | v1.1.0 |

## 2. Public visé

Ce module s'adresse aux apprenants qui préparent l'un des deux titres visés :
le TP Technicien supérieur systèmes et réseaux (RNCP42463) ou le TP
Administrateur d'infrastructures sécurisées (RNCP37680).

Il leur apporte le vocabulaire commun des réseaux. En TSSR, le modèle en
couches fournit une méthode de dépannage : on vérifie les couches une par une.
En AIS, il permet d'organiser la sécurité : chaque couche a ses attaques et ses
contre-mesures.

## 3. Prérequis

- Utiliser un poste Windows ou Linux et un terminal.
- Avoir déjà rencontré une adresse IP.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin de ce cours, les apprenants sauront :

1. Expliquer pourquoi on décrit les réseaux en couches.
2. Citer les sept couches du modèle OSI, dans l'ordre, avec le rôle de chacune.
3. Associer à chaque couche son unité de données, son type d'adresse, ses équipements et quelques protocoles.
4. Décrire l'encapsulation d'une donnée, de l'application jusqu'au câble, et le chemin inverse.
5. Faire correspondre les quatre couches du modèle TCP/IP à celles d'OSI.
6. Situer une panne ou une attaque sur la bonne couche, et choisir la commande qui la vérifie.

### Contribution aux blocs de compétences

Le module travaille les compétences suivantes, telles que déclarées dans
`RNCP.yaml` :

| Titre | Bloc | Compétence travaillée |
|---|---|---|
| RNCP42463 — TP Technicien supérieur systèmes et réseaux | BC02 — Exploiter les éléments de l'infrastructure | Exploiter un réseau IP |
| RNCP37680 — TP Administrateur d'infrastructures sécurisées | BC01 — Administrer et sécuriser les infrastructures | Administrer et sécuriser les infrastructures réseaux |
| RNCP37680 — TP Administrateur d'infrastructures sécurisées | BC03 — Participer à la gestion de la cybersécurité | Participer à la détection et au traitement des incidents de sécurité |

## 5. Programme

Le module se déroule sur une demi-journée, pour une durée totale de 3 h 30.

| Séquence | Contenu | Durée |
|---|---|---|
| Accueil et objectifs | Présentation des objectifs pédagogiques et du parcours en cinq chapitres. | 10 min |
| Chapitre 1 — Pourquoi un modèle en couches ? | Problème de l'interopérabilité, protocole et service, historique des modèles OSI et TCP/IP. | 20 min |
| Chapitre 2 — Le modèle OSI, couche par couche | Les sept couches : rôle, unité de données, adressage, équipements et protocoles. Exercice de rangement dans les couches. | 40 min |
| Pause | — | 15 min |
| Chapitre 3 — L'encapsulation | En-têtes ajoutés puis retirés, trajet à travers un switch et un routeur, ARP, lecture d'une capture Wireshark. | 35 min |
| Chapitre 4 — Le modèle TCP/IP | Les quatre couches et leur correspondance avec OSI, choix entre TCP et UDP, poignée de main, ports courants. | 30 min |
| Chapitre 5 — Diagnostiquer et sécuriser par couche | Méthode de dépannage, commandes Windows et Linux, attaques et contre-mesures par couche, types de pare-feu. | 40 min |
| Quiz final et correction | Dix questions couvrant l'ensemble du cours, corrigées en séance. | 20 min |
| **Total** | | **3 h 30** |

## 6. Méthodes pédagogiques

- Exposé illustré, appuyé sur des schémas et des tableaux.
- Démonstrations en ligne de commande sous Windows et sous Linux : `ipconfig`/`ip`, `ping`, `arp`, `nslookup`/`dig`, `Test-NetConnection`/`nc`, `curl`.
- Exercices de vérification de compréhension à la fin des chapitres, avec correction fournie.
- Analyse commentée d'une capture Wireshark, couche par couche.
- Quiz final de dix questions, corrigé en séance.

## 7. Moyens

- Support de cours : cinq chapitres, un glossaire et les diapositives de la séance.
- Poste de travail Windows ou Linux disposant d'un terminal et des commandes réseau employées dans le cours.
- Extrait de capture Wireshark commenté, fourni dans le support.

## 8. Modalités d'évaluation

L'évaluation est formative :

- exercices de vérification de compréhension à la fin des chapitres, avec leurs corrections ;
- exercice de rangement d'éléments dans les couches OSI, au chapitre 2 ;
- quiz final de dix questions, corrigé en séance, portant sur les sept couches, l'encapsulation, TCP/IP, les ports, le diagnostic et la sécurité par couche.

## 9. Accessibilité

Les supports sont fournis en Markdown et en diapositives. Les chapitres sont
structurés par titres, les schémas et les tableaux sont légendés, et un glossaire
reprend les termes techniques. Les exercices et le quiz sont accompagnés de
leurs corrections. Les adaptations individuelles relèvent de l'organisme de
formation qui organise la session.

## 10. Ressources

- [RFC 1122](https://www.rfc-editor.org/rfc/rfc1122) — description de référence des couches TCP/IP côté hôte.
- [Recommandation UIT-T X.200](https://www.itu.int/rec/T-REC-X.200) — modèle OSI, texte identique à la norme ISO/IEC 7498-1.
- [Wireshark](https://www.wireshark.org/) et ses [captures d'exemple](https://wiki.wireshark.org/SampleCaptures).
- [FrameIP](https://www.frameip.com/) — en-têtes des principaux protocoles, champ par champ.
- [Cisco Networking Academy](https://www.netacad.com/) — Packet Tracer pour suivre l'encapsulation étape par étape.
- [ANSSI](https://cyber.gouv.fr/) — guides de recommandations de sécurité des réseaux.
- Dépôt du cours : <https://github.com/DiginamicAcademy/TSSR-AIS-Modele-OSI-TCP-IP>.

## 11. Mise à jour

Documents générés le 3 décembre 2026 à partir de la version v1.1.0 du cours
public. Les intitulés des titres et des blocs RNCP sont ceux publiés par France
Compétences, qui fait foi.

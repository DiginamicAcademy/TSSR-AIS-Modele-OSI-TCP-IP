# Syllabus : Modèle OSI & TCP/IP

## 1. Fiche signalétique

| Élément | Valeur |
|---|---|
| Intitulé du module | Modèle OSI & TCP/IP |
| Titres RNCP visés | **TP - Technicien supérieur systèmes et réseaux** (RNCP42463), niveau 5, délivré par le Ministère du Travail et des Solidarités<br>**TP - Administrateur d'infrastructures sécurisées** (RNCP37680), niveau 6, délivré par le Ministère du Travail et des Solidarités |
| Blocs optionnels visés | Aucun |
| Durée | 0,5 jour, soit 3 h 30 |
| Langue | Français |
| Mode de déroulement | Présentiel, distanciel ou mixte |
| Encadrement | Formation animée par un formateur ou une formatrice |
| Version du cours | v1.1.2 |

## 2. Public visé

Ce module s'adresse aux apprenants qui préparent l'un des deux titres visés :
le TP - Technicien supérieur systèmes et réseaux (RNCP42463), niveau 5, ou le
TP - Administrateur d'infrastructures sécurisées (RNCP37680), niveau 6.

Il leur apporte le vocabulaire commun des réseaux. En TSSR, le modèle en
couches fournit une méthode de dépannage : on vérifie les couches une par une.
En AIS, il permet d'organiser la sécurité : chaque couche a ses attaques et ses
contre-mesures.

## 3. Prérequis

- Utiliser un poste Windows ou Linux et un terminal.
- Avoir déjà rencontré une adresse IP.

## 4. Objectifs pédagogiques et contribution aux blocs de compétences

### Objectifs pédagogiques

À la fin de ce cours, les apprenants sauront :

1. Expliquer pourquoi on décrit les réseaux en couches.
2. Citer les sept couches du modèle OSI, dans l'ordre, avec le rôle de chacune.
3. Associer à chaque couche son unité de données, son type d'adresse, ses équipements et quelques protocoles.
4. Décrire l'encapsulation d'une donnée, de l'application jusqu'au câble, et le chemin inverse.
5. Faire correspondre les quatre couches du modèle TCP/IP à celles d'OSI.
6. Situer une panne ou une attaque sur la bonne couche, et choisir la commande qui la vérifie.

### Contribution aux blocs de compétences

Le module travaille les compétences suivantes :

| Titre | Bloc | Compétence travaillée |
|---|---|---|
| RNCP42463, TP - Technicien supérieur systèmes et réseaux | RNCP42463BC02 : Exploiter les éléments de l'infrastructure | Exploiter un réseau IP |
| RNCP37680, TP - Administrateur d'infrastructures sécurisées | RNCP37680BC01 : Administrer et sécuriser les infrastructures | Administrer et sécuriser les infrastructures réseaux |
| RNCP37680, TP - Administrateur d'infrastructures sécurisées | RNCP37680BC03 : Participer à la gestion de la cybersécurité | Participer à la détection et au traitement des incidents de sécurité |

## 5. Programme

Le module se déroule sur une demi-journée, de 9h00 à 12h30, soit 3 h 30. La
pause déjeuner s'étend de 12h30 à 13h30.

### Demi-journée, de 9h00 à 12h30

| Horaire | Séquence | Contenu | Durée |
|---|---|---|---|
| 9h00 - 9h10 | Accueil et objectifs | Présentation des objectifs pédagogiques et du parcours en cinq chapitres. | 10 min |
| 9h10 - 9h30 | Chapitre 1, Pourquoi un modèle en couches ? | Problème de l'interopérabilité, protocole et service, historique des modèles OSI et TCP/IP. | 20 min |
| 9h30 - 10h10 | Chapitre 2, Le modèle OSI, couche par couche | Les sept couches : rôle, unité de données, adressage, équipements et protocoles. Exercice de rangement dans les couches. | 40 min |
| 10h10 - 10h25 | Pause | Pause en milieu de matinée. | 15 min |
| 10h25 - 11h00 | Chapitre 3, L'encapsulation | En-têtes ajoutés puis retirés, trajet à travers un switch et un routeur, ARP, lecture d'une capture Wireshark. | 35 min |
| 11h00 - 11h30 | Chapitre 4, Le modèle TCP/IP | Les quatre couches et leur correspondance avec OSI, choix entre TCP et UDP, poignée de main, ports courants. | 30 min |
| 11h30 - 12h10 | Chapitre 5, Diagnostiquer et sécuriser par couche | Méthode de dépannage, commandes Windows et Linux, attaques et contre-mesures par couche, types de pare-feu. | 40 min |
| 12h10 - 12h30 | Quiz final et correction | Dix questions couvrant l'ensemble du cours, corrigées en séance. | 20 min |
| **Total** | | | **3 h 30** |

## 6. Méthodes pédagogiques

La formation est animée par un formateur ou une formatrice, qui peut intervenir
en présentiel ou à distance selon le mode retenu.

- Exposé illustré, appuyé sur des schémas et des tableaux.
- Démonstrations en ligne de commande sous Windows et sous Linux : `ipconfig`/`ip`, `ping`, `arp`, `nslookup`/`dig`, `Test-NetConnection`/`nc`, `curl`.
- Exercices de vérification de compréhension à la fin des chapitres, avec correction fournie.
- Analyse commentée d'une capture Wireshark, couche par couche.
- Quiz final de dix questions, corrigé en séance.

## 7. Moyens

- Support de cours : cinq chapitres, un glossaire et les diapositives de la séance.
- Poste de travail Windows ou Linux disposant d'un terminal et des commandes réseau employées dans le cours.
- Extrait de capture Wireshark commenté, fourni dans le support.
- La formation peut se dérouler en présentiel, à distance ou en mode mixte. Un formateur ou une formatrice accompagne les apprenants, sur place ou à distance selon le mode retenu.

## 8. Modalités d'évaluation

L'évaluation est formative :

- exercices de vérification de compréhension à la fin des chapitres, avec leurs corrections ;
- exercice de rangement d'éléments dans les couches OSI, au chapitre 2 ;
- quiz final de dix questions, corrigé en séance, portant sur les sept couches, l'encapsulation, TCP/IP, les ports, le diagnostic et la sécurité par couche.

## 9. Accessibilité

Les supports sont fournis en Markdown et en diapositives. Les chapitres sont
structurés par titres, les schémas et les tableaux sont légendés, et un glossaire
reprend les termes techniques. Les exercices et le quiz sont accompagnés de
leurs corrections.

La formation peut se dérouler en présentiel, à distance ou en mode mixte. À
distance, un poste équipé d'un terminal et d'une connexion réseau est
nécessaire. Les adaptations individuelles relèvent de l'organisme de formation
qui organise la session.

## 10. Ressources

### Chapitres du cours

- **Chapitre 1, Pourquoi un modèle en couches ?** Il montre pourquoi les réseaux se décrivent en couches, distingue protocole et service et retrace l'histoire des modèles OSI et TCP/IP. Il contribue à l'objectif 1, "Expliquer pourquoi on décrit les réseaux en couches", en donnant le problème d'interopérabilité et les raisons du découpage. Il prépare l'objectif 5 en présentant l'origine des deux modèles.
- **Chapitre 2, Le modèle OSI, couche par couche.** Il décrit les sept couches avec leur rôle, leur unité de données, leur adressage, leurs équipements et leurs protocoles, puis propose un exercice de rangement. Il contribue aux objectifs 2 et 3, "Citer les sept couches du modèle OSI, dans l'ordre, avec le rôle de chacune" et "Associer à chaque couche son unité de données, son type d'adresse, ses équipements et quelques protocoles". L'exercice fait décider de la couche de chaque élément.
- **Chapitre 3, L'encapsulation.** Il suit le trajet d'une donnée, des en-têtes ajoutés puis retirés à la lecture d'une capture Wireshark, en passant par le switch, le routeur et ARP. Il contribue à l'objectif 4, "Décrire l'encapsulation d'une donnée, de l'application jusqu'au câble, et le chemin inverse", en faisant nommer la PDU de chaque étape et dire ce que chaque équipement lit et modifie. Il renforce l'objectif 3 en rattachant équipements et adresses à leur couche.
- **Chapitre 4, Le modèle TCP/IP.** Il présente les quatre couches, leur correspondance avec OSI, le choix entre TCP et UDP, la poignée de main et les ports courants. Il contribue à l'objectif 5, "Faire correspondre les quatre couches du modèle TCP/IP à celles d'OSI", et complète l'objectif 3 pour les ports et les protocoles de transport.
- **Chapitre 5, Diagnostiquer et sécuriser par couche.** Il expose une méthode de dépannage couche par couche, les commandes Windows et Linux associées, les attaques et contre-mesures de chaque couche et les types de pare-feu. Il contribue à l'objectif 6, "Situer une panne ou une attaque sur la bonne couche, et choisir la commande qui la vérifie", en faisant mener un diagnostic complet et choisir l'outil de vérification. Il mobilise les objectifs 2 à 5 pour interpréter chaque symptôme.
- **Glossaire.** Il rassemble les définitions des termes du cours, avec la couche OSI concernée. Il soutient l'ensemble des objectifs en fixant le vocabulaire employé dans les chapitres et dans le quiz.
- **Diapositives de la séance.** Elles reprennent les schémas et les tableaux des cinq chapitres pour l'exposé et le quiz. Elles appuient l'ensemble des objectifs pendant la séance et servent de support de révision avant le quiz final.

### Références externes

- [RFC 1122](https://www.rfc-editor.org/rfc/rfc1122) : description de référence des couches TCP/IP côté hôte.
- [Recommandation UIT-T X.200](https://www.itu.int/rec/T-REC-X.200) : modèle OSI, texte identique à la norme ISO/IEC 7498-1.
- [Wireshark](https://www.wireshark.org/) et ses [captures d'exemple](https://wiki.wireshark.org/SampleCaptures) : analyseur de trames et captures commentées.
- [FrameIP](https://www.frameip.com/) : en-têtes des principaux protocoles, champ par champ.
- [Cisco Networking Academy](https://www.netacad.com/) : Packet Tracer pour suivre l'encapsulation étape par étape.
- [ANSSI](https://cyber.gouv.fr/) : guides de recommandations de sécurité des réseaux.

## 11. Mise à jour

- Dernière mise à jour : 7 décembre 2026.
- Version du cours : v1.1.2.
- Référentiel RNCP consulté le 7 décembre 2026 : fiches [RNCP42463](https://www.francecompetences.fr/recherche/rncp/42463/) et [RNCP37680](https://www.francecompetences.fr/recherche/rncp/37680/).

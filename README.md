# Compte rendu — TP 2 : Architectures 2-tiers et 3-tiers

**Université Cheikh Anta Diop de Dakar**
École Supérieure Polytechnique — Département Génie Informatique

**Auteurs :** Djamilatou Bikami Diop · Ahmadou Bator Samb

---

## Environnement

- **Windows** : tier 1 (vu par le serveur sous `192.168.81.1`)
- **VM1** `192.168.81.133` : serveur de données MariaDB
- **VM2** `192.168.81.134` : serveur d'application Apache + PHP (3-tiers) et second poste client (2-tiers)

**Adaptations au réseau réel :**

- `SERVEUR_BDD` (`client_lourd.py`) et `BDD_HOTE` (`config.php`) = `192.168.81.133`
- compte `app_scolarite` créé pour `192.168.81.134` dans `utilisateurs_tp2.sql`
- règle `ufw` autorisant le port 3306 depuis `192.168.81.134`
- application web : `http://192.168.81.134/scolarite/`

## Sommaire

1. [L'application en 2-tiers (client lourd)](#partie-1--lapplication-en-2-tiers-client-lourd)
2. [La même application en 3-tiers](#partie-2--la-même-application-en-3-tiers)
3. [Faire évoluer une règle métier (v1.1)](#partie-3--faire-évoluer-une-règle-métier-v11)
4. [Volume de données et réseau](#partie-4--volume-de-données-et-réseau)
5. [Sécurité : fermer l'accès direct à la base](#partie-5--sécurité--fermer-laccès-direct-à-la-base)
6. [Synthèse](#synthèse)

---

## Partie 1 — L'application en 2-tiers (client lourd)

**Capture 1 — `client_lourd.py` sur Windows : relevé de ESP260001 et classement**

![Capture 1](images/capture-1.png)

**Capture 2 — `client_lourd.py` sur VM2 : relevé de ESP260001 et classement**

![Capture 2](images/capture-2.png)

### Q1. Présentation, logique métier, accès aux données

| Couche | Lignes de `client_lourd.py` | Machine |
| --- | --- | --- |
| Présentation | `print(...)` de `lister_etudiants`, `releve`, `classement` (l. 54, 63, 69, 73, 89-93) ; menu et `input()` dans `main` (l. 96-113) | Poste client |
| Logique métier | `SEUIL_VALIDATION` (l. 29) ; `moyenne()` pondérée (l. 39-42) ; décision VALIDÉ / NON VALIDÉ (l. 72) ; regroupement, tri, rang et décompte des admis (l. 85-93) | Poste client |
| Accès aux données | paramètres et `connexion()` (l. 22-36) ; requêtes `cur.execute` (l. 52, 58, 64-66, 80-81) ; `octets_recus` (l. 45-48) | Poste client |

Les trois couches s'exécutent toutes sur le poste client (Windows ou VM2) ; le serveur MariaDB ne fait que stocker et renvoyer des lignes.

### Q2. Ce que révèle le programme

Le fichier contient en clair l'adresse du serveur (`192.168.81.133`), le port 3306, le compte `etudiant`, son mot de passe (`Etudiant@2026`) et le nom de la base. Avec ces informations, l'étudiant peut :

- se connecter directement avec HeidiSQL ou `mariadb` ;
- lire toute la base (étudiants, e-mails, notes de tous, avec le droit `SELECT` sur `scolarite.*`) ;
- contourner les règles du programme ;
- et même saturer le serveur (par exemple avec `SLEEP`).

### Q3. Déploiement sur 300 postes

Il aurait fallu installer sur chacun des 300 postes Python, le module `pymysql` et le fichier `client_lourd.py` (avec ses identifiants), puis recommencer sur les 300 postes à chaque modification.

---

## Partie 2 — La même application en 3-tiers

**Capture 3 — relevé de ESP260001 dans le navigateur (`http://192.168.81.134/scolarite/`)**

![Capture 3](images/capture-3.png)

**Capture 4 — page Classement dans le navigateur**

![Capture 4](images/capture-4.png)

### Q4. Mêmes résultats ?

Oui : moyenne de ESP260001 = **10,75 / 20 (VALIDÉ)** et **18 admis sur 30** dans les deux architectures. C'est indispensable pour que la comparaison ne porte que sur l'architecture : mêmes données et mêmes règles, la seule variable est l'endroit où s'exécutent les couches.

### Q5. Installation côté Windows

Rien : le navigateur déjà présent suffit. En 2-tiers, il a fallu installer Python, `pymysql` et le programme (Q3). Le coût de déploiement par poste passe de trois éléments à zéro.

### Q6. Requête vers `config.php`

Le serveur répond `HTTP/1.1 200 OK` avec un corps vide (`Content-Length: 0`). Apache confie le fichier `.php` à l'interpréteur PHP, qui l'exécute (il ne fait que définir des constantes) et n'envoie que sa sortie, ici nulle. Le code source, donc le mot de passe, reste sur VM2 ; il ne circule que de VM2 vers VM1.

**Capture 5 — `curl.exe -i http://192.168.81.134/scolarite/inc/config.php`**

![Capture 5](images/capture-5.png)

### Q7. Nombre de comptes MariaDB

- **3-tiers :** un seul compte, `app_scolarite@192.168.81.134`, quel que soit le nombre d'utilisateurs, et utilisable uniquement depuis VM2.
- **2-tiers :** au minimum un compte partagé (`etudiant`) distribué dans le programme, ou un compte par utilisateur (des centaines), ce qui est ingérable ; avec un compte partagé on ne sait plus qui fait quoi.

**Capture 6 — `SELECT user, host FROM mysql.user;` sur VM1**

![Capture 6](images/capture-6.png)

### Q8. Code source de la page (Ctrl+U)

Aucune trace de SQL, de la règle de calcul ni de mot de passe. Le navigateur reçoit uniquement du HTML déjà généré (tableaux avec les résultats), une feuille de style et un lien vers les autres pages ; il ne voit pas comment ces résultats ont été obtenus.

**Capture 7 — code source de la page de relevé (Ctrl+U)**

![Capture 7](images/capture-7.png)

---

## Partie 3 — Faire évoluer une règle métier (v1.1)

### Q9. 2-tiers : deux postes, deux versions

| Résultat pour ESP260011 | Windows (v1.0) | VM2 (v1.1) |
| --- | --- | --- |
| Moyenne | 12,55 | 12,55 |
| Décision | VALIDÉ | NON VALIDÉ (MAT = 7,5 < 8) |
| Admis | 18 / 30 | 16 / 30 |

**Capture 8 — 2-tiers : relevé de ESP260011 et admis sur Windows (v1.0)**

![Capture 8 (relevé)](images/capture-8-a.png)

![Capture 8 (admis)](images/capture-8-b.png)

**Capture 9 — 2-tiers : relevé de ESP260011 et admis sur VM2 (v1.1)**

![Capture 9](images/capture-9.png)

Le même étudiant est validé ou non selon le poste utilisé, et le nombre d'admis diffère. Pour un service de scolarité : décisions injustes et contestables, procès-verbaux incohérents, perte de crédibilité, recours des étudiants.

### Q10. Évolution en 3-tiers

Un seul fichier (`inc/metier.php`) sur une seule machine (VM2). Tous les utilisateurs en bénéficient dès le rechargement suivant de la page, sans rien installer chez eux : Windows et VM2 voient la même décision.

**Capture 10 — 3-tiers : relevé de ESP260011 en v1.1, vu depuis Windows**

![Capture 10](images/capture-10.png)

### Q11. Où intervenir

- **2-tiers :** dans `client_lourd.py`, dans `releve()` et dans le décompte des admis de `classement()` (en Python, après avoir rapatrié les notes), et **sur chaque poste**.
- **3-tiers :** une seule fois dans `metier.php` sur VM2 (`releve()` et `classement()`, par exemple avec `MIN(n.valeur)` dans la requête SQL), sans toucher à VM1.

Le calcul de la moyenne par le SGBD ne change rien à cette logique : la règle se modifie là où s'exécute la logique métier.

---

## Partie 4 — Volume de données et réseau

### Q12. Mesures (20 000 étudiants, 120 000 notes ajoutés)

| Mesure | 2-tiers | 3-tiers |
| --- | --- | --- |
| Lignes ou octets reçus par le poste client | 120 180 lignes ; ≈ 2,5 Mio | 1 page HTML de quelques Kio (10 lignes de classement) |
| Temps de calcul du classement | 635 ms (rapatriement + calcul Python) | 828 ms (affiché par la page) |
| Machine qui a effectué le calcul | Le poste client | Le SGBD sur VM1 (SQL), appelé par VM2 |

**Capture 11 — classement 2-tiers avec le volume (lignes rapatriées, ms, Kio, admis)**

![Capture 11](images/capture-11.png)

**Capture 12 — classement 3-tiers avec le volume (page web, durée affichée)**

![Capture 12](images/capture-12.png)

L'écart vient de l'endroit du calcul : en 2-tiers toutes les notes traversent le réseau pour être traitées sur le client ; en 3-tiers le calcul est fait à côté des données et seul le résultat (10 lignes) est transmis.

Pour 300 postes sur une liaison à 10 Mbit/s : 300 × 2,5 Mio ≈ 6 000 Mbit, soit environ **10 minutes** de saturation si les requêtes sont simultanées, contre moins d'une seconde pour quelques Kio par poste en 3-tiers. Sur une connexion mobile, le 2-tiers serait lent et coûteux en données.

### Q13. `Bytes_sent`

`Bytes_sent` (`SHOW SESSION STATUS`) est le nombre d'octets envoyés par le serveur sur cette connexion depuis son ouverture ; la différence avant/après la requête donne le volume de la réponse. La mesure est honnête car elle est faite par le serveur, indépendamment du code du client, et compte les octets réellement envoyés (réponse et protocole) au lieu d'une estimation faite sur les objets Python.

---

## Partie 5 — Sécurité : fermer l'accès direct à la base

**Capture 13 — `sudo ufw status numbered` sur VM1**

![Capture 13](images/capture-13.png)

**Capture 14 — `client_lourd.py` sur Windows après le pare-feu (connexion impossible)**

![Capture 14](images/capture-14.png)

**Capture 15 — application web rechargée depuis Windows (toujours fonctionnelle)**

![Capture 15](images/capture-15.png)

### Q14. Effet du pare-feu

- **2-tiers :** `client_lourd.py` ne peut plus se connecter (connexion impossible, délai dépassé) car le port 3306 de VM1 n'est plus joignable depuis Windows.
- **3-tiers :** l'application web continue de fonctionner, puisque seul VM2 (`192.168.81.134`) a besoin d'atteindre MariaDB.

On ne peut pas appliquer cette protection en 2-tiers car chaque poste client est un client de la base : il faudrait ouvrir le port 3306 à tous les postes (300, adresses variables, accès mobiles), ce qui revient à exposer la base.

### Q15. Autres risques du client lourd

- **Identifiants dans le programme :** quiconque récupère `client_lourd.py` obtient le compte de la base ; en 3-tiers, ils restent sur VM2 et ne quittent jamais le serveur.
- **Règles métier et accès SQL contrôlés par le client :** le programme peut être modifié ou contourné (version obsolète, requêtes libres avec le compte partagé) ; en 3-tiers, la logique est sur le serveur et le client ne peut demander que ce que l'application propose.

---

## Synthèse

| Critère | 2-tiers | 3-tiers |
| --- | --- | --- |
| Logiciel à installer sur chaque poste | Python, `pymysql` et `client_lourd.py` | Un navigateur (déjà présent) |
| Déploiement d'une nouvelle règle | Modifier et redistribuer sur chaque poste | Modifier `metier.php` sur VM2, effet immédiat |
| Cohérence entre utilisateurs | Non : versions différentes, décisions différentes (Q9) | Oui : une seule copie de la règle |
| Trafic réseau côté client | Élevé (120 180 lignes, ≈ 2,5 Mio) | Faible (une page HTML) |
| Exposition du SGBD et des mots de passe | Port 3306 de `192.168.81.133` ouvert aux clients ; mot de passe dans le programme | 3306 limité à `192.168.81.134` ; mot de passe sur VM2 seulement |
| Charge des serveurs | Serveur de données léger ; calcul sur les postes | Calcul sur le SGBD ; serveur d'application en plus |
| Simplicité de développement | Un seul programme, simple à écrire | Plus de composants (web, PHP, SGBD) à configurer |

### Q16. Quand choisir le 2-tiers ou le 3-tiers

**Le 2-tiers** est acceptable quand les postes sont peu nombreux et maîtrisés (une caisse de boutique, un poste de laboratoire), les utilisateurs de confiance, le réseau local, rapide et fermé, les évolutions rares et les données peu sensibles ou accessibles à tous les utilisateurs du poste. Il convient aussi à un outil d'administration utilisé par quelques spécialistes qui ont de toute façon un accès direct à la base. Il est alors plus simple et moins coûteux à mettre en place.

**Le 3-tiers** s'impose pour un service de scolarité utilisé par toute l'université : des milliers d'utilisateurs sur des postes non maîtrisés (y compris à distance), une règle unique appliquée de la même façon à tous (Q9, Q10), un déploiement sans installation (un navigateur suffit), un trafic réduit (Q12), une base fermée au réseau sauf pour le serveur d'application (Q14) et des mots de passe jamais distribués (Q15). Le coût est un serveur d'application supplémentaire à administrer et à rendre fiable.

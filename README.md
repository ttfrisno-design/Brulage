# RebonTT – Application mobile (Android & iOS)

(anciennement « Brûlages FRI »)

Application de gestion des brûlages du FRI Tennis de Table (disponibilités des
joueurs, feuilles de match des capitaines, tableau de brûlage de
l'administrateur), en version **application mobile Android et iPhone**.

## Principe

```
 Application mobile (Capacitor)          Google Apps Script           Google Sheets
 ┌──────────────────────────┐   fetch   ┌──────────────────┐        ┌──────────────┐
 │ www/index.html (interface)│ ───────▶ │ backend/Code.gs  │ ─────▶ │ Config,      │
 │ www/config.js (URL /exec) │  POST    │ doPost (API JSON)│        │ Joueurs, ... │
 └──────────────────────────┘           └──────────────────┘        └──────────────┘
```

- **Le serveur ne change pas** : `backend/Code.gs` est le script Apps Script
  existant. Il expose déjà une API JSON (`doPost`) que l'application appelle.
  La version web (`doGet` + `backend/Index.html`) continue de fonctionner.
- **L'interface** (`www/index.html`) reprend `Index.html`, adaptée au mobile :
  - URL du serveur lue dans `www/config.js` (au lieu de `<?!= scriptUrl ?>`) ;
  - logos en fichiers (`www/assets/`) au lieu du base64 intégré ;
  - prise en compte de l'encoche iPhone / barre d'état Android ;
  - session conservée entre deux lancements (plus besoin de retaper son code
    à chaque ouverture) ; la configuration (dates) est rafraîchie en
    arrière-plan au démarrage.
- **Capacitor** emballe cette interface dans une vraie application native
  (`android/`, `ios/`), publiable sur le Play Store et l'App Store.

## 1. Configurer l'URL du serveur (obligatoire)

1. Dans l'éditeur Apps Script : **Déployer › Gérer les déploiements** (ou
   *Nouveau déploiement › Application Web*).
   - *Exécuter en tant que* : **Moi**
   - *Qui a accès* : **Tout le monde** (indispensable : l'application appelle
     le script sans compte Google).
2. Copier l'URL qui se termine par `/exec`.
3. La coller dans `www/config.js` :
   ```js
   window.APP_CONFIG = {
     SERVER_URL: 'https://script.google.com/macros/s/AKfycb.../exec',
   };
   ```

> Après chaque modification de `Code.gs`, mettre à jour le **même**
> déploiement (*Gérer les déploiements › Modifier › Nouvelle version*) pour
> garder la même URL.

## 2. Obtenir un APK Android sans rien installer

Chaque `push` sur GitHub lance le workflow **Applications mobiles**
(`.github/workflows/mobile.yml`) qui compile un APK de test.
Onglet **Actions** › dernier run › artefact `brulages-fri-android-debug` :
le télécharger, le transférer sur le téléphone et l'installer (autoriser les
« sources inconnues »). Idéal pour tester avant publication.

## 3. Version PC (application web installable)

Le même code (`www/`) est publié sur **GitHub Pages** par le workflow
**Version web (PC)** (`.github/workflows/pages.yml`) à chaque mise à jour de
la branche `main` :

> https://rebontt.fr/

Sur PC, ouvrir ce lien dans **Chrome ou Edge**, puis cliquer sur l'icône
**« Installer »** dans la barre d'adresse (ou menu ⋮ › *Installer
l'application*) : l'application s'ajoute au menu Démarrer / bureau avec
l'icône TTFRI et s'ouvre dans sa propre fenêtre. Fonctionne aussi sur Mac,
et dans n'importe quel navigateur sans installation.

Réglages GitHub à faire une seule fois :
1. **Settings › Branches** : branche par défaut = `main`.
2. **Settings › Pages** : *Source* = **GitHub Actions**.
3. Onglet **Actions** › *Version web (PC)* › **Run workflow** (ou toute
   fusion dans `main`).

## 4. Développement local

Prérequis : Node.js 22+, et
- Android : [Android Studio](https://developer.android.com/studio) (JDK 21 inclus) ;
- iOS : un Mac avec Xcode 16+ (obligatoire pour iOS, imposé par Apple).

```bash
npm install
npx cap sync            # copie www/ dans les projets natifs
npm run open:android    # ouvre Android Studio  -> bouton ▶ Run
npm run open:ios        # ouvre Xcode           -> bouton ▶ Run
```

À chaque modification de `www/`, relancer `npx cap sync`.

Icônes et écran de démarrage : générés depuis `assets/` (icône : logo TTFRI `assets/logo-ttfri.gif`) avec
`npm run icons`.

## 5. Publication dans les stores

### Google Play (Android)
1. Créer un compte [Google Play Console](https://play.google.com/console)
   (25 $ une fois).
2. Android Studio › **Build › Generate Signed App Bundle** › créer une clé de
   signature (la conserver précieusement !) › fichier `.aab`.
3. Play Console › créer l'application › importer le `.aab`, remplir la fiche
   (description, captures, politique de confidentialité), publier
   (d'abord en « test interne » pour les joueurs du club, c'est le plus simple).

### App Store (iPhone)
1. Compte [Apple Developer](https://developer.apple.com/programs/) (99 €/an).
2. Xcode › cible *App* › **Signing & Capabilities** › choisir l'équipe.
3. **Product › Archive** › *Distribute App* › App Store Connect.
4. Distribuer aux joueurs via **TestFlight** (le plus simple pour un club),
   ou soumettre à la validation Apple pour une publication publique.

Identifiant de l'application : `fr.fri.brulages` (modifiable dans
`capacitor.config.json` **avant** la première publication).

## Convocations

- **Effectif** (admin) : renseigner le **Téléphone** de chaque joueur (colonne
  H de la feuille *Joueurs*).
- **Envoi** : carte « 📣 Envoyer les convocations » sous le tableau de brûlage
  (admin : toutes les équipes) ou sous la feuille de match (capitaine : son
  équipe). Choisir le match, relire le message, puis **Envoyer** :
  - la convocation est enregistrée (feuille *Convocations*) et s'affiche en
    haut de l'appli des joueurs sélectionnés, avec les boutons **Présent /
    Absent** ;
  - **WhatsApp** s'ouvre avec le message pré-rempli (automatiquement sur
    téléphone, bouton « Envoyer dans le groupe WhatsApp » sur PC) : choisir
    le groupe WhatsApp de l'équipe puis envoyer (WhatsApp ne permet pas de
    viser un groupe directement par lien) ;
  - le lien « ou par SMS » reste disponible sur téléphone (numéros et
    message pré-remplis).
- Le tableau de la carte indique pour chaque joueur : non envoyée, envoyée
  sans réponse, ✓ Présent ou ✕ Absent.
- Convocation renvoyée pour le même match (composition modifiée) : les
  joueurs qui avaient déjà répondu **gardent leur réponse** et ne sont pas
  notifiés à nouveau ; seuls les autres reçoivent la notification.

## Coupe de Rouen (CDR1-CDR4) et Championnat Jeunes (CJ1-CJ4)

Ces deux compétitions par équipes se gèrent dans les **compétitions
individuelles** (et non dans le championnat FRI1-FRI8, ni dans le tableau
de brûlage) :

- **Coupe de Rouen** : compétitions individuelles *adultes* ;
  **Championnat Jeunes (équipe de 2)** : compétitions individuelles
  *jeunes* (réservé aux catégories jeunes).
- Le joueur demande son inscription à chaque tour / journée ;
  l'administrateur la valide et choisit l'équipe (**CDR1 à CDR4** ou **CJ1
  à CJ4**) dans la colonne « Équipe » de l'onglet Compétitions
  individuelles (feuille *Inscriptions*, colonne G) ; le joueur voit
  « Inscription validée — CJ3 » puis confirme sa participation.
- L'équipe vaut pour **toutes les journées** : choisie sur une journée,
  elle est reportée sur toutes les inscriptions du joueur à la compétition
  (et reprise pour une journée ajoutée ensuite). Une journée **passée** n'est
  plus modifiable : son équipe reste celle du match joué. Dans l'admin, les inscrits
  d'une épreuve sont groupés par équipe (CDR1, CDR2…), un cadre gris par
  équipe.

## Compétitions individuelles (jeunes / adultes)

- Après la saisie du code, le joueur choisit : **Championnat par équipes**,
  **Compétitions individuelles jeunes** ou **Compétitions individuelles
  adultes**. L'administrateur arrive directement sur l'administration.
- Le calendrier 2026-2027 des plaquettes du club est créé automatiquement
  dans la feuille *Competitions* (une ligne par épreuve). L'onglet admin
  **Compétitions individuelles** permet d'ajouter, supprimer une épreuve et
  de modifier sa **date limite** (sinon : date − « délai par défaut »).
- **Effectif** : colonne **Catégorie** (Poussin, Benjamin, Minime, Cadet,
  Junior, Senior, V40…V80), qui détermine les compétitions proposées. Seul
  l'en-tête est ajouté à la feuille *Joueurs* : les joueurs existants ne
  sont pas modifiés.
- Parcours : le joueur **demande son inscription** avant la date limite → le
  club la **valide** (ou refuse) dans l'onglet admin → le joueur
  **confirme sa participation** (ou se désiste) à l'approche de l'épreuve.
  Suivi dans la feuille *Inscriptions*.
- **Rappels** : à l'ouverture de l'appli, un encadré « 🔔 À faire » (et un
  badge sur le bouton) signale les inscriptions dont la date limite approche
  et les participations à confirmer (délai réglable, 10 jours par défaut).
  L'admin peut aussi relancer par **SMS** les joueurs concernés non inscrits
  ou non confirmés.

## Notifications (appli installée)

### Rappels automatiques (aucune configuration)
L'appli Android / iPhone programme sur le téléphone, à partir de ses
données (mises à jour à chaque ouverture) :
- **veille de match** (18 h) pour chaque sélection : équipe, heure,
  adversaire et lieu ;
- **compétitions individuelles** : participation à confirmer (J-3), veille
  de la compétition si la participation est confirmée, et date limite
  d'inscription proche (J-2) pour les compétitions que le joueur pratique
  déjà cette saison.

Le téléphone demande l'autorisation d'afficher des notifications à la
première ouverture.

### Notifications push (nouvelle convocation, inscription validée / refusée)
Elles arrivent même appli fermée, dès que la convocation est envoyée ou
l'inscription traitée. Configuration à faire **une seule fois** (gratuit) :

1. Sur https://console.firebase.google.com : **Créer un projet** (ex.
   `brulages-fri`, Google Analytics inutile).
2. Dans le projet : **Ajouter une application › Android**, nom du package
   `fr.fri.brulages`, puis **télécharger `google-services.json`**.
3. Sur GitHub, dépôt **Brulage › Settings › Secrets and variables ›
   Actions › New repository secret** : nom `GOOGLE_SERVICES_JSON`, valeur =
   tout le contenu du fichier `google-services.json`.
4. Firebase › ⚙️ **Paramètres du projet › Comptes de service › Générer une
   nouvelle clé privée** : un fichier JSON est téléchargé. **Il est secret**
   (ne pas le mettre dans le classeur ni sur GitHub).
5. Éditeur Apps Script › ⚙️ **Paramètres du projet › Propriétés du script ›
   Ajouter une propriété** : nom `FCM_SERVICE_ACCOUNT`, valeur = tout le
   contenu de ce fichier JSON.
6. Onglet **Actions › Applications mobiles › Run workflow**, puis installer
   le nouvel APK : chaque joueur ouvre l'appli, accepte les notifications.
7. Administration › **Dates & Réglages › Notifications** : l'état indique le
   nombre de téléphones inscrits ; bouton **« Envoyer une notification de
   test »**.

Après avoir collé cette version de `Code.gs`, lancer **une fois** la
fonction `testerNotifications` depuis l'éditeur (menu ▶ Exécuter) pour
accepter l'autorisation « se connecter à un service externe », puis créer la
nouvelle version du déploiement.

Sur **iPhone**, les rappels automatiques fonctionnent ; les notifications
push demandent en plus le compte Apple Developer (clé APNs à ajouter dans
Firebase). Sur **PC**, pas de notification (l'appli web reste inchangée).

## Lecture du tableau de brûlage (mobile)

La colonne des joueurs est étroite (NOM sur une ligne, prénom et points FFTT —
colonne *Points* de l'onglet Effectif — en dessous),
surtout sur téléphone, pour voir davantage de dates. À l'ouverture (et au
changement de phase), chaque tableau défile automatiquement jusqu'à la
**prochaine date de match** (aujourd'hui compris ; la dernière date si la
phase est terminée). Ensuite, la position choisie est conservée.

## Lien direct d'un club et nom de domaine

**Lien direct**

`…/?club=<id>` ouvre directement la page d'un club, sans passer par la
liste. L'`id` est celui du club dans `www/clubs.js`, par exemple
`https://rebontt.fr/?club=fri`.
- **Où le trouver :** l'admin le copie dans *Dates & Réglages › 📲 Lien de
  l'appli pour votre club*.
- **Changement de club :** si le navigateur avait une session ouverte pour un
  autre club, le lien l'oublie et ouvre le club demandé.
- **Club inconnu :** l'appli affiche la liste des clubs.

**Brancher un nom de domaine sur GitHub Pages** (ex. `rebontt.fr`)

1. Acheter le domaine chez un registrar : OVH, Gandi, Infomaniak…
2. Chez ce registrar, créer les enregistrements DNS :
   - pour le domaine nu, 4 enregistrements `A` vers `185.199.108.153`,
     `185.199.109.153`, `185.199.110.153` et `185.199.111.153` ;
   - et un `CNAME` `www` vers `ttfrisno-design.github.io`.
3. Dans GitHub, aller dans *Settings › Pages › Custom domain*, saisir le
   domaine, attendre la vérification, puis cocher *Enforce HTTPS*.
4. Mettre à jour les adresses de l'appli (fait pour `rebontt.fr`) :
   - `CLUBS_URL` dans `www/config.js` ;
   - la propriété `APP_URL` des scripts (retour HelloAsso) ;
   - les liens déjà partagés.

   L'ancienne adresse redirige vers la nouvelle.

Le lien direct affiché à l'admin suit automatiquement l'adresse du site.
`APP_CONFIG.APP_URL` (config.js) permet de l'imposer.

### Challenge C600 (adultes)

Réservé aux joueurs de **moins de 600 points**. Les joueurs de 600 points et
plus ne voient pas la compétition et ne peuvent pas s'y inscrire. Les
relances « non-inscrits » de l'admin les ignorent. Un joueur sans points
renseignés n'est pas bloqué.

La règle est dans `COMPETITION_REGLES_`. Elle reconnaît les noms
« Challenge C600 », « C600 » et « Challenge 600 ».

## Compétitions inscrites pour la saison

Certaines compétitions se règlent une seule fois pour plusieurs tours :
- le Critérium fédéral et les championnats (Jeunes, Vétérans…) ;
- la Coupe de Rouen et le Challenge SERANO ;
- toute compétition qui a un montant HelloAsso « saison ».

Pour ces compétitions :
- **Demande d'inscription** : elle vaut pour tous les tours à venir encore
  ouverts (`seasonCompet_` / `requestInscriptions`).
- **Une fois inscrit** (demande en attente ou validée), le joueur ne se voit
  plus proposer d'inscription, de paiement ni de rappel pour les autres tours.
  L'appli affiche « Inscrit(e) pour la saison ».
- **Relances SMS « non-inscrits »** de l'admin : elles ignorent les joueurs
  déjà inscrits à un tour de la saison.
- **Double paiement impossible** : un second paiement HelloAsso est refusé si
  la saison est déjà réglée.

Le Challenge 500, le Circuit Jeunes et les stages restent gérés épreuve par
épreuve.

## Compléter l'effectif depuis un export FFTT

Onglet **Effectif › 📥 Compléter depuis un export FFTT** : choisir le fichier
.xlsx ou .csv exporté de l'espace club FFTT. Les colonnes reconnues sont :
n° de licence, nom, prénom, sexe, naissance, points, téléphone portable,
catégorie administrative ou sportive.
- **Lecture locale** : le fichier est lu dans le navigateur et n'est conservé
  nulle part. Les adresses, e-mails et informations médicales sont ignorés.
- **Rapprochement** : chaque licencié est rapproché d'un joueur de l'effectif,
  par n° de licence ou sinon par nom et prénom (sans tenir compte des accents
  ni des majuscules).
- **Aperçu** : un aperçu liste, joueur par joueur, les cases vides qui seront
  remplies : téléphone, catégorie (V45 → V40, V55 → V50, V65 → V60…), licence,
  points, sexe, naissance.
- **Aucun écrasement** : aucune case déjà remplie n'est modifiée, aucun joueur
  n'est ajouté. Seule exception : les points, si la case « Remplacer aussi les
  points » est cochée.
- **Absents de l'effectif** : les licenciés du fichier qui ne sont pas dans
  l'effectif sont listés à part.
- **Côté serveur** : `completerJoueurs` exige la session administrateur et
  revérifie que chaque case est vide avant de l'écrire.

## Préparer la phase 2 pendant la phase 1

L'administrateur prépare la phase 2 sans toucher à la phase 1. L'effectif
est le même pour les deux phases.
- **Équipe de chaque joueur en phase 2** : *Effectif › 🔄 Effectif de la
  phase 2*, colonne O « EquipeP2 » de l'onglet Joueurs. L'en-tête est ajouté
  seul, les données existantes ne sont pas modifiées.
  - vide = même équipe qu'en phase 1 ;
  - `0` = sans équipe.

  L'équipe de phase 1 n'est jamais modifiée.
- **Statistiques de phase 1** affichées pour chaque joueur :
  - matchs joués par équipe et au total ;
  - brûlage en fin de phase 1 ;
  - journées où il était disponible ;
  - effectif prévu de chaque équipe.
- **Dates** : *Dates & Réglages* (phase 2).
- **Compositions** : *Brûlage › Phase 2 🔒 en préparation*. Les cadres
  d'équipe suivent les équipes de phase 2.
- **Visibilité** : tant que la phase 2 n'est pas publiée (Config
  « Phase2Publiee »), joueurs et capitaines ont un onglet « Phase 2
  (disponibilités) » dès que des dates de phase 2 sont saisies. Ils y
  cochent leurs disponibilités, que l'admin voit dans son tableau de
  brûlage de phase 2. En revanche :
  - `getPlayerData` ne renvoie aucune affectation de phase 2 ;
  - le capitaine n'a ni feuille de match ni envoi des convocations.
- **Publication** : le bouton « Publier la phase 2 » la rend visible. Les
  joueurs et capitaines sont alors rattachés à leur équipe de phase 2, et
  l'appli s'ouvre sur la phase 2 une fois la phase 1 terminée.
  « Remasquer » est possible.

## Brûlage non rétroactif et matchs passés

Une case n'est orange (brûlé) que si le joueur était **déjà brûlé à cette
date** : seuls les matchs joués avant la date comptent. Les journées
disputées avant le brûlage ne sont donc pas marquées.

Deux jours après une date de match, l'équipe jouée n'est plus modifiable
(case affichée avec 🔒) pour éviter une modification involontaire.
L'administrateur peut cliquer sur 🔒 pour déverrouiller la case et corriger
une erreur.

Quand un joueur a **confirmé sa convocation** (« Présent ») pour l'équipe où
il est affecté, sa case est verrouillée et affiche « FRI1 ✓ 🔒 ».
L'administrateur ou le capitaine clique sur 🔒 pour la déverrouiller en cas de
changement de dernière minute, puis renvoie les convocations des équipes
concernées. Le déverrouillage vaut jusqu'au rechargement de la page.

## Indisponibilités saisies par l'administrateur

Dans le tableau de brûlage, chaque case comporte un petit bouton
**« ✕ indispo »** : l'administrateur déclare le joueur indisponible à cette
date (la case passe en rouge), puis **« ✓ dispo »** le remet disponible.
L'enregistrement est le même que lorsque le joueur le saisit lui-même
(feuille *Disponibilites*) : le joueur voit le changement dans son appli.

## Règle de la 2e journée

À la **2e journée** de chaque phase, une équipe ne peut accueillir qu'**un
seul joueur ayant disputé la 1re journée dans une équipe supérieure**
(ex. FRI3 ne peut aligner qu'un joueur venu de FRI1 ou FRI2 à la J1). Le
choix d'un second joueur dans ce cas est refusé avec un avertissement
(tableau de brûlage et feuille de match). Les journées sont lues dans la
colonne F de la feuille *Dates* (J1, J2…) ; à défaut, la 1re date de chaque
groupe compte comme J1 et la 2e comme J2.

## Équipes proposées selon la date

Dans le tableau de brûlage et la feuille de match, la liste d'une case ne
propose que les équipes qui jouent à cette date : date **Régional 3** →
FRI1 ; date **D1/D2** → FRI2, FRI3, FRI4 ; date **D3/D4** → FRI5 à FRI8.

## Adversaire et lien de la poule sous chaque date

Dans le cadre de chaque équipe (tableau de brûlage et feuille de match),
sous chaque date de match : l'adversaire du jour (feuille *Rencontres*),
🏠 à domicile ou 🚗 à l'extérieur. Si le lien de la poule de l'équipe est
renseigné (*Dates & Réglages › Liens des poules*, une adresse FFTT ou
PingPocket par équipe et par phase ; feuille *Config*, clés
`LienPoule:<équipe>:<phase>`), le nom de l'adversaire ouvre cette page.
Sur PC, la page s'ouvre dans une fenêtre séparée, large d'un tiers de
l'écran et collée à droite (affichage sur une colonne, à côté du tableau).

## Limite de 4 joueurs par journée

Dans le tableau de brûlage (administrateur) et la feuille de match
(capitaine), une équipe ne peut avoir que **4 joueurs sélectionnés** pour
une même date : le choix d'un 5e joueur est refusé avec un message
d'avertissement listant les 4 joueurs déjà sélectionnés (retirer d'abord
l'un d'eux).

## Joueurs « Sans équipe »

Onglet **Effectif** : la colonne « Équipe » propose **Sans équipe** pour les
joueurs qui ne participent pas aux championnats par équipes (compétitions
individuelles uniquement). Ils sont regroupés dans le cadre « Sans équipe »,
n'apparaissent pas dans le **tableau de brûlage**, et le bouton
« Championnat par équipes » n'est pas proposé sur leur page d'accueil
(colonne *EquipeDomicile* vide dans la feuille *Joueurs*). Choisir une équipe
FRI pour les remettre dans le championnat.

## Mon profil (page d'accueil)

Après la saisie du code, le joueur voit un encadré **Mon profil** : équipe,
catégorie, matchs joués dans la saison (par équipe), prochain match et
sélections à venir (adversaire, lieu, réponse à la convocation), prochaine
compétition individuelle, indisponibilités à venir et équipes pour
lesquelles il est brûlé. Chaque rubrique est un cadre de couleur : bleu pour le
championnat par équipes, vert pour les compétitions individuelles, rouge pour
les indisponibilités, orange pour les brûlages.

**FFTT** : l'onglet Effectif comporte les colonnes **Licence** et **Points**
(feuille *Joueurs*, colonnes J et K) ; le classement est calculé (points /
100). Sous le lien du site du club, le profil du joueur affiche :
« Mon espace FFTT / PingPocket » : lien **personnel** du joueur, colonne
**M « LienEspace »** de la feuille *Joueurs* (en-tête ajouté
automatiquement), saisi par le joueur lui-même (bouton ✏️ / « Ajouter mon
lien » sur sa page) ou par l'admin (colonne *Espace FFTT* de l'Effectif) ;
à défaut, adresse commune de *Dates & Réglages › Espace joueur FFTT /
PingPocket* (avec `{licence}`). Puis « Ma fiche FFTT (PPS et demande de licence) » vers
https://malicence.fftt.com/login, avec son n° de licence à copier. La récupération automatique des points nécessite l'API officielle
de la FFTT (identifiants à demander par le club).

## Paiement des inscriptions par HelloAsso

**Ajout d'une épreuve :** le formulaire « Ajouter une épreuve » a un champ
**Montant HelloAsso (€)**. Rempli, il fixe le montant de paiement en ligne :
- pour une épreuve réglée une par une (Challenge 500, Circuit Jeunes,
  stages), c'est le montant de cette épreuve ;
- sinon, c'est le montant de la saison de la compétition.

Laissé vide, aucun bouton de paiement n'est proposé aux joueurs. Le champ
« Tarif » n'est qu'un texte affiché. La rubrique 💳 Tarifs de chaque
compétition signale quand le paiement en ligne ne peut pas apparaître : clés
HelloAsso du club absentes, ou montant vide.

Les joueurs paient leur inscription sur **HelloAsso** (paiement de type
« checkout ») ; c'est **HelloAsso qui valide** : le joueur n'est inscrit
qu'une fois le paiement confirmé.

**Montants** (onglet admin *Compétitions individuelles*, sous les dates de
chaque compétition, en euros ; feuille *Config*, clés `PrixHelloAsso:…`) :
- règlement unique (toutes les compétitions sauf Challenge 500 / Circuit
  Jeunes) : un montant pour la saison, qui vaut inscription à toutes les
  épreuves à venir ;
- **Challenge 500** et **Circuit Jeunes** : montant par épreuve (champ dans
  chaque épreuve, sinon montant de la compétition).
- **tarif selon la catégorie** du joueur (« Tarif selon la catégorie », sous
  le montant ; clés `PrixHelloAsso:<compétition>@<catégorie>`), prioritaire
  sur le montant de la compétition. Pré-rempli pour le **Critérium
  fédéral** : poussins à cadets 20 €, juniors 25 €, seniors et vétérans
  35 €.

**Côté joueur** : bouton **« 💳 Payer XX € et m'inscrire »**. Le script crée
le paiement HelloAsso (montant, nom de la compétition, date de l'épreuve,
nom du joueur) et la page HelloAsso s'ouvre dans un nouvel onglet. Au
retour, l'appli vérifie auprès de HelloAsso : paiement validé → inscription
**validée** (colonne H *Reglement* de la feuille *Inscriptions*, « 💳 Payé le
… »). Tant que HelloAsso n'a pas confirmé : « ⏳ Paiement en cours de
validation » (bouton *Vérifier mon paiement*). Suivi des paiements : feuille
*Paiements*.

**Configuration (une seule fois)** :
1. HelloAsso › *Mon compte › Intégrations et API* : créer les clés API
   (identifiant client et secret) et noter l'identifiant (slug) de
   l'association (dans l'adresse de sa page HelloAsso).
2. Éditeur Apps Script › ⚙️ *Paramètres du projet › Propriétés du script* :
   `HELLOASSO_CLIENT_ID`, `HELLOASSO_CLIENT_SECRET`, `HELLOASSO_ORG` (slug).
   Pour tester sans vrai paiement : `HELLOASSO_SANDBOX` = `oui` (avec des
   clés du site de test helloasso-sandbox.com).
   L'onglet *Dates & Réglages › Paiement HelloAsso* teste la connexion :
   « ❌ Connexion impossible … (403) » = clés valides mais sans accès à
   l'association : vérifier `HELLOASSO_ORG` (slug exact) et que les clés
   ont été créées sur le compte de cette association (et non du site de test).
3. **Ne pas toucher à l'URL de notification HelloAsso** (déjà utilisée par
   le script des inscriptions du club). À la place, éditeur Apps Script ›
   ⏰ *Déclencheurs › Ajouter un déclencheur* : fonction
   `verifierPaiementsEnAttente`, source *Déclencheur horaire*, *Toutes les
   10 minutes*. Les paiements sont ainsi validés même si le joueur ne
   revient pas dans l'appli (sinon : au retour dans l'appli ou avec le
   bouton *Vérifier mon paiement*).
4. Administration › *Dates & Réglages › Paiement HelloAsso* : vérifier
   « ✅ Configuré ».

**Dates limites d'inscription** (onglet admin *Compétitions individuelles*) :
- en tête de chaque colonne, **« 📅 Date limite d'inscription (toutes les
  épreuves) »** fixe une date commune à la compétition (Config
  `DateLimite:<nom>`) ; vide = date de chaque épreuve ;
- sur chaque épreuve, le champ *Date limite* reste prioritaire ; vide = date
  de la compétition, sinon date de l'épreuve moins le délai par défaut.

Une fois la date limite passée, on ne peut plus s'inscrire, sauf au
**Critérium fédéral**, au **Challenge 500** et au **Circuit Jeunes**
(ouverts jusqu'au jour de l'épreuve).

Côté joueur, pour simplifier l'affichage, une épreuve n'apparaît que si le
joueur y est inscrit (ou a une demande en cours) ou peut encore s'y
inscrire : une compétition fermée où il n'est pas inscrit disparaît. Les
épreuves où il est inscrit restent affichées, sont listées dans son profil
(« 🏆 Mes compétitions individuelles ») et l'application lui rappelle chaque
date (notification la veille, et 3 jours avant s'il n'a pas confirmé).

**Coupe de Rouen** et **Challenge SERANO** : inscription **unique pour
toute la saison** (un seul bouton « Demander l'inscription (toute la
saison) », qui inscrit à tous les tours à venir) ; impossible après la date
limite de début de saison si elle est renseignée, sinon **dès que la date du
1er tour est passée**. Côté admin, leur colonne ne montre que : la date
limite de début de saison, les dates des tours (modifiables) et **une seule
liste d'inscrits pour la saison** (valider / refuser / retirer pour tous les
tours à venir ; pour la Coupe de Rouen, groupés par équipe CDR1, CDR2…).

## Page d'accueil : choix du club, présentation, connexion

1. **Choix du club** : la première page de l'appli liste les clubs de
   l'annuaire (`CLUBS` dans `www/config.js` : nom, ville, code postal,
   logo, et `serverUrl` = l'adresse du script Apps Script du club ; sans
   `serverUrl`, c'est `SERVER_URL`). Recherche par nom ou par ville ; le
   dernier club choisi est proposé en premier. Case « Mémoriser ce club sur
   cet appareil » (cochée par défaut) : aux ouvertures suivantes, l'appli
   s'ouvre directement sur la page du club.
2. **Présentation du club** (sans code) : photo et adresse de la salle (avec
   lien Itinéraire), équipes engagées et leur niveau (automatique),
   entraînements (créneaux jour / horaire / niveau, et/ou photo du
   planning, et remarques), tarifs.
3. **Lien vers le site d'inscription** (« Inscription en ligne : bientôt
   disponible » tant qu'il n'est pas renseigné).
4. **Connexion** du joueur avec son code : le champ du code est **en haut**
   de la page du club, au-dessus de la présentation.

Le contenu se règle dans l'onglet admin *Dates & Réglages › Présentation du
club* (clés `Club*` de la feuille Config). La photo envoyée est réduite par
l'appli puis enregistrée dans le Drive du compte du script (partagée en
lecture par lien) : au redéploiement, Google demande d'autoriser l'accès au
Drive. Un joueur déjà connecté arrive directement sur son accueil ; la
version servie par le script lui-même (sans annuaire) commence à la
présentation du club.

## Site d'inscription au club (`inscription.html`)

Page publique (sans code) pour l'adhésion des familles au club de tennis de
table, organisée comme le site d'inscription du FRI :
`https://rebontt.fr/inscription.html` (bouton
« S'inscrire au club » de la page du club quand le champ *Lien vers le site
d'inscription* est vide).

1. **Consulter les activités** : semainier des créneaux (horaires, lieu,
   encadrant, tarif, licence FFTT selon l'âge, créneaux liés, places restantes).
2. **Créer un compte** : responsable légal (« Déjà adhérent ? » retrouve les
   informations par téléphone + 3 lettres du nom, dans les dossiers ou
   l'effectif), membres (date de naissance → catégorie FFTT de la saison, seuls
   les créneaux de son âge sont proposés), aides (Pass'Sport…), mode de
   règlement (chèque en 1 à n fois, espèces, virement, HelloAsso). **Chèques** :
   titulaire, banque, n° et montant de chacun (proposés : 50 %, 25 %, le reste ;
   le chèque 1 est recopié sur les suivants, modifiables un par un). Dans
   l'onglet Adhésions, **bordereau de remise** imprimable et « marquer comme
   déposés » (montant ajouté au règlement du dossier, e-mail à la famille).
   **HelloAsso** : paiement intégré (clés API) ou simple **lien de paiement
   HelloAsso du club** (réglage de l'onglet Adhésions). **Coordonnées
   bancaires du club** (titulaire, banque, agence, IBAN, BIC) paramétrables
   dans Adhésions › Réglages : reprises sur le bordereau de remise, dans les
   consignes de virement (libellé « Adhésion n° de dossier ») et les e-mails. Le dossier
   reçoit un **n° TT26-XXXX** (4 caractères tirés au hasard, ex. TT26-K7QM) envoyé par e-mail avec le récapitulatif.
   **E-mails de suivi** à la famille (e-mail et e-mail 2, réponse adressée à
   l'e-mail du club) : inscription enregistrée, attestation de santé,
   règlement intérieur, document reçu, demande de modification, paiement
   HelloAsso, statut / montant réglé changés par le club, ajout à l'effectif
   (avec le code RebonTT). Chaque e-mail rappelle l'état du dossier et **ce
   qu'il reste à faire**, jusqu'à « dossier complet ».
3. **Consulter votre compte**, 4. **Modifier vos activités** (demande au club),
   5. **Envoyer des documents** : n° de dossier + téléphone du responsable.
   Certification médicale selon la FFTT : **mineur** → questionnaire de santé
   pour mineur n° 26-10-2 (attestation signée par le joueur et le
   représentant légal) ; **majeur en créneau loisir** → questionnaire pour
   majeur « licence Découverte » n° 26-10-3 (attestation signée) ; **majeur
   en créneau compétition** → attestation PPS en ligne chaque année (à 65 ans
   et plus : certificat médical à l'entrée en V65, V70, V80, V85, V90). Un
   certificat médical en cours de validité remplace toujours le PPS ou le
   questionnaire. Les réponses restent sur l'appareil ; si tout est NON,
   l'attestation (coupon FFTT) est signée au doigt / à la souris et
   enregistrée en PDF dans le Drive du club. Type Loisir / Compétition de
   chaque créneau : réglages de l'admin. Le PPS se fait dans l'espace
   licencié MaLicence (https://malicence.fftt.com/login), lien modifiable.
   Pour chaque membre qui prend une licence, un encart rappelle de faire la
   demande de licence en ligne (espace MaLicence ou formulaire du club
   https://inscriptionenligne.fftt.com/club/09760374, lien modifiable) : un
   joueur déjà licencié doit se connecter avec son numéro de licence (sinon un
   doublon est créé et il faut demander la correction à la FFTT) ; un nouveau
   joueur crée son compte licencié FFTT. Acceptation du règlement intérieur, envoi du certificat médical et
   des justificatifs (photo ou PDF, 5 Mo max) dans un dossier **privé** du
   Drive du club (« RebonTT – Documents des adhésions »).
6. **Envoyer un message** au club.

Mise en place :
- Créneaux, tarifs et places : *Dates & Réglages › Présentation du club*
  (2e ligne de chaque créneau : public Jeunes/Adultes/Tous, lieu, encadrant,
  tarif, *Lié* = Oui pour 2 séances par semaine : l'inscription vaut pour les
  deux créneaux du même niveau, places).
- Licence FFTT : **facultative** (la famille choisit « sans licence » ou
  « avec licence » pour chaque membre ; elle est nécessaire pour la
  compétition). Prix par catégorie d'âge (Poussin … V80) dans l'onglet
  **Adhésions › Réglages**, ajouté au tarif du créneau selon la catégorie du
  joueur (calculée d'après sa date de naissance et la saison). Par défaut :
  37 € (poussins, benjamins, minimes), 52 € (cadets), 70 € (juniors, seniors,
  vétérans).
- Réglages (saison, ouverture, commune et supplément extérieur, réduction
  famille, modes de règlement, ordre des chèques, IBAN, aides, règlement
  intérieur, e-mail du club) : onglet **Adhésions** de l'admin, qui liste aussi
  les dossiers (statut et montant réglé, documents, ajout d'un membre à
  l'effectif avec un code tiré au hasard), les places et les messages.
- Après avoir collé Code.gs : lancer **une fois** `autoriserInscriptions`
  depuis l'éditeur Apps Script (autorisations e-mail et Drive), puis
  redéployer. L'administrateur doit se déconnecter / reconnecter une fois pour
  ouvrir l'onglet Adhésions.
- Feuilles créées automatiquement : `Adhesions`, `AdhesionMembres`,
  `AdhesionDocuments`, `AdhesionMessages` (l'onglet Joueurs n'est jamais
  modifié ; « + Ajouter » à l'effectif y ajoute seulement une nouvelle ligne).
- Les textes des questionnaires de santé sont ceux du Code du sport : à
  vérifier par le club avec les versions officielles en vigueur.

### Coupe de Rouen : tableaux -1700 / -1300 / -900

À la demande d'inscription, le joueur choisit son **tableau** (seuls ceux
au-dessus de ses points sont proposés) ; l'admin peut le changer dans la liste
des inscrits de la saison (colonne Tableau, reportée sur tous les tours à
venir). Le tableau figure dans le mail à l'organisateur et chez le comité, qui
range les inscriptions **par compétition, puis par tour, puis par tableau et
par club** (page, .xlsx et Google Sheet). Liste des tableaux :
`COMPETITION_TABLEAUX_` dans Code.gs.

### Circuit Jeunes : règlement du CD76TT

Ouvert aux jeunes (garçons et filles) **nés de 2017 à 2020**, avec **599 points
au plus** sur la licence. Les années suivent la saison : ce sont les jeunes de
6 à 9 ans dans la 1re année civile de la saison (2026 pour 2026-2027).
L'inscription est refusée, et le joueur n'apparaît pas dans les relances,
quand ses points dépassent 599 ou quand son année de naissance est hors
limites. Une donnée non renseignée ne bloque pas.
L'année de naissance se saisit dans l'effectif (colonne **Naissance**, colonne
N de l'onglet Joueurs : année « 2017 » ou date « 27/07/2017 »). Seul l'en-tête
est ajouté, les joueurs existants ne sont pas modifiés. Pour un adhérent ajouté
à l'effectif depuis son dossier d'adhésion, cette colonne est remplie
automatiquement. Règles : `COMPETITION_REGLES_` dans Code.gs.

### Challenge 500 : règlement du CD76TT

Ouvert aux **benjamins, minimes, cadets et juniors** (garçons et filles), dans
deux tableaux : **Benjamins-Minimes** et **Cadets-Juniors**. Le tableau découle
de la catégorie, sans choix à l'inscription, et apparaît dans le mail à
l'organisateur et chez le comité.
- **Tours 1 à 3** : 500 points au plus, sur la licence officielle de la phase 1.
- **Tours 4 à 6** : jusqu'à 550 points ; pour les joueurs de 501 à 550 points,
  le club transmet l'inscription par mail au responsable.
- Les autres catégories et les joueurs au-delà de ces points ne peuvent pas
  s'inscrire. Le règlement est affiché sur la compétition : licence FFTT
  compétition ou loisir valide et certificat médical en règle.

### Documents des compétitions (comité)

Dans `comite.html` › **Documents des compétitions**, le comité renseigne pour
chaque compétition (proposées d'après les calendriers des clubs) : une
**présentation**, le **règlement** (lien ou fichier PDF déposé sur le Drive du
comité, partagé en lecture) et le **lien de la page du comité**. Ces fiches
apparaissent dans l'appli des clubs : vue Compétitions des joueurs, onglet
admin « Compétitions individuelles » et « Mes compétitions » du profil.
Mise en place côté comité : recoller `backend/Comite.gs`, lancer
`installerDocuments` (ou menu Comité › Préparer les documents), déployer le
script en **Application Web** (exécuter en tant que moi, accès : tout le monde)
et mettre son adresse /exec dans `config.js › COMITE.apiUrl`.

## Plusieurs clubs, club d'essai, déploiement

- **Annuaire des clubs** : `www/clubs.js` (une ligne par club : id, nom,
  ville, cp, `serverUrl` = adresse /exec de son script, logo, `essai`).
  L'appli installée le relit en ligne : un nouveau club apparaît sans mise à
  jour de l'appli (changer aussi `REBONTT_CLUBS_MAJ`).
- **Équipes propres à chaque club** : onglet **Equipes** du classeur (ID, Nom,
  Division, Jour, Heure, Groupe A/B/C), créé avec les équipes du FRI ; les
  libellés des groupes de dates en sont déduits.
- **Club d'essai** : classeur vide + `Code.gs`, exécuter
  `initialiserClubEssai` (équipes, joueurs fictifs et codes dans le journal),
  déployer, mettre l'adresse /exec dans `clubs.js` (club `essai`). Visible
  seulement avec `?essai=1`.
- **Version du script** : `REBONTT_VERSION` (visible dans l'espace comité).
- Méthode complète pour une centaine de clubs : [docs/DEPLOIEMENT_CLUBS.md](docs/DEPLOIEMENT_CLUBS.md).

## Espace comité départemental (CD76TT)

Page **`comite.html`** (https://rebontt.fr/comite.html),
affichée nulle part dans l'appli : le comité y voit les **inscriptions validées
par les clubs** (jeunes, adultes, stages… hors participations annulées), par
**compétition** (puis par club) ou par **club**, avec filtres, recherche et
**téléchargement .xlsx** (onglets « Par compétition », « Par club », « Résumé »).

Sécurité : accès par un **code comité** saisi à la connexion, jamais écrit dans
le code ni dans l'appli. Chaque club le range dans les propriétés de SON
script : Apps Script › ⚙️ *Paramètres du projet › Propriétés du script* ›
`COMITE_CODE` = le code fourni par le comité (12 caractères minimum, ex.
`Cd76-xxxxxxxx-2026`). Sans cette propriété, le club n'est pas visible par le
comité. Après 10 codes erronés, l'accès est bloqué 15 minutes. La page
interroge tous les clubs de l'annuaire (`config.js › CLUBS`) et indique l'état
de chacun.

**Google Sheet sur le Drive du comité** : le comité crée un Google Sheet, colle
`backend/Comite.gs` dans *Extensions › Apps Script*, renseigne les propriétés
`COMITE_CODE` et `COMITE_CLUBS` (les adresses /exec des clubs, séparées par
des espaces — ou en JSON `[{"nom":"FR Isneauville TT","url":"https://script.google.com/macros/s/…/exec"}]`),
puis menu **Comité › Mettre à jour les inscriptions** et **Mise à jour
automatique (toutes les heures)**. Le script crée aussi **un classeur par
compétition** (ex. « Inscriptions – Critérium Fédéral (Adultes) », toutes ses
épreuves) dans le dossier « Inscriptions par compétition » à côté du classeur :
onglet **Tous les inscrits** + **un onglet par club** ; l'onglet « Classeurs »
du classeur principal donne le lien de chacun. Sur la page du comité, le bouton
« ⬇ Classeur » (ou « Classeur de la compétition ») télécharge ce même classeur
en .xlsx. Mettre le lien de ce classeur dans
`config.js › COMITE.sheetUrl` pour l'afficher sur la page du comité.

## Rassemblements féminins

Réservés aux joueuses : colonne **L « Sexe »** (F / M) de la feuille Joueurs
(en-tête ajouté automatiquement, lignes existantes non modifiées), à
renseigner dans l'onglet admin **Effectif** (colonne *Sexe*) ou à l'ajout
d'un joueur. Seuls les joueurs marqués **F** voient et peuvent demander
l'inscription aux compétitions dont le nom contient « féminin ».

## Stages de tennis de table (jeunes)

Rubrique **« 🎒 Stages de tennis de table »** sur l'accueil, affichée
uniquement aux joueurs d'une catégorie jeune (poussin à junior). Les stages
du comité (CDTT76) pendant les vacances scolaires sont des lignes de type
`Stages` de la feuille Competitions : ajoutés automatiquement une fois
(Toussaint, Noël, hiver, Pâques, été 2026-2027, date limite une semaine
avant ; repère `StagesAjoutes` dans Config), puis modifiables dans l'onglet
admin *Compétitions individuelles*, section *Stages jeunes* (ou type
« Stages (jeunes) » pour en ajouter). Inscription et paiement HelloAsso
**stage par stage** (montant à renseigner comme pour le Challenge 500).

## Inscriptions par mail aux organisateurs

Onglet admin **Compétitions individuelles** : les épreuves sont présentées
**une colonne par compétition**. Pour une épreuve ayant des inscrits
validés, le bouton **« ✉️ Mail d'inscription à l'organisateur »** prépare le
message (liste des joueurs avec licence, catégorie, points et équipe
CDR / CJ) et l'ouvre dans la messagerie ; le texte est aussi affiché pour
être copié. Les adresses se règlent dans la carte « Mails d'inscription aux
organisateurs » (par défaut : Challenge SERANO → girard76@wanadoo.fr,
Coupe de Rouen → coupederouen@gmail.com, Championnat Jeunes →
lefebvrejmichel@hotmail.com ; feuille *Config*, clés `MailInscription:…`).

Le profil du joueur contient un lien vers le **site du club** (modifiable
dans *Dates & Réglages*).

## Arborescence

| Chemin | Rôle |
|---|---|
| `backend/Code.gs` | Script Google Apps Script (serveur, inchangé) |
| `backend/Index.html` | Version web d'origine (servie par `doGet`) |
| `www/` | Interface de l'application mobile |
| `www/config.js` | URL du déploiement Apps Script |
| `www/manifest.json`, `www/sw.js` | Version web installable (PC) |
| `assets/` | Sources des icônes / écran de démarrage |
| `android/`, `ios/` | Projets natifs générés par Capacitor |
| `capacitor.config.json` | Nom, identifiant, couleurs de l'application |

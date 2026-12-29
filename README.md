# Site de Blessings of the Forest

Site public de **Blessings of the Forest (BOTF)**, organisation de plaidoyer pour l'iboga, les savoirs traditionnels et les droits des communautés Bwete au Gabon. Le site présente la plante et ses enjeux, porte le plaidoyer de BOTF, rend compte de ses projets sur le terrain et permet de la soutenir (dons, partenariats, boutique). Il est en français, anglais et espagnol, et l'équipe de BOTF le gère elle-même depuis une interface de gestion (`/gestion`).

## Sommaire

1. [Le projet](#le-projet)
2. [Plan du site](#plan-du-site)
3. [Fonctionnalités](#fonctionnalités)
4. [État d'avancement](#état-davancement)
5. [Reste à développer](#reste-à-développer)
6. [Architecture technique](#architecture-technique)
7. [Organisation du dépôt](#organisation-du-dépôt)
8. [Contenus et interface de gestion](#contenus-et-interface-de-gestion)
9. [API](#api)
10. [Prérequis techniques et dépendances](#prérequis-techniques-et-dépendances)
11. [Installation locale](#installation-locale)
12. [Tests et vérifications](#tests-et-vérifications)
13. [Mise en production](#mise-en-production)
14. [Sécurité et données personnelles](#sécurité-et-données-personnelles)
15. [Anomalies connues et difficultés rencontrées](#anomalies-connues-et-difficultés-rencontrées)
16. [Règles du projet](#règles-du-projet)
17. [Historique des commits](#historique-des-commits)
18. [Glossaire](#glossaire)
19. [Documentation détaillée](#documentation-détaillée)

## Le projet

### BOTF

BOTF repose sur deux structures :

- **Blessings of the Forest CIC**, au Royaume-Uni : levée de fonds et gestion des projets ;
- **l'ONG Blessings of the Forest Gabon**, à Libreville : mise en œuvre avec les associations villageoises et les administrations.

Son action passe d'abord par le plaidoyer (reconnaissance et protection de l'iboga, des savoirs traditionnels et des droits des communautés), ancré sur le terrain par des plantations communautaires, des bourses et un soutien social.

### Objectifs du site

- **Informer** sur l'iboga, ses usages traditionnels, la molécule qui en est extraite (l'ibogaïne) et les menaces qui pèsent sur la plante.
- **Porter le plaidoyer** : vision de BOTF, suivi des recommandations de 2012, carte des brevets, étude des tendances de recherche, annuaire des acteurs.
- **Faire participer** : forum « Questions ouvertes », candidature des centres de soin, signature de la charte, signalement d'une exploitation illégale.
- **Rendre compte** des projets et donner la parole aux communautés (témoignages vérifiés).
- **Financer** l'action : dons ponctuels ou mensuels, vente de musique d'artistes gabonais, produits artisanaux et goodies.

### Publics

Communautés et traditionnistes gabonais, institutions publiques, chercheurs, journalistes, partenaires et donateurs, grand public. Le site rappelle en tête de page que **BOTF ne vend pas d'iboga** et ne donne aucune information sur sa consommation.

## Plan du site

Toutes les pages existent en `/fr`, `/en` et `/es`. Le menu principal compte sept rubriques.

| Rubrique | Adresse | Contenu |
| --- | --- | --- |
| **Bienvenue** | `/{langue}` | Accueil : vidéo, récit, décret du 22 mai 2026, chiffres clés, actualités, accès aux rubriques, partenaires |
| **L'iboga** | `/iboga` | Pourquoi préserver l'iboga |
| | `/iboga/foret` | L'iboga dans la forêt, avec la carte de répartition |
| | `/iboga/peuples` | Peuples gardiens et savoirs |
| | `/iboga/ibogaine` | De l'iboga à l'ibogaïne, avec l'étude « Tendances de recherche » (`#etude`) |
| | `/iboga/commerce` | Commerce et menaces |
| | `/iboga/protection` | Protection et droits des communautés, cadres juridiques, formulaire de signalement |
| | `/iboga/rites` | Rites et traditions |
| **Plaidoyer** | `/plaidoyer` | Notre plaidoyer |
| | `/plaidoyer/vision` | Vision et appel international, charte à signer |
| | `/plaidoyer/brevets` | Carte des brevets liés à l'iboga |
| | `/plaidoyer/depuis-2012` | Où en est-on depuis 2012 ? Suivi des 15 recommandations du rapport de 2012 |
| | `/plaidoyer/questions-ouvertes` | Forum de contribution, réservé aux membres |
| | `/plaidoyer/annuaire` | Annuaire des acteurs (institutions, recherche, associations, centres) |
| | `/plaidoyer/centres-engages` | Centres engagés : candidature des centres de soin |
| | `/espace-membre` | Compte membre : inscription, connexion, profil (commun au forum et aux centres) |
| **Projets à impact** | `/projets`, `/projets/{association}` | Projets et associations accompagnées |
| | `/temoignages`, `/temoignages/{témoignage}` | La voix des communautés |
| **Actualités** | `/actualites`, `/actualites/{article}` | Actualités et revues de presse |
| **Boutique** | `/boutique` | Accueil de la boutique, vidéo de couverture |
| | `/boutique/musique`, `/boutique/{œuvre}` | Albums d'artistes gabonais, achat et téléchargement |
| | `/boutique/artisanat` | Produits artisanaux |
| | `/boutique/goodies` | Goodies (boutique externe Spreadshop) |
| | `/boutique/merci` | Retour après paiement, lien de téléchargement |
| **À propos** | `/a-propos` | Mission, histoire (frise), membres d'honneur, équipe, contact, mentions légales, confidentialité, accessibilité |
| | `/ressources` | Bibliothèque : rapports, études, notes de position, guides, textes juridiques |
| | `/faq` | Questions fréquentes |
| Hors menu | `/agir` | Soutenir (don) et devenir partenaire |
| | `/don`, `/don/merci` | Don et retour après paiement |
| | `/newsletter` | Confirmation et désinscription (liens reçus par e-mail) |
| Équipe BOTF | `/gestion` | Interface de gestion du site |

Anciennes adresses redirigées : `/iboga/plante` vers `/iboga/foret`, `/iboga/savoirs` vers `/iboga/protection`, `/plaidoyer/tendances` vers `/iboga/ibogaine#etude`.

## Fonctionnalités

### Contenus et plaidoyer

- **Onglets de « L'iboga »** : chapitres en Markdown, photos légendées, sommaire, encadrés, termes expliqués au survol et blocs interactifs fournis par BOTF (carte de répartition, types d'iboga, frise « De la plante à la molécule »).
- **Étude « Tendances de recherche »** : vingt-deux ans de recherches Google sur l'iboga et l'ibogaïne, réalisée par l'équipe Data. Repliée par défaut dans l'onglet « De l'iboga à l'ibogaïne ».
- **Carte des brevets** : brevets liés à l'iboga par pays.
- **Suivi des recommandations de 2012** : statut de chacune (réalisée, en cours, à faire) et action de BOTF.
- **Annuaire des acteurs** : filtres par zone, catégorie et pays ; demande de mise en relation par BOTF, sans jamais publier de coordonnées personnelles.
- **Chiffres clés**, chacun avec sa source et sa date.
- **Témoignages vérifiés** : publiés seulement après validation communautaire, relecture de la traduction et, pour un contenu sacré, accord des détenteurs du rite.

### Participation

- **Espace membre** : inscription avec confirmation de l'adresse, validation du compte par BOTF, profil, mot de passe oublié, suppression du compte.
- **Questions ouvertes** : quatre discussions ; chaque contribution (texte, document PDF facultatif) est relue avant publication.
- **Centres engagés** : candidature avec charte signée et pièces justificatives privées, examen par BOTF, référencement dans l'annuaire, rappel annuel. L'ouverture des candidatures se règle dans la gestion.
- **Charte** : signature en ligne, publiée après validation.
- **Signalement** d'une exploitation illégale ou d'un brevet suspect : envoyé par e-mail avec une référence, jamais enregistré en base, anonymat possible.
- **Demande de partenariat** et **newsletter** (inscription en deux temps).

### Financement

- **Dons** par Stripe, ponctuels ou mensuels ; le donateur gère son don mensuel sur le portail Stripe.
- **Boutique musicale** : albums vendus en téléchargement (lien valable 7 jours, 5 téléchargements), recettes entièrement reversées aux artistes.
- **Artisanat et goodies** : produits artisanaux présentés en galerie (« Bientôt disponible » tant que la vente n'est pas ouverte), goodies vendus sur Spreadshop.

### Pour tout le site

- **Trois langues**, avec repli sur le français pour un texte non traduit.
- **Accessibilité** visée au niveau AA : contrastes, focus visible, cibles tactiles de 44 pixels, textes alternatifs, mouvements réduits sur demande du système.
- **Faible débit** : images en WebP déclinées en plusieurs tailles, réponses de l'API compressées et mises en cache, vidéos YouTube sans cookie, précédées d'une image d'attente.

## État d'avancement

Situation au 29 décembre 2026. Le site est en ligne en « démo figée » sur Google Cloud Run : https://botf-153587234923.europe-west1.run.app (voir [Mise en production](#mise-en-production)).

| Fonctionnalité | Avancement | Remarques |
| --- | --- | --- |
| Pages publiques (sept rubriques, `/fr`, `/en`, `/es`) | Terminé | Les textes éditoriaux fixes des pages restent en français dans les versions anglaise et espagnole (repli sur le français) |
| Interface de gestion `/gestion`, admin Django de secours | Terminé | Double authentification obligatoire en production |
| Contenus repris de l'ancien site WordPress | Importés, en cours de validation | Points à confirmer par BOTF dans [backend/reprise/A_VALIDER.md](backend/reprise/A_VALIDER.md) |
| Étude « Tendances de recherche », carte des brevets | Terminé | Étude livrée par l'équipe Data, en français seulement |
| Suivi des recommandations de 2012, annuaire, chiffres clés, témoignages | Terminé | Affichés dès que les fiches sont publiées dans la gestion |
| Espace membre, Questions ouvertes, Centres engagés | Terminé | Couverts par les tests automatiques |
| Charte, signalement, partenariat, newsletter | Terminé | En ligne, les e-mails partent dans les journaux tant que Brevo n'est pas configuré |
| Dons et boutique musicale (Stripe) | Développé et testé (tests automatiques) | Inactifs en ligne : la démo figée utilise des clés Stripe factices |
| Artisanat | Galerie en place | Vente pas encore ouverte (« Bientôt disponible ») |
| Goodies | Terminé | Lien vers la boutique externe Spreadshop |
| Mise en ligne | Démo figée sur Cloud Run | Base et médias dans l'image, modifications faites en ligne non conservées |

## Reste à développer

- **Vraie mise en production** : base PostgreSQL (Cloud SQL), buckets Cloud Storage et secrets (Secret Manager). Le script [deploy/cloudrun/deployer.sh](deploy/cloudrun/deployer.sh) et son guide sont prêts, mais n'ont pas encore été lancés sur Google Cloud. Le déploiement sur une machine virtuelle (Nginx, Gunicorn) décrit plus bas viendra ensuite.
- **E-mails** : créer la clé SMTP Brevo et la renseigner (`EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`).
- **Paiements** : renseigner les clés Stripe (test, puis réelles) et déclarer le webhook `/api/stripe/webhook/`.
- **Domaine** : relier `blessingsoftheforest.org` au service Cloud Run.
- **Traductions** : textes éditoriaux fixes des pages en anglais et en espagnol (l'en-tête, le pied de page, le panneau « Agir » et les contenus de l'API sont déjà traduits).
- **Photos autorisées** pour l'accueil, le récit et l'équipe : des cadres réservés restent en place tant qu'elles manquent.
- **Validation par BOTF** : contenus repris de l'ancien site, rôle des Nzimbets.
- **Extraits audio de la boutique** : absents de la démo en ligne (les fichiers audio ne vont pas dans le dépôt), à déposer une fois Cloud Storage en place.
- **Vente d'artisanat** : à ouvrir quand BOTF le décidera.

## Architecture technique

```
navigateur ──> Nginx ─┬─ /api/, /media/ ──> Django (Gunicorn) ──> PostgreSQL
                      │                         └──> Stripe, e-mail, Google Cloud Storage
                      └─ tout le reste ───> serveur Node du front ──> Django (API_URL, adresse interne)
```

| Partie | Technologies |
| --- | --- |
| Front | React Router 8 en rendu serveur (mode « framework »), React 19, TypeScript, Vite ; CSS sans framework |
| Back | Python, Django 5.2 LTS, Django REST Framework, drf-spectacular, django-modeltranslation, django-filter |
| Base | PostgreSQL 16 (Docker en local) |
| Paiements | Stripe (dons, musique), webhook unique |
| Médias | Google Cloud Storage en production : bucket public et bucket privé (fichiers vendus, pièces justificatives) |
| Sécurité | django-otp (double authentification), django-axes (blocage après erreurs), Content-Security-Policy |
| Production | VM Google Cloud, Nginx, Gunicorn, Node |

Points clés :

- **Même adresse pour le site et l'API** : le cookie de session et le jeton CSRF de `/gestion` et de l'espace membre en dépendent.
- **Rendu serveur** : chaque page lit l'API au moment de la requête. Un contenu publié apparaît au chargement suivant, sans rebuild.
- **Langue** : la langue de l'adresse est transmise à l'API par l'en-tête `Accept-Language`.
- **Formulaires** : ils passent par le serveur du front, qui relaie l'adresse IP du visiteur à Django pour les limites anti-abus.

## Organisation du dépôt

```
site-vitrine/
├── README.md              ce fichier
├── deploy/cloudrun/       mise en ligne sur Google Cloud Run (script, configuration, guide)
├── deploy/demo/           copie de la démo (base SQLite, médias) pour la démo figée sur Cloud Run
├── frontend/              site public et interface de gestion
│   ├── app/
│   │   ├── routes.ts          toutes les adresses
│   │   ├── routes/            une page par fichier (chargement des données et affichage)
│   │   ├── routes/gestion/    écrans de l'interface de gestion
│   │   ├── gestion/           appels à l'API de gestion, formulaires, éditeur, médiathèque
│   │   ├── contenus/          registre des pages, fusion avec les modifications, rendu
│   │   ├── components/        composants partagés (frise, lecteurs, Markdown, carte des brevets, étude…)
│   │   ├── lib/               accès à l'API, traductions, navigation, textes d'origine
│   │   └── app.css            styles du site
│   └── public/            polices, photos, portraits, logos, blocs interactifs de BOTF
└── backend/               API Django
    ├── config/            réglages et adresses
    ├── reprise/           contenus repris de l'ancien site WordPress
    └── <applications>     voir le tableau ci-dessous
```

| Application Django | Rôle | Modèles principaux |
| --- | --- | --- |
| `core` | Socle : listes de référence, sécurité, webhook Stripe, purge des données | `Province`, `Rite`, `Domaine`, `Theme` |
| `site_web` | Contenus des pages, apparence, médiathèque, API de gestion | `Contenu`, `Revision`, `Media` |
| `actualites` | Actualités et revues de presse | `Actualite` |
| `chiffres` | Chiffres clés sourcés | `ChiffreCle` |
| `plaidoyer` | Frise du plaidoyer, suivi 2012, annuaire, mises en relation | `Jalon`, `Recommandation`, `Acteur`, `DemandeMiseEnRelation` |
| `ressources` | Bibliothèque de documents | `Document` |
| `projets` | Associations accompagnées et leurs photos | `Association`, `PhotoAssociation` |
| `temoignages` | Témoignages et déclarations des communautés | `Temoignage`, `Declaration` |
| `charte` | Signataires de la charte | `Signataire` |
| `contacts` | Partenariats et newsletter | `DemandePartenariat`, `InscriptionNewsletter` |
| `dons` | Dons et versements | `Don`, `Versement`, `MontantSuggere` |
| `boutique` | Artistes, albums, achats, artisanat | `Artiste`, `Oeuvre`, `Piste`, `Achat`, `ProduitArtisanal` |
| `membres` | Comptes de l'espace membre | `Membre` |
| `forum` | Questions ouvertes | `Rubrique`, `Contribution` |
| `centres` | Candidatures des centres engagés | `Candidature`, `PieceJustificative` |

## Contenus et interface de gestion

### Deux sortes de contenus

- **Les textes et la mise en page des pages** (titres, chapitres, listes, photos, boutons) : leur structure et leurs textes d'origine sont décrits dans `frontend/app/contenus/registre/`. La base ne garde que ce que l'équipe modifie, dans le modèle `Contenu` (version publiée, brouillon et 30 dernières versions). Ajouter un champ ou une section ne demande donc aucune migration : il suffit de le déclarer dans le registre avec sa valeur par défaut, puis de l'afficher dans la page.
- **Les fiches** (actualités, associations, témoignages, documents, acteurs, œuvres, dons…) : modèles Django classiques, gérés dans les listes de la gestion.

### L'interface `/gestion`

Sur le modèle de WordPress : tableau de bord, pages, apparence (logo, couleurs, polices, menus, pied de page), médiathèque et les rubriques suivantes.

| Rubrique | Contenus |
| --- | --- |
| Contenus | Actualités, frise du plaidoyer, recommandations de 2012, annuaire, chiffres clés, documents |
| Projets et communautés | Associations, déclarations, témoignages |
| Boutique | Artistes, œuvres, produits artisanaux, achats |
| Contacts | Partenariats, mises en relation, newsletter, signataires de la charte |
| Espace membre | Membres, contributions, discussions, candidatures des centres |
| Dons | Dons, montants suggérés |
| Listes de référence | Provinces, rites, domaines, thèmes |

- **Droits** : groupe « Rédaction » (contenus, sans accès aux donateurs ni aux acheteurs) et groupe « Trésorerie » (dons, ventes, relevés).
- **Aperçu** : `?apercu=1` sur une page publique affiche le brouillon à un membre de l'équipe connecté.
- **Mise en forme** : les champs de texte acceptent un Markdown simple (gras, italique, liens, listes, tableaux, encadrés, `{{terme|définition}}`). Une adresse e-mail écrite telle quelle devient un lien.
- **Configuration** : colonnes, filtres, formulaires et droits de chaque modèle sont lus dans les `ModelAdmin` de Django (`backend/site_web/gestion/registre.py`). L'admin Django reste disponible en secours, à l'adresse `ADMIN_URL`.

## API

Documentation interactive : `/api/docs/` (réservée à l'équipe en production), schéma OpenAPI : `/api/schema/`. Lecture publique des contenus publiés ; les formulaires sont en `POST`.

| Domaine | Adresses principales |
| --- | --- |
| Contenus des pages | `GET /api/contenus/<page>/` |
| Contenus éditoriaux | `/api/actualites/`, `/api/chiffres/`, `/api/jalons/`, `/api/documents/`, `/api/temoignages/`, `/api/declarations/`, `/api/associations/` (et `/carte/` en GeoJSON) |
| Plaidoyer | `/api/acteurs/`, `/api/plaidoyer/suivi/`, `/api/plaidoyer/mises-en-relation/`, `/api/carte-brevets/` |
| Participation | `/api/charte/signataires/`, `/api/signalements/`, `/api/partenariats/`, `/api/newsletter/` |
| Espace membre | `/api/membres/` (inscription, connexion, profil, mot de passe), `/api/forum/`, `/api/centres/` |
| Dons et boutique | `/api/dons/`, `/api/boutique/`, `/api/stripe/webhook/` |
| Gestion | `/api/gestion/` (équipe connectée seulement) |
| Listes de référence | `/api/provinces/`, `/api/rites/`, `/api/domaines/`, `/api/themes/` |
| Sonde | `/api/sante/` |

Le détail des paramètres, filtres et règles est dans [backend/README.md](backend/README.md).

## Prérequis techniques et dépendances

**Sur le poste** : Git, Python 3.12 ou plus, Node 22 ou plus avec npm, Docker Desktop démarré (base PostgreSQL 16 de développement, et construction de l'image Cloud Run).

**Dépendances du back** ([backend/requirements.txt](backend/requirements.txt), versions figées) : Django 5.2 LTS, Django REST Framework, drf-spectacular, django-cors-headers, django-filter, django-modeltranslation, python-decouple, psycopg2, Pillow, stripe, mutagen et imageio-ffmpeg (fichiers audio), django-otp, qrcode, django-axes, gunicorn, whitenoise, django-storages (Google Cloud Storage), pytest et pytest-django.

**Dépendances du front** ([frontend/package.json](frontend/package.json)) : React 19, React Router 8 (rendu serveur), Express et compression (serveur de production), isbot ; TypeScript et Vite pour le développement.

**Services externes** : Stripe (paiements), Brevo (envoi des e-mails), Google Cloud (Cloud Run, Cloud Build, et pour la vraie production Cloud SQL, Cloud Storage, Secret Manager), YouTube sans cookie (vidéos), Spreadshop (goodies).

## Installation locale

### 1. API (http://localhost:8000)

```bash
cd backend
cp .env.example .env            # puis renseigner SECRET_KEY (commande dans le fichier)
docker compose up -d            # base PostgreSQL sur le port 5434
python -m venv venv
venv\Scripts\activate           # Windows ; source venv/bin/activate ailleurs
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Pour reprendre les contenus de l'ancien site (importés non publiés) : `python manage.py importer_reprise --medias`.

### 2. Site (http://localhost:5173)

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

L'interface de gestion est à http://localhost:5173/gestion, avec le compte créé par `createsuperuser`. En local (`DEBUG=True`), la double authentification est désactivée.

### Variables d'environnement principales

Les fichiers `.env.example` des deux dossiers décrivent chaque variable.

| Variable | Où | Rôle |
| --- | --- | --- |
| `API_URL` | front | Adresse de Django vue du serveur Node (adresse interne en production) |
| `API_PUBLIC_URL` | front | Adresse publique des médias, si elle diffère de `API_URL` |
| `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS` | back | Réglages de base de Django |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | back | Base PostgreSQL |
| `FRONTEND_URL` | back | Adresse du site, pour les liens des e-mails et les retours Stripe |
| `CSRF_TRUSTED_ORIGINS`, `NUM_PROXIES` | back | Fonctionnement derrière Nginx |
| `ADMIN_URL` | back | Adresse de l'admin Django de secours |
| `STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_PORTAIL_URL` | back | Paiements |
| `GS_BUCKET_NAME`, `GS_BUCKET_PRIVE` | back | Stockage des médias publics et privés |
| `EMAIL_BACKEND`, `DEFAULT_FROM_EMAIL`, `CONTACT_EMAIL`, `SIGNALEMENT_EMAIL`, `ADMINS` | les deux | E-mails : expéditeur, contact, signalements, erreurs |
| `SPREADSHOP_URL` | les deux | Lien de la boutique de goodies |

## Tests et vérifications

Avant chaque commit, dans `backend/` :

```bash
python -m pytest                                   # tests de l'API
python manage.py makemigrations --check --dry-run  # aucune migration oubliée
```

Dans `frontend/` :

```bash
npm run typecheck    # types, routes comprises
npm run build        # build de production
```

Vérifier aussi à la main les pages touchées dans les trois langues, sur ordinateur et sur mobile (pas de débordement horizontal).

## Mise en production

**Aujourd'hui, le site est en ligne sur Google Cloud Run en « démo figée »** : le service est relié au dépôt GitHub et reconstruit à chaque envoi sur `main`, depuis le `Dockerfile` à la racine (site et Django dans le même conteneur). La base SQLite et les médias de la démo sont dans l'image ([deploy/demo/](deploy/demo/)), les réglages dans [deploy/cloudrun/demo.env](deploy/cloudrun/demo.env) : rien n'est à saisir dans la console. Ce qui est modifié en ligne est perdu au redémarrage suivant.

**Ensuite, la vraie production sur Cloud Run** : Cloud SQL, Cloud Storage et Secret Manager, avec `deploy/cloudrun/deployer.sh`. Le mode d'emploi pas à pas des deux variantes est dans [deploy/cloudrun/README.md](deploy/cloudrun/README.md), avec l'exemple de configuration sans secret [deploy/cloudrun/config.exemple.sh](deploy/cloudrun/config.exemple.sh). Les étapes ci-dessous décrivent le déploiement prévu plus tard sur une machine virtuelle (Nginx et Gunicorn).

**API**, à chaque mise en production :

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py collectstatic --noinput
python manage.py generer_variantes          # versions WebP manquantes
python manage.py check --deploy
```

Avec `DEBUG=False`, Django refuse de démarrer si un réglage indispensable manque (liste dans `backend/core/checks.py`).

**Site** :

```bash
npm ci
npm run build
npm start                                   # port 3000, ou PORT
```

**Nginx** : `/api/` et `/media/` vers Django, le reste vers le serveur Node ; `NUM_PROXIES=1` côté Django ; `client_max_body_size 500m;` pour les dépôts de médias.

**Tâches planifiées, chaque jour** :

- `python manage.py purger_donnees_personnelles` : efface les données personnelles arrivées au terme de leur durée de conservation ;
- `python manage.py rappeler_revues_centres` : prévient par e-mail chaque centre engagé, et l'équipe, avant la revue annuelle de son référencement.

**Premier compte de l'équipe** : `python manage.py createsuperuser`, puis `python manage.py activer_double_auth <identifiant>` (QR code et codes de secours affichés une seule fois).

## Sécurité et données personnelles

- **Gestion et admin** : mot de passe et code à 6 chiffres d'une application d'authentification ; blocage d'une heure après 5 mots de passe erronés ; session de 8 heures.
- **Paiements** : aucune donnée de carte ne passe par BOTF ; un don ou un achat n'est confirmé que par le webhook Stripe.
- **Fichiers** : formats contrôlés (jamais de SVG), fichiers vendus et pièces justificatives dans un stockage privé, servis par des adresses signées de courte durée.
- **Limites anti-abus** sur tous les formulaires (nombre d'envois par heure et par adresse IP).
- **Conservation limitée** : dons ou achats jamais payés effacés après 180 jours, nom et e-mail des dons payés après 7 ans, comptes membres non confirmés après 30 jours, demandes de mise en relation un an après traitement, candidatures refusées ou retirées après deux ans. Le détail figure sur la page « À propos », section Confidentialité.
- **Annuaire et projets** : aucune personne, aucun numéro ni e-mail publié ; positions arrondies à environ 1 km.

## Anomalies connues et difficultés rencontrées

### Anomalies connues

- **Démo en ligne non persistante** : la base et les médias vivent dans le conteneur. Un redémarrage, un nouvel envoi sur `main` ou l'arrêt de l'instance après une période sans visite remettent la démo dans l'état du dépôt. Avec plusieurs instances, chacune aurait sa propre base : il faut limiter le service à une instance dans la console Cloud Run.
- **Adresse à utiliser pour la gestion en ligne** : celle de la forme `https://<service>-<numéro du projet>.europe-west1.run.app`. L'ancienne forme en `….a.run.app` est refusée par la protection CSRF.
- **Dons, achats et e-mails inactifs en ligne** tant que les clés Stripe et Brevo ne sont pas renseignées.
- **Lecteurs d'extraits de la boutique vides** dans la démo en ligne (fichiers audio hors dépôt).
- **Accès de l'administration de la démo dans le dépôt** : [deploy/cloudrun/demo.env](deploy/cloudrun/demo.env) contient l'empreinte du mot de passe (pas le mot de passe lui-même) et la clé de double authentification du compte de la démo, pour un démarrage sans saisie. Pour la vraie production, ces éléments passeront dans Secret Manager et seront retirés du dépôt.
- **Un test du back échoue** : `core/tests/test_securite.py::test_nouveaux_codes_de_secours_invalident_les_anciens` (167 tests sur 168 passent). Le test enchaîne deux codes de secours dans la même seconde ; après le premier, refusé à juste titre, django-otp impose un délai et refuse aussi le second. L'application se comporte correctement, le test doit attendre ou remettre ce délai à zéro.
- **Gros fichier JavaScript** : la carte des brevets pèse environ 1,2 Mo (290 Ko compressé). Elle est chargée à la demande, seulement sur sa page.

### Difficultés rencontrées

- **Cloud Run depuis la console** : la construction depuis le dépôt cherche un `Dockerfile` à la racine. D'où l'image unique (site et Django dans un conteneur, `deploy/cloudrun/demarrer.sh`), à côté de la variante à deux conteneurs.
- **Django derrière un relais** : sans l'en-tête `X-Forwarded-Proto`, Django en production redirige vers HTTPS les appels internes du site, qui restaient bloqués. Le serveur du site transmet désormais cet en-tête.
- **Versions WebP de la médiathèque** : `generer_variantes` ne traitait pas les images de la médiathèque citées dans les pages ; elles manquaient en ligne. Corrigé.
- **Fins de ligne** : les scripts lancés sous Linux doivent garder des fins de ligne Unix même depuis Windows, et les fichiers de la démo (base, images) ne doivent jamais être convertis : règles dans `.gitattributes`.

## Règles du projet

- **Langue** : code, commentaires, messages de commit et textes du site en français.
- **Répartition** : le front et le back ont chacun leur développeur. Un changement qui touche l'autre partie se signale à son développeur avant le commit.
- **Branches** : le travail se fait sur `main`. Récupérer `main` avant de commencer, surtout avant de créer une migration : deux migrations portant le même numéro bloquent le déploiement.
- **Jamais dans git** : les fichiers `.env`, les fichiers audio vendus par la boutique, les documents de travail de BOTF (PDF et DOCX à la racine, voir `.gitignore`).
- **Fichiers livrés par d'autres** :
  - `frontend/app/components/tendances-iboga/` : étude de l'équipe Data. Ne la modifier qu'à sa demande : chiffres, dates et mentions ont été arrêtés avec la direction. Une mise à jour remplace les fichiers livrés.
  - `frontend/public/blocs/` : blocs interactifs fournis par BOTF. Ne les modifier qu'à leur demande.
- **Contenus sensibles** : témoignages, photos de personnes reconnaissables, savoirs sacrés et données personnelles ne se publient qu'avec l'accord des personnes et, pour un savoir rituel, des détenteurs du rite.
- **Exactitude** : ne jamais compléter un fait, une date, un chiffre ou une pratique rituelle sans source ; demander à BOTF.
- **Rédaction** : pas de tiret comme ponctuation dans les textes du site ; un intervalle s'écrit « 2004 à 2008 ».
- **Messages de commit** : une première ligne qui dit ce qui change (« Tendances : nouveaux textes des 4 chiffres clés »), puis au besoin le pourquoi. Jamais de message vide de sens comme « new ».

## Historique des commits

L'historique de `main` se lit avec `git log`. Quatre commits anciens ont un message trop vague ; l'historique publié n'est pas réécrit, leur contenu est donc résumé ici :

| Commit | Date | Message | Contenu réel |
| --- | --- | --- | --- |
| `0c22d4a` | 22/10/2026 | Backend | Première version de l'API Django, rangée dans `backend/` (applications, modèles, traductions) |
| `6893bb0` | 23/11/2026 | new | Interface de gestion (écrans du front et API `site_web`), registre des contenus, reprise de l'ancien site, pages du site (117 fichiers) |
| `a7e7b31` | 23/11/2026 | new | Retouches des pages Plaidoyer et Savoirs, de la gestion et de la carte des brevets (18 fichiers, front et back) |
| `1fc72f2` | 23/12/2026 | new | Première version de l'image unique Cloud Run (`Dockerfile`, `deploy/cloudrun/demarrer.sh`) |

## Glossaire

| Terme | Sens sur le site |
| --- | --- |
| Iboga | *Tabernanthe iboga*, arbuste des forêts d'Afrique centrale, plante sacrée au Gabon |
| Ibogaïne | Molécule extraite de la racine de l'iboga, étudiée hors du Gabon, notamment contre les addictions |
| Bwiti, Bwete | Tradition spirituelle et initiatique gabonaise liée à l'iboga, avec plusieurs rites (Missoko, Dissumba…) |
| Traditionnistes | Gardiens et praticiens des traditions liées à l'iboga |
| Protocole de Nagoya | Accord international sur l'accès aux ressources génétiques et le partage juste des avantages qui en découlent |
| Rapport de 2012 | « Iboga : État des lieux & perspectives au Gabon et à l'international », Yann Guignon, Traits d'Union / Fondation Sylvia Bongo Ondimba ; ses 15 recommandations sont suivies sur `/plaidoyer/depuis-2012` |
| CIC | *Community Interest Company*, statut britannique d'entreprise d'intérêt collectif |

## Documentation détaillée

- [frontend/README.md](frontend/README.md) : commandes du front, données en temps réel, formulaires, registre des contenus, blocs interactifs, étude Tendances.
- [backend/README.md](backend/README.md) : sécurité, fluidité, déploiement, points d'accès de l'API, reprise de l'ancien site, interface de gestion, dons, boutique et Stripe.
- [deploy/cloudrun/README.md](deploy/cloudrun/README.md) : mise en ligne sur Google Cloud Run.
- [backend/reprise/A_VALIDER.md](backend/reprise/A_VALIDER.md) : contenus repris qui attendent une confirmation de BOTF.

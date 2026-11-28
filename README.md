# SAYTH

**Du code à l'image.**

![Identité SAYTH](platform/public/brand/logo-light.svg#gh-light-mode-only)
![Identité SAYTH](platform/public/brand/logo-dark.svg#gh-dark-mode-only)

`v0.5.1` · Développement privé · Phase 2 en cours

## Pourquoi je développe SAYTH

À l'origine, SAYTH était un portfolio qui me permettait de présenter mes projets de développement web et les réalisations photographiques que je partage avec Amythis. Aujourd'hui, je souhaite faire évoluer ce projet vers une structure multiservice capable d'accompagner les particuliers et les entreprises dans leurs projets numériques, informatiques et audiovisuels.

Mon objectif est de réunir dans un même environnement la conception de sites et d'outils, l'automatisation des processus, l'assistance informatique et la création de contenus visuels. Je veux également développer mes propres logiciels et API, afin de proposer à terme des produits numériques qui ne dépendent pas uniquement de prestations sur mesure.

Je construis donc bien plus qu'un site vitrine : une plateforme qui doit permettre de gérer l'activité de SAYTH de la première demande de devis jusqu'à la livraison du projet, en passant par les échanges avec le client, le suivi commercial, les réservations et les paiements.

## Les six univers de SAYTH

| Pôle | Ambition |
| --- | --- |
| **SAYTH Digital** | Développement web, e-commerce, Shopify et outils sur mesure. |
| **SAYTH Intelligence** | Automatisation administrative, commerciale et documentaire. |
| **SAYTH IT** | Assistance, maintenance, déploiement, serveurs, virtualisation et sauvegarde. |
| **SAYTH Studio** | Photographie, production vidéo, montage, retouche et contenus visuels. |
| **SAYTH Software** | Scripts, micro-SaaS et produits numériques propriétaires. |
| **SAYTH Developers** | API commerciales, documentation et outils pour développeurs. |

Les quatre premiers pôles constituent le cœur des prestations envisagées au lancement. Les produits Software et les API Developers seront proposés uniquement lorsqu'ils seront suffisamment aboutis et testés.

Je souhaite rendre SAYTH accessible en français et en anglais, en France comme à l'international, avec une expérience cohérente sur ordinateur, tablette et mobile. Les prestations seront chiffrées sur devis, avec un acompte de 20 % et des conditions de solde définies selon le projet.

## Une plateforme pensée pour trois usages

- **Site commercial** : découvrir les expertises, consulter les réalisations, préciser son besoin et demander un devis ou un créneau.
- **Espace client** : retrouver ses devis, ses projets, ses échanges, ses réservations et, à terme, ses documents, paiements et galeries privées.
- **Administration** : piloter l'activité, gérer les collaborateurs, les prospects, le catalogue, les devis, les finances et les projets avec des permissions adaptées à chacun.

Je prends en charge la partie développement, informatique et automatisation. Amythis intervient sur le pôle audiovisuel. Je souhaite que l'administration reste simple à utiliser, même sans connaissances techniques, tout en séparant rigoureusement les droits d'accès et les données de chaque client.

## Où en est le projet ?

**Dernière version du code : 0.5.1 — 28 novembre 2026.**

Le portfolio d'origine est conservé à la racine du dépôt. La nouvelle application est développée dans le dossier `platform/`, sur la branche `feature/sayth-platform`. Elle ne remplace pas encore le portfolio actuellement en ligne.

| Phase | Objectif | État actuel |
| --- | --- | --- |
| P0 | Audit, identité visuelle, architecture, schéma SQL et contrats API | Conception terminée ; validation technique reportée |
| P1 | Site commercial bilingue, thèmes, catalogue, portfolio et formulaires | Développement initial codé avec réserves |
| P2 | Authentification, permissions, administration, CRM, finances et réservation | **En cours** |
| P3 | Espace client, Studio, galeries, messagerie, calendrier et paiements | Partiellement codé |
| P4 | Marketing, boutique, licences, Document API et portail Developers | À développer |
| P5 | PWA, recette globale, sécurité, conformité et lancement | À réaliser |

### Ce que j'ai déjà développé

- Une identité visuelle SAYTH, six sous-marques, un design system et les thèmes clair, sombre et système.
- Un site FR/EN avec 27 prestations détaillées, neuf réalisations issues du portfolio existant, un configurateur de devis en six étapes, une FAQ et des formulaires publics.
- Les premiers parcours de connexion, inscription, récupération de mot de passe, MFA, rôles personnalisés et invitations de collaborateurs.
- Les espaces administrateur et client, les devis, la gestion initiale des projets, les réservations avec propositions de créneaux, la messagerie et les notifications internes.
- Un premier CRM avec fiches prospects, pipeline commercial, notes, historique, relances et conversion des demandes entrantes.
- Une administration du catalogue avec brouillons bilingues, publication explicite en base locale et journal d'audit.

À ce stade, le dépôt contient **16 migrations PostgreSQL et 123 assertions de tests SQL préparées**. J'ai également effectué trois passes de revue de la P2 portant sur la sécurité, la cohérence métier et les régressions.

### Ce qu'il me reste à faire en priorité

Je poursuis la phase 2 dans l'ordre de la feuille de route : raccordement du catalogue administrable au site public, création de nouvelles prestations et offres, finalisation du CRM et des imports CSV/XLSX, gestion des exclusions, versions et PDF des devis, dépenses, commissions et réservations. Les intégrations OAuth et la récupération du second facteur restent également à finaliser et à tester.

Les galeries privées, le stockage des médias, les paiements en ligne, la synchronisation Google Calendar, les produits numériques et les API commerciales font partie des lots suivants.

### État de validation

La présence du code ne signifie pas que la fonctionnalité est validée. Les vérifications statiques ont été effectuées, mais la compilation Next.js, les migrations sur Supabase local, les tests SQL et les contrôles visuels restent à exécuter. GitHub Actions a rencontré des erreurs de démarrage et l'environnement de développement utilisé jusqu'ici n'a pas pu accéder au registre npm.

Les formulaires de réception sont désactivés par défaut et réservés aux essais locaux avec des données fictives. Aucun service de paiement réel, aucune vente numérique ni API commerciale n'est activé. Le projet n'est pas prêt pour la production.

## Architecture technique

| Composant | Technologie |
| --- | --- |
| Interface et serveur | Next.js 16, React 19, TypeScript |
| Design | CSS personnalisé, Sora, Inter, next-themes |
| Base de données | PostgreSQL via Supabase, migrations et RLS |
| Authentification | Supabase Auth, sessions et MFA TOTP |
| Validation | Zod |
| API | REST versionnée, OpenAPI 3.1 |
| Tests | Node.js, Playwright, pgTAP |
| Infrastructure cible | Cloudflare Workers via OpenNext, Cloudflare R2, Supabase |
| Intégrations prévues | Resend, Google Calendar, Stripe et PayPal |

Je privilégie une architecture modulaire, une séparation stricte des droits, des coûts maîtrisés et des services externes uniquement lorsqu'ils apportent une réelle valeur. La compatibilité du runtime Cloudflare reste à démontrer. Je prévois un budget d'infrastructure d'environ 30 € par mois, avec un plafond de 50 €, sous réserve de validation des coûts réels ; aucun nouvel abonnement payant n'a été souscrit pour le développement.

## Structure du dépôt

```text
sayth-portfolio/
├── index.html          # Portfolio original
├── projets.js          # Réalisations originales
├── public/             # Médias et polices du portfolio
├── platform/          # Nouvelle application SAYTH
│   ├── src/            # Pages, composants, logique métier et données
│   ├── public/         # Identité visuelle et médias
│   ├── supabase/       # Migrations et tests de base de données
│   ├── openapi/        # Contrats HTTP actuels et cibles
│   ├── scripts/       # Outils de validation locale
│   └── visual/        # Tests Playwright
└── docs/               # Cahier des charges, architecture et suivi
```

## Démarrer en local

Prérequis : Git, Node.js 22 ou supérieur, npm et Docker pour Supabase local.

```bash
git switch feature/sayth-platform
cd platform
npm install
npm run dev
```

Le site est accessible sur [localhost:3000/fr](http://localhost:3000/fr) et [localhost:3000/en](http://localhost:3000/en). Les parcours nécessitant une base de données demandent la configuration de Supabase local décrite dans le [guide backend](docs/local-backend.md).

Pour les contrôles Windows, depuis `platform/` :

```powershell
powershell -NoProfile -File .\scripts\qa-windows.ps1
```

Les commandes, variables et procédures complémentaires sont dans le [README technique](platform/README.md). Je conserve la branche `main` intacte tant que la nouvelle plateforme n'est pas prête à être mise en ligne.

## Documentation

- [Cahier des charges V2.0 — texte intégral](docs/SAYTH_Cahier_des_charges_V2.0.txt)
- [Feuille de route et tâches restantes](docs/roadmap-execution.md)
- [Architecture technique](docs/architecture-v2.md)
- [Modèle de données cible](docs/database-target-model.md)
- [Design system](docs/design-system-v2.md)
- [Suivi de la phase 2](docs/phase-2-progress.md)
- [Rapport des trois revues P2](docs/p2-review.md)
- [Instructions de reprise du développement](docs/HANDOFF-WORK.md)
- [Documentation du portfolio original](docs/portfolio-original.md)

## Mon objectif à long terme

Je veux construire une activité capable d'évoluer avec les besoins de ses clients, tout en gardant la maîtrise de ses outils, de ses données et de son identité. SAYTH est pour moi un projet entrepreneurial autant que technique : l'objectif est de transformer mes compétences en solutions concrètes, puis de faire évoluer progressivement la plateforme et les services proposés.

Le lancement commercial interviendra après validation technique, définition du statut professionnel et finalisation des obligations légales.

**SAYTH — Du code à l'image.**

# Loady — site vitrine

Site statique Astro + Tailwind CSS de Loady, développé en équipe et indépendant
du dépôt de l’application Android Flutter/Kotlin. Il présente l’application,
ses limites, l’installation et les liens de téléchargement des APK.

Le site ne télécharge pas lui-même les vidéos : cette fonction appartient à
l’application Android.

**En ligne :** [loady-site.vercel.app](https://loady-site.vercel.app) · **Application :** [DazBot13-boopt/dazdownloader](https://github.com/DazBot13-boopt/dazdownloader) · **Fiche du projet :** [dev-chris06.github.io/projets/loady.html](https://dev-chris06.github.io/projets/loady.html)

## Développement

Prérequis : Node.js 22.22 ou supérieur et npm. La CI utilise Node.js 24 sur Linux.

```sh
npm ci
npm run dev
```

## Commandes

```sh
npm run check
npm run build
npm audit --audit-level=moderate
npm run preview
```

Le build statique sort dans `dist/` et peut être déployé sur Vercel.

Le workflow [Site checks](.github/workflows/checks.yml) installe les dépendances
verrouillées, bloque les alertes npm de niveau modéré ou supérieur, vérifie
les fichiers Astro/TypeScript et compile les trois pages à chaque push sur
`main` et pour les pull requests.

Certains modules natifs d’Astro ne sont pas disponibles sous Termux/Android.
Dans cet environnement, la vérification et la compilation sont à effectuer
sur Linux via la CI ; une erreur de chargement de ces modules ne permet pas
de conclure sur la validité du code du site.

## Téléchargement Android

Les boutons pointent vers `releases/latest` du dépôt de l’app (APK arm64 et 32 bits) : ils suivent toujours la dernière version publiée. La version et la taille sont lues sur l’API GitHub au chargement de la page.

Les liens de téléchargement restent accessibles si JavaScript est désactivé
ou si l’API GitHub ne répond pas ; seuls le numéro de version et les tailles
ne sont alors pas ajoutés. La disponibilité des vidéos dépend des plateformes
et du moteur de l’application ; un domaine reconnu ne garantit pas qu’un lien
pourra être téléchargé.

## Pages et données

- Accueil : fonctionnement, fonctionnalités, aperçus, installation, FAQ et équipe.
- Confidentialité : données locales, Firebase Analytics, notifications et services externes.
- Conditions : limites d’utilisation et lien vers la licence de l’application.

Le site ne possède ni compte utilisateur, ni formulaire de collecte, ni serveur
de téléchargement. Le navigateur contacte GitHub pour les informations de
version et les avatars ; le choix du thème est conservé dans `localStorage`.
L’application Android utilise Firebase Analytics et Cloud Messaging : la
présentation « sans serveur Loady » ne signifie pas « sans service externe ».

## Contenu du projet

- `src/pages/index.astro` : page d’accueil.
- `src/pages/confidentialite.astro` : politique de confidentialité.
- `src/components/` : en-tête et pied de page communs.
- `src/data/site.ts` : liens (APK, dépôt, contact), équipe, version Android minimale.
- `src/layouts/BaseLayout.astro` : métadonnées, thème et structure HTML.
- `src/styles/global.css` : styles responsive et thèmes.
- `public/images/` : captures de l’application fournies pour la maquette.
- `site.md`, `plan.md`, `wireframe.md` : cadrage, textes et plan de réalisation.

## Contributions et licence

L’équipe est présentée sur le site ; les contributions au code sont consultables
dans l’historique Git. Signaler les problèmes du site dans les issues de ce
dépôt, et ceux de l’application dans le dépôt Android.

Le dépôt du site ne contient pas de fichier `LICENSE`. La licence GPL de
l’application Android est définie dans son propre dépôt ; elle ne constitue
pas une licence déclarée pour ce site.

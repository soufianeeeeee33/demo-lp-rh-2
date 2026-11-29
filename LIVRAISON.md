# Rayan House : guide de la landing page

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | La page |
| `styles.css` | Couleurs, mise en page, animations |
| `main.js` | Animations, menu, calendrier, formulaire |
| `data.js` | Réglages : connexion Supabase (ou, sans backend, tarifs, dates réservées et envoi des demandes) |
| `img/` | Photos utilisées sur la page |
| `admin.html`, `admin.js`, `admin.css` | Espace de l'hôte : demandes, réservations, dates bloquées, tarifs |
| `supabase/` | Backend : base de données (`schema.sql`), e-mail à l'hôte (`functions/`) et **guide d'installation (`GUIDE.md`)** |

## Backend (recommandé)
Suivre `supabase/GUIDE.md`, environ 30 minutes.
Une fois le backend installé, les sections « Tenir la page à jour » et « Recevoir les demandes » ci-dessous ne servent plus : tout se gère depuis `admin.html`.

Le dossier `rayan house images/` contient les photos d'origine. Il n'est pas nécessaire en ligne.

## Mettre la page en ligne

La page ne demande ni serveur ni base de données. Elle peut être hébergée gratuitement, par exemple :

1. Créer un compte sur Netlify (netlify.com).
2. Glisser le dossier dans « Deploy manually ».
3. Relier ensuite le nom de domaine, par exemple `rayanhouse.ma`.

Une fois l'adresse connue, remplacer `[DOMAINE]` dans `index.html` (2 lignes en haut du fichier, balises `og:`). Ces deux lignes servent à l'aperçu du lien sur WhatsApp et Facebook.

## Tenir la page à jour (`data.js`)

### Tarifs
Remplacer `null` par le prix de la nuit, en dirhams :
```js
{ id: 2, nom: "Chambre 2 · Deluxe", prix: 650 },
```
Le prix s'affiche alors dans la liste des chambres, et le total se calcule dans le formulaire.

### Dates déjà réservées
Ajouter une ligne par réservation. `du` est le jour d'arrivée, `au` le jour de départ :
```js
reservations: [
  { chambre: 2, du: "2026-12-20", au: "2026-12-27" },
],
```
Ces nuits apparaissent barrées dans le calendrier pour cette chambre.

**Attention : le calendrier ne se met pas à jour tout seul.** Chaque réservation doit être ajoutée à la main. Ensuite, il faut renvoyer le dossier en ligne.

### Recevoir les demandes de réservation
Remplir **une** des deux lignes :
```js
envoi: {
  endpoint: "",                 // adresse d'un service de formulaire (Formspree, Web3Forms…)
  whatsapp: "2126XXXXXXXX"      // ou : numéro WhatsApp, format international sans + ni espaces
}
```
- **WhatsApp** : le client remplit le formulaire, puis WhatsApp s'ouvre avec sa demande déjà rédigée.
- **Endpoint** : la demande arrive par e-mail, via le service choisi.

**Tant qu'aucune des deux lignes n'est remplie, les demandes ne partent pas.** Il faut le faire avant la mise en ligne.

Chaque demande doit ensuite être confirmée au client par l'hôte. La page l'annonce aux clients.

## Plus tard : paiement en ligne et disponibilités automatiques
Il faudra un service de réservation (calendrier partagé et paiement, Stripe par exemple). Le formulaire est prêt à être relié : seule l'adresse `endpoint` change.

## Crédits
Deux boutons et un fond reprennent des éléments d'Uiverse.io, sous licence MIT. Les crédits sont en commentaire dans le code. Ces commentaires doivent rester.

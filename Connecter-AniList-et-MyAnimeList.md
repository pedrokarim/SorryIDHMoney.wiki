Sur une page d’épisode Voiranime, SorryIDHMoney peut marquer l’épisode comme vu sur votre liste AniList et votre liste MyAnimeList. Pour écrire dans vos listes, l’extension passe par l’API officielle des deux sites, et chacun demande une « application API » : une fiche, créée une seule fois sur votre compte, qui donne un client ID.

Chacun crée ses propres applications. L’adresse de retour qu’elles demandent dépend de l’identifiant de l’extension, et cet identifiant change d’une installation à l’autre : celui d’une extension chargée en mode développeur dépend du dossier où elle se trouve.

Comptez cinq minutes. Il faut l’extension installée (voir le [README](https://github.com/pedrokarim/SorryIDHMoney#installation)) et un compte sur chaque site que vous voulez relier. Un seul des deux suffit.

## 1. Copier l’adresse de retour

Ouvrez les paramètres de l’extension : clic sur l’icône SorryIDHMoney, puis sur la roue dentée de la popup (ou clic droit sur l’icône, puis « Options »). Dépliez la section « Listes ».

La première ligne, « Adresse de retour », donne une adresse en `https://….chromiumapp.org/`. Le bouton « Copier » la place dans le presse-papiers.

![Section « Listes » des paramètres, client ID encore vides](images/options-listes-vide.png)

Gardez cet onglet ouvert : vous y reviendrez coller les client ID.

## 2. Créer l’application AniList

1. Sur AniList, ouvrez [Settings › Developer](https://anilist.co/settings/developer) et cliquez sur « Create New Client ».
2. Name : ce que vous voulez, par exemple « SorryIDHMoney ».
3. Redirect URL : collez l’adresse de retour de l’étape 1, telle quelle, avec le `/` final.
4. Cliquez sur « Save ».

![Création d’un client sur AniList](images/anilist-nouveau-client.png)

Le client apparaît sous « Api Clients ». Cliquez sur son nom : la première ligne, « ID », donne un nombre. C’est le client ID AniList.

![Page du client AniList, ligne ID](images/anilist-client-id.png)

La page montre aussi un secret : l’extension n’en a pas besoin, ne le copiez nulle part.

## 3. Créer l’application MyAnimeList

1. Sur MyAnimeList, ouvrez [Account Settings › API](https://myanimelist.net/apiconfig) et cliquez sur « Create ID ». MyAnimeList redemande parfois votre mot de passe avant d’afficher la page.
2. Remplissez le formulaire :
   - App Name : par exemple « SorryIDHMoney » ;
   - App Type : **other** (l’extension n’a pas de serveur : avec ce type, MyAnimeList ne donne pas de secret, ce qui est voulu) ;
   - App Description : 50 caractères au moins, sans accents (MyAnimeList refuse les caractères spéciaux), par exemple « Browser extension that updates my own list from anime streaming sites. » ;
   - App Redirect URL : l’adresse de retour de l’étape 1 ;
   - Homepage URL : `https://github.com/pedrokarim/SorryIDHMoney` ;
   - Commercial / Non-Commercial : non-commercial ;
   - Name / Company Name : votre pseudo ;
   - Purpose of Use : hobbyist.
3. Acceptez le contrat de licence de l’API, puis cliquez sur « Submit ».

![Formulaire « Create ID » de MyAnimeList, rempli](images/mal-creer-id.png)

De retour sur la page API, cliquez sur « Edit » à côté de l’application : la ligne « Client ID » donne une suite de 32 caractères. C’est le client ID MyAnimeList.

![Page de l’application MyAnimeList, ligne Client ID](images/mal-client-id.png)

MyAnimeList demande de ne pas diffuser ce client ID : gardez-le pour vous, il ne sert qu’à votre installation.

## 4. Connecter les comptes

1. Revenez aux paramètres de l’extension, section « Listes ».
2. Collez le client ID AniList et le client ID MyAnimeList dans leurs champs. Ils s’enregistrent quand vous quittez le champ.
3. Cliquez sur « Connecter » à côté d’AniList. Une petite fenêtre AniList s’ouvre et demande d’autoriser l’application : cliquez sur « Authorize ». La fenêtre se ferme seule.
4. Faites de même pour MyAnimeList (« Allow »).

Chaque ligne affiche alors « Connecté » et votre pseudo.

![Section « Listes » avec les deux comptes connectés](images/options-listes-connecte.png)

## Ensuite

Sur une page d’épisode Voiranime, un quatrième bouton apparaît en bas à gauche, avec le numéro de l’épisode. Il ouvre une fiche avec la couverture et le titre de l’anime visé, puis la progression actuelle et la nouvelle de chaque compte. Rien n’est écrit avant « Marquer comme vu ».

Une fois une fiche validée à la main, passer à l’épisode suivant avec la carte du lecteur marque l’épisode quitté sans rien demander. L’option se coupe dans la même section des paramètres.

## En cas de souci

- La fenêtre affiche une erreur de redirection (« invalid redirect », « redirect_uri mismatch ») : l’adresse enregistrée dans l’application ne correspond pas à celle des paramètres. Recopiez-la, `/` final compris. Elle change si vous déplacez le dossier de l’extension : il faut alors la mettre à jour dans les deux applications.
- La ligne du compte indique « Client ID à saisir ci-dessus » : le champ correspondant est vide.
- La ligne indique « Session expirée » : cliquez sur « Reconnecter ». AniList donne un accès d’un an ; MyAnimeList, de 31 jours, renouvelé seul tant que l’extension sert.
- Changer de client ID déconnecte le compte correspondant : reconnectez-le.

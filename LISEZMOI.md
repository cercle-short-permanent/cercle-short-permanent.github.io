# Site du CRSP — mode d'emploi

Site statique : 5 pages (`index.html`, `adhesion.html`, `merci.html`, `statuts.html`, `mentions.html`), un style, un logo, l'hymne (`hymne.mp3`) et la liste publique des adhérent·e·s (`adherents.txt`). Aucun outil à installer.

## 1. Avant de publier (dans cet ordre)

1. **Attendre l'AG.** L'article 4 des statuts en ligne affiche encore l'ancienne adresse (Villeurbanne). Après l'AG, remplace le bloc entre `BLOC ART4` et `FIN BLOC ART4` dans `statuts.html` par la rédaction votée.
   Astuce : si l'article 4 dit seulement « Lyon (Rhône) » sans numéro de rue, il n'y a rien à masquer et plus jamais besoin de modifier les statuts pour un déménagement dans la ville.
2. **Mail de l'asso** : fait. `cercle-revolutionnaire-du-short@riseup.net` est l'adresse de contact et celle qui reçoit les bulletins d'adhésion. Pour la changer : chercher-remplacer dans les pages HTML.
3. **Activer le bulletin** : voir la partie 2.
4. **Contrôle final** : rien ne doit rester. Dans un terminal, dans le dossier : `grep -rn A_RENSEIGNER --include=*.html .` ne doit rien renvoyer.

## 2. Le bulletin d'adhésion (`adhesion.html`)

Le bulletin est une page du site. À l'envoi, le service gratuit **FormSubmit** (formsubmit.co, sans inscription) transmet son contenu par mail à l'adresse de l'asso, sous forme de tableau. Pas de compte, pas de date d'expiration.

- **Activation (une seule fois)** : une fois le site en ligne, remplir le bulletin soi-même. FormSubmit envoie alors un mail d'activation à l'adresse de l'asso : cliquer sur le lien. Les bulletins suivants arrivent directement.
- **Mail automatique à l'adhérent·e** : déjà réglé (champ caché `_autoresponse` dans `adhesion.html`). Il part avec chaque envoi, tant que la vérification anti-robot de FormSubmit reste active (elle l'est par défaut, ne pas la couper).
- **Retour** : après l'envoi, la personne arrive sur `merci.html`.
- **Anti-spam** : champ piège invisible `_honey` + vérification anti-robot de FormSubmit.
- **Adresse masquée** : le formulaire envoie vers l'alias FormSubmit `4f6712f6ba31ef5ccde731334b5d776e` (fourni dans le mail d'activation), qui renvoie vers la boîte riseup. Formulaire activé le 10/12/2026.
- **Registre** : chaque bulletin reçu est un mail. Créer un libellé « Adhésions » dans la boîte de l'asso, c'est le registre des membres.

## 3. Tenir la liste des adhérent·e·s (`adherents.txt`)

Le site lit ce fichier et fabrique tout seul la liste, le compteur et la mention des anonymes.

- Une personne par ligne, exactement le nom ou pseudo qu'elle a donné.
- Seulement si elle a **coché la case** « apparaître sur la liste » **et** que le CA a validé son adhésion. Sans pseudo donné : prénom + initiale du nom.
- Une ligne `+ 3` ajoute 3 membres comptés mais non nommés (ceux qui n'ont pas coché la case).
- Les lignes qui commencent par `#` sont des commentaires.

Pour ajouter quelqu'un : sur GitHub, ouvrir `adherents.txt`, cliquer sur le crayon, ajouter la ligne, « Commit changes ». Le site se met à jour en une à deux minutes.

**Ne jamais déposer de bulletins ou de liste de mails dans le dépôt** : le dépôt est public, historique compris. Un fichier déposé puis supprimé reste lisible dans l'historique.

## 4. Publier sur GitHub Pages

1. Créer l'organisation GitHub gratuite (github.com/organizations/new), au nom de l'asso.
2. Dans l'organisation : nouveau dépôt **public** nommé `NOM-DE-L-ORGA.github.io`.
3. Envoyer tous les fichiers de ce dossier à la racine du dépôt (bouton « Add file > Upload files » suffit).
4. Dépôt > Settings > Pages > Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
5. Après une minute, le site est en ligne sur `https://NOM-DE-L-ORGA.github.io`.

## 5. À savoir

- Les mentions légales sont sobres et **à faire relire** (hébergeur, durée de conservation).
- Le texte des statuts est repris des statuts signés, coquilles corrigées. Le double « Article 5 » (Durée et Membres) est dans l'original : à corriger en AG.
- L'épigraphe de la Reine des neiges n'est pas reprise sur le site.
- L'aperçu dans Claude ne peut pas envoyer le bulletin (les envois vers d'autres sites y sont bloqués) : on ne le teste que sur le vrai site.
- L'hymne démarre seul quand le navigateur l'autorise ; sinon au premier clic sur la page.

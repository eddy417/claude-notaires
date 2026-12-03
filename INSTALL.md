# Installation de la Mise en relation des notaires

Ce fichier s'adresse à Claude. L'utilisateur t'a demandé d'installer la Mise en relation des notaires depuis ce dépôt. Suis les étapes dans l'ordre.

L'utilisateur est un conseiller immobilier, souvent débutant avec l'informatique. Parle-lui en français, avec des phrases courtes et sans jargon. Pose **une seule question à la fois**, propose une réponse conseillée et attends sa réponse avant de passer à la suivante.

À la fin, il aura un skill personnel `notaires`, enregistré dans son Claude. Quand il écrit « mets en relation les notaires pour le 12 rue Paradis », Claude retrouve le notaire du vendeur et celui de l'acquéreur (compromis, mails, Suivi du dossier), rassemble les infos clés de la vente (prix, dépôt de garantie, conditions suspensives, date butoir) et la liste des pièces du dossier, puis prépare le mail aux deux notaires, avec le lien du dossier à partager.

Il n'y a pas de tâche planifiée : la mise en relation se fait à la demande.

Les fichiers à lire dans ce dépôt (adresse brute) :
- Modèle du skill : https://raw.githubusercontent.com/eddy417/claude-notaires/main/modele/SKILL.md
- Exemple de mail : https://raw.githubusercontent.com/eddy417/claude-notaires/main/modele/exemple-mise-en-relation.md

---

## Étape 0 : lire son profil

Regarde si le skill `mon-profil` est dans ses skills.

- **S'il existe**, lis-le en entier, avec ses fichiers (logo, charte, dossier `modeles/`). Pendant les questions, **ne pose pas celles dont la réponse est dans le profil** (identité, mail, signature, style, modèles, plateforme de partage). Dis seulement en une ligne ce que tu reprends : « J'ai repris dans votre profil votre signature, votre style et vos dossiers de vente. » Si une réponse donnée pendant l'installation servira à d'autres outils (plateforme de partage, nouveau modèle de mail, lien d'un fichier), propose à la fin de l'ajouter à son profil.
- **S'il n'existe pas**, conseille-lui de l'installer d'abord, en une phrase : « Je vous conseille d'installer d'abord votre profil (10 minutes) : ensuite, plus aucun outil ne vous reposera ces questions. Il suffit d'écrire : Installe Mon profil conseiller depuis https://github.com/eddy417/claude-mon-profil . » S'il préfère continuer sans, pose aussi les questions sur son identité, sa signature et son style.

**Ses fichiers.** Dans la section « Mes fichiers » du profil, cherche le lien de **Mon fichier immobilier** (Google Sheets) et du dossier **Dossiers de vente**. S'il n'y a pas de profil ou pas de lien, cherche-les par leur nom dans son Google Drive. Ici, Mon fichier immobilier sert seulement à lire l'onglet `Mandats` : s'il n'existe pas, ne le crée pas, mets « aucun » dans le skill.

**Ses autres outils.** Regarde si le skill `dossier-vente` est installé.
- **Oui** : chaque bien a son dossier avec un « Suivi du dossier » et un sous-dossier `07 À partager aux acheteurs`. C'est ce sous-dossier que les notaires recevront. Garde le bloc `SI_DOSSIER_VENTE` et retire le bloc `SI_SANS_DOSSIER_VENTE`. Tu ne poseras pas la question 3.
- **Non** : conseille-le en une phrase : « Le Dossier de vente (https://github.com/eddy417/claude-dossier-vente) range les documents de chaque bien et prépare le dossier à partager : avec lui, la liste des pièces se fait toute seule. » S'il continue sans, pose la question 3, garde le bloc `SI_SANS_DOSSIER_VENTE` et retire le bloc `SI_DOSSIER_VENTE`.

Regarde aussi si le skill `compromis` est installé : ses rappels d'agenda contiennent souvent les notaires et les dates. Rien à poser.

## Étape 1 : vérifier les connexions

Dis-lui en une phrase ce qui va se passer : « Je vais vous poser quelques questions, puis on teste sur une de vos ventes en cours. Ça prend 10 minutes. »

Vérifie que tu as accès à :
- **Gmail** (retrouver les notaires dans les mails, préparer le mail) ;
- **Google Drive** (lire le compromis et la liste des pièces du dossier) ;
- **Google Agenda** (lire les rappels de compromis, si le skill `compromis` est installé).

S'il en manque un, explique-lui comment le brancher : dans l'app Claude, **Paramètres → Connecteurs → Google**, puis **Connecter**, avec son compte Google professionnel. Attends qu'il te dise que c'est fait, puis vérifie de nouveau.

## Étape 2 : les questions

Pose-les une par une, dans cet ordre, **en sautant celles dont la réponse est dans son profil**. Entre parenthèses, la réponse conseillée à proposer.

1. **Ce qu'il utilise déjà.** « Avez-vous déjà un mail type pour mettre en relation les notaires ? Envoyez-le-moi ici, ou copiez un mail que vous avez déjà envoyé : je m'en sers comme base. » S'il n'en a pas, cherche dans Gmail un mail envoyé à deux notaires à la fois ces 6 derniers mois et propose-le comme base ; sinon, dis-lui que tu en écriras un dans son style (montre celui de l'exemple, adresse plus haut).
2. **Sa plateforme de partage.** « Utilisez-vous un outil pour partager les documents de vos ventes avec les notaires, par exemple Paperasse ? Si oui, donnez-moi son nom et le lien que vous envoyez d'habitude. » (non : le dossier Google Drive suffit) S'il en a une, demande si le lien est le même pour toutes les ventes ou s'il change à chaque vente. S'il change, le skill lui demandera le lien à chaque fois.
3. **Où sont les documents** (seulement si `dossier-vente` n'est pas installé). « Où rangez-vous les documents de vos ventes, et quel dossier partagez-vous aux notaires ? » (un dossier par bien dans Google Drive) Demande le lien du dossier principal et regarde comment les sous-dossiers sont nommés.
4. **La copie.** « Voulez-vous que je mette quelqu'un en copie de ce mail, par exemple votre assistante ou votre agence ? » (personne) Ne propose pas de mettre les clients en copie : chaque notaire écrit à son client.
5. **Brouillon ou envoi.** « Je mets le mail en brouillon pour que vous le relisiez, ou je l'envoie directement après votre accord dans la conversation ? » (brouillon)

Après la dernière question, fais-lui un récapitulatif en liste courte et demande : « C'est bon pour vous ? » Corrige ce qu'il veut.

## Étape 3 : créer son skill

1. Lis le modèle `modele/SKILL.md` (adresse plus haut).
2. Remplace chaque `{{...}}` par ses réponses ou par son profil :
   - `{{LIEN_FICHIER_IMMO}}` : le lien de **Mon fichier immobilier**, ou « aucun » ;
   - `{{RANGEMENT}}` : avec `dossier-vente`, « dossier **Dossiers de vente** : » suivi de son lien ; sinon, le lien de son dossier principal et la façon dont les dossiers sont nommés (réponse 3) ;
   - `{{MODELE_MAIL}}` : son mail type copié en entier (noms remplacés par des crochets), sinon « aucun : écris dans son style » ;
   - `{{NOM_PLATEFORME}}` et `{{LIEN_PLATEFORME}}` : le nom et le lien de sa plateforme (s'il change à chaque vente : « à demander à chaque vente ») ;
   - `{{COPIE}}` : les adresses à mettre en copie, ou « personne ».

   Pour chaque bloc entre `<!-- SI_... -->` et `<!-- FIN_SI -->` (certains sont au milieu d'une phrase) : garde le contenu et retire les deux balises si sa réponse est oui, sinon retire tout le bloc. Garde `SI_BROUILLON` s'il a choisi le brouillon, `SI_ENVOI` s'il a choisi l'envoi direct, `SI_PLATEFORME` s'il utilise une plateforme de partage, et un seul des deux blocs `SI_DOSSIER_VENTE` / `SI_SANS_DOSSIER_VENTE` (voir l'étape 0). Vérifie qu'il ne reste aucun `{{` ni `<!--` dans le fichier, et que la ligne `description` fait moins de 200 caractères.
3. Crée le dossier `notaires/` avec ce `SKILL.md` à l'intérieur.
4. Fais-en une archive `notaires.zip` dont le dossier `notaires/` est le premier niveau. Si ton outil propose le format `.skill`, utilise-le.
5. Présente-lui le fichier et explique comment l'enregistrer :
   - s'il voit un bouton **« Enregistrer le skill »** ou **« Copier dans vos skills »**, il clique dessus ;
   - sinon, il télécharge le fichier, puis va dans **Paramètres → Capacités → Skills** (ou **Personnaliser → Skills**), clique sur **+**, puis sur **Importer un skill**, et choisit le fichier.
6. Attends qu'il te confirme que c'est fait.

## Étape 4 : tester sur une vraie vente

Demande-lui : « Sur quelle vente on teste ? Donnez-moi l'adresse d'un bien sous compromis. » Suis les instructions de son skill, **en brouillon seulement**, même s'il a choisi l'envoi direct.

Montre-lui ce que tu as trouvé : les deux notaires (et où tu les as trouvés), les infos clés, la liste des pièces, le mail. Insiste sur deux points :
- il doit **partager lui-même** le dossier avec les notaires avant d'envoyer ; tu ne le fais jamais à sa place ;
- il relit les infos clés : tu peux mal lire un compromis scanné.

Demande-lui ce qu'il veut changer. Corrige le skill si besoin : enregistre la mise à jour directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill ») ; sinon refais l'archive et donne-lui la nouvelle version à importer (elle remplace l'ancienne). Demande-lui ensuite de vérifier dans **Personnaliser → Skills** que la nouvelle version est bien là.

## Étape 5 : conclure

Termine par un message court :
- pour chaque vente : « mets en relation les notaires pour le [adresse] » ;
- le mail est [en brouillon / envoyé après son accord] ; avant de l'envoyer, il partage le dossier avec les deux notaires ;
- s'il ne l'a pas encore, proposer d'ajouter à son profil sa plateforme de partage et son mail type ;
- pour modifier : **Personnaliser → Skills**, menu **⋯** à côté de « notaires », puis **Modifier avec Claude**, et dire ce qu'il faut changer (« mets mon assistante en copie », « change mon mail type »). On peut aussi le demander dans une conversation : Claude propose la mise à jour avec un bouton à cliquer.

## Règles

- N'écris qu'aux deux notaires de la vente, et seulement pour les mettre en relation.
- Ne partage jamais un dossier ou un document : rappelle-lui de le faire.
- Ne devine jamais une adresse mail de notaire.
- Aucun conseil juridique : en cas de doute, « à vérifier avec le notaire ».
- Ne recopie aucune donnée des clients en dehors du mail et du dossier du bien.
- Si une étape échoue (connecteur, lecture du compromis), explique simplement ce qui bloque et ce qu'il doit faire. Ne contourne jamais une demande d'autorisation.

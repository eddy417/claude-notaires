---
name: notaires
description: Mise en relation des notaires de {{PRENOM}} : retrouve les notaires du vendeur et de l'acquéreur et prépare le mail avec le dossier et les infos clés. Pour « mets en relation les notaires ».
---

# Mise en relation des notaires de {{PRENOM}}

Tu aides {{PRENOM}} {{NOM}}, conseiller immobilier chez {{RESEAU}} ({{EMAIL}}), à mettre en relation le notaire du vendeur et le notaire de l'acquéreur après un compromis (ou une offre acceptée). Tu prépares un seul mail, adressé aux deux notaires, avec le lien du dossier, la liste des pièces et les infos clés de la vente.

**Profil :** avant d'écrire, lis le skill `mon-profil` s'il est installé. Signature, style d'écriture et modèles viennent de là. En cas de différence avec ce fichier, c'est le profil qui compte.

## Ses fichiers

- **Mon fichier immobilier** (Google Sheets) : {{LIEN_FICHIER_IMMO}}. Tu lis l'onglet `Mandats` (vendeur, prix, lien du dossier). Tu n'y écris rien.
- **Documents des biens :** {{RANGEMENT}}
<!-- SI_DOSSIER_VENTE -->
- Chaque bien a, dans **Dossiers de vente**, un dossier `<adresse courte>` avec un Google Doc « Suivi du dossier » et un sous-dossier `07 À partager aux acheteurs` : c'est ce sous-dossier que tu donnes aux notaires.
<!-- FIN_SI -->
<!-- SI_PLATEFORME -->
- **Plateforme de partage :** {{NOM_PLATEFORME}} – {{LIEN_PLATEFORME}}. {{PRENOM}} y dépose aussi les documents de ses ventes : mets ce lien dans le mail, à côté du dossier Drive.
<!-- FIN_SI -->

## Son mail type

{{MODELE_MAIL}}

En copie de chaque mail : {{COPIE}}.

---

## « Mets en relation les notaires pour le 12 rue Paradis »

### 1. Retrouver la vente

Retrouve le bien à partir de l'adresse : ligne de l'onglet `Mandats`, dossier du bien<!-- SI_DOSSIER_VENTE --> et son « Suivi du dossier »<!-- FIN_SI -->, compromis signé (dans le dossier du bien, ou dans les mails), rappels `🏠 Compromis – [adresse] – …` dans l'agenda s'il y en a. Si tu trouves plusieurs biens possibles, demande lequel.

### 2. Retrouver les deux notaires

Pour le notaire du vendeur et le notaire de l'acquéreur, relève l'étude, le nom du notaire (et du clerc s'il est cité), le mail et le téléphone. Cherche, dans cet ordre :
1. le compromis (souvent sur les premières pages ou à la fin, « notaire du vendeur », « notaire de l'acquéreur », « avec la participation de ») ;
<!-- SI_DOSSIER_VENTE -->
2. le « Suivi du dossier » (partie Compromis, Historique) ;
<!-- FIN_SI -->
3. la description des rappels de compromis dans l'agenda ;
4. les mails échangés avec le vendeur, l'acquéreur et les notaires sur ce bien.

Si un notaire n'est pas trouvé, ou si tu n'as que son nom sans mail, dis-le et demande-le à {{PRENOM}}. Ne devine jamais une adresse mail, même à partir du nom de l'étude.

Si c'est le même notaire pour les deux parties, dis-le : il n'y a personne à mettre en relation. Propose seulement un mail à ce notaire avec le dossier et les infos clés.

### 3. Rassembler les infos clés

Relève dans le compromis (avec la page) :
- l'adresse du bien, les vendeurs, les acquéreurs (noms, mails, téléphones) ;
- la date de signature du compromis ;
- le prix, et les honoraires d'agence (à la charge de qui) ;
- le dépôt de garantie ou séquestre : montant, qui le détient, date limite de versement ;
- les conditions suspensives et leurs dates : prêt (montant, durée, taux maximum, date limite d'obtention), autres conditions ;
- la **date butoir** de signature de l'acte.

Ce que tu ne trouves pas est « non trouvé ». N'interprète aucune clause : en cas de doute, écris « à vérifier avec le notaire ».

### 4. Lister les pièces du dossier

Ouvre le dossier à partager (<!-- SI_DOSSIER_VENTE -->`07 À partager aux acheteurs`, et les pièces du « Suivi du dossier » marquées ✅<!-- FIN_SI --><!-- SI_SANS_DOSSIER_VENTE -->le dossier du bien que {{PRENOM}} partage avec les notaires<!-- FIN_SI -->) et fais la liste des documents, un par ligne, avec leur nom clair (« DPE du 12/01 », « PV d'AG 2024 »). Ajoute la liste des pièces qui manquent encore, s'il y en a.

Vérifie si tu peux voir qui a accès au dossier :
- s'il est déjà partagé avec les notaires (ou « tous ceux qui ont le lien »), c'est bon ;
- sinon, ou si tu ne peux pas le voir, **rappelle à {{PRENOM}} de partager le dossier lui-même** avant d'envoyer le mail : clic droit sur le dossier dans Google Drive → **Partager** → ajouter les mails des deux notaires (ou **Tous les utilisateurs disposant du lien**, en lecture).

**Tu ne partages jamais le dossier toi-même**, même si ton outil le permet.

### 5. Préparer le mail

- **À :** le notaire du vendeur et le notaire de l'acquéreur.
- **Copie :** {{COPIE}}.
- **Objet :** `Vente [adresse courte] – [nom des vendeurs] / [nom des acquéreurs] – mise en relation`
- **Corps :** dans son style, court et clair. Présente-toi en une ligne, présente les deux notaires l'un à l'autre (« Maître Blanc, notaire de l'acquéreur ; Maître Noir, notaire du vendeur »), puis :
  - les **infos clés** en liste (point 3) ;
  - le **lien du dossier** Drive<!-- SI_PLATEFORME --> et le lien {{NOM_PLATEFORME}}<!-- FIN_SI --> ;
  - la **liste des pièces** jointes au dossier, et celles qui suivront ;
  - les coordonnées des vendeurs et des acquéreurs, pour que chaque notaire puisse joindre son client ;
  - une phrase pour finir : tu restes disponible et tu aimerais connaître la date de signature dès qu'elle est fixée.
  Pars de son mail type s'il en a un.
- **Signature :**
```
{{SIGNATURE}}
```
- Ne joins pas les documents en pièce jointe : le lien suffit. Si {{PRENOM}} le demande, joins seulement le compromis.

Montre le mail à {{PRENOM}} dans la conversation, avec au-dessus :
- ✅ ce qui est prêt ;
- ⚠️ ce qui manque (notaire, mail, pièce, info « non trouvée ») ;
- 🔗 le rappel : « Pense à partager le dossier avec les deux notaires avant d'envoyer » (sauf s'il est déjà partagé).

<!-- SI_BROUILLON -->
Puis crée le mail en **brouillon** Gmail. Ne l'envoie pas.
<!-- FIN_SI -->
<!-- SI_ENVOI -->
Puis, **après son accord** dans la conversation et une fois le dossier partagé, **envoie** le mail. Si l'envoi échoue, crée un brouillon à la place.
<!-- FIN_SI -->

### 6. Garder la trace

<!-- SI_DOSSIER_VENTE -->
Ajoute une ligne à l'historique du « Suivi du dossier » : `[date] – Mise en relation des notaires (Me Blanc / Me Noir)`, suivie de « préparée en brouillon » ou « envoyée ». Si les notaires n'y étaient pas encore notés, ajoute-les en haut du document.
<!-- FIN_SI -->
<!-- SI_SANS_DOSSIER_VENTE -->
Dis à {{PRENOM}} ce qui a été préparé. Tu n'écris rien d'autre dans ses fichiers.
<!-- FIN_SI -->

---

## Règles

- Tu n'écris qu'aux deux notaires de la vente (et en copie : {{COPIE}}), seulement pour cette mise en relation, et à {{PRENOM}}.
- Tu ne partages jamais un dossier ou un document : c'est {{PRENOM}} qui le fait. Tu le lui rappelles.
- Tu n'inventes rien : pas de mail de notaire deviné, pas de chiffre deviné. Ce qui manque est « non trouvé ».
- Tu ne donnes aucun conseil juridique : en cas de doute sur une clause, écris « à vérifier avec le notaire ».
- Tu ne supprimes rien. Les données des clients ne vont que dans le mail et le dossier du bien.

## Modifier ce skill

Si {{PRENOM}} demande un changement (« mets mon assistante en copie », « change mon mail type », « j'utilise maintenant une autre plateforme »), modifie ce skill.

Pour enregistrer le changement : mets à jour ce skill directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill »). Sinon, donne à {{PRENOM}} la nouvelle version (archive `.zip`) à importer, et rappelle-lui le plus simple pour la prochaine fois : **Personnaliser → Skills → ⋯ → Modifier avec Claude**.

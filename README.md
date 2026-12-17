# Comptagnon

<img src="261211_comptagnon_icone.png" width="96" alt="Icône Comptagnon : un billet en euros sur un dégradé rose-orange">

Comptagnon est une application web d'analyse de budget personnel, en un seul fichier `index.html`. Elle lit les relevés PDF du compte courant Belfius directement dans le navigateur.

## Utilisation

1. Ouvre la page (GitHub Pages ou le fichier `index.html` en local).
2. Importe tes relevés PDF Belfius, comptes courants et épargne, tous en même temps et dans n'importe quel ordre (bouton ou glisser-déposer n'importe où). Chaque fichier est expliqué dans un rapport d'import : compte reconnu, période, opérations ajoutées, doublons ignorés. Chaque relevé est contrôlé (solde de départ + opérations = solde final), et l'appli signale les relevés manquants entre deux mois. Un relevé peut être supprimé puis réimporté.
3. Fais l'exercice de tri : chaque carte est une dépense.
   - Glisse-la (ou utilise les flèches du clavier) pour dire s'il s'agit d'un besoin, d'une envie, d'une dépense ponctuelle ou annuelle.
   - Indique ensuite ton objectif : garder, réduire d'un quart, réduire de moitié ou arrêter.
4. Explore les onglets :
   - **Vue d'ensemble** : dépenses par mois et constats principaux.
   - **Épargne** : versements et retraits du compte épargne, mois par mois. Tout retrait compte comme un mauvais point.
   - **Catégories** : graphique en anneau et quatre modèles de répartition (50/30/20, Épargne d'abord, Ambitieux, Ménage belge moyen), applicables à tes budgets.
   - **Habitudes** : commerçants récurrents, heures et jours d'achat, lieux.
   - **Le monde** : tes proportions de dépenses comparées à l'Enquête sur le budget des ménages 2024 de Statbel (Belgique et Bruxelles), avec un niveau de fiabilité pour chaque comparaison et une note de méthode.
   - **Budgets & objectifs** : budgets par catégorie, objectifs d'épargne et projection sur 24 mois.
   - **Personnes** : chaque personne à qui tu as fait un virement ou qui t'en a fait un, regroupée par groupes (Coloc, Parents, club…). Un groupe peut être lié à une catégorie ; « Parents » lié à Revenus compte leurs virements comme de l'argent qui rentre. La section **Dépenses partagées** propose tes grosses dépenses de loisirs et de sorties et te laisse y lier les remboursements reçus (avec suggestions) : seule ta vraie part reste dans tes budgets.
   - **Groupes** : une pile de cartes (une carte par dépense) entourée de zones, une par groupe. Glisse la carte du dessus sur une zone, à la souris ou au doigt, ou touche simplement la zone ; « Passer » remet la carte sous la pile, « Nouveau groupe » en crée un. Raccourcis : chiffres 1 à 9, P, Ctrl+Z. Chaque groupe devient une catégorie à part entière, avec son budget, sa part dans les graphiques et ses moyennes.
   - **Transactions** : recherche, changement de catégorie (mémorisé par commerçant), type courante, ponctuelle ou annuelle.
   - **Analyse personnelle** : copie un prompt chiffré et anonymisé vers Claude, puis colle sa réponse dans l'app.

L'outil distingue l'épargne **théorique** (ce qu'il devrait te rester) de l'épargne **réelle** (versé sur le compte épargne moins ce que tu y as repris). Il prévoit aussi une **réserve mensuelle** pour les dépenses exceptionnelles et annuelles, et signale quand il y a moins de 3 mois de données.

**Plusieurs comptes** : importe les relevés de tous tes comptes Belfius, courants et épargne. Chaque compte est reconnu (nom, type, 4 derniers chiffres de l'IBAN) et modifiable dans **Paramètres → Mes comptes** ; tu peux aussi déclarer un compte sans relevé. Les virements entre tes comptes ne comptent ni comme dépenses ni comme revenus, les intérêts et les paiements faits directement depuis l'épargne sont pris en compte dans l'onglet Épargne.

Un bandeau signale, compte par compte, quand le relevé du mois suivant devrait être disponible.

## Vie privée

- Aucune donnée n'est incluse dans le fichier.
- Les PDF sont lus localement grâce à [PDF.js](https://mozilla.github.io/pdf.js/), chargé depuis cdnjs.
- Rien n'est envoyé à un serveur. Tes imports et réglages sont gardés dans le `localStorage` du navigateur, propres à chaque appareil.
- Pour passer d'un appareil à l'autre : **Paramètres → Sauvegarde** (copier puis restaurer).
- Le prompt de l'analyse personnelle ne contient ni IBAN, ni noms de personnes, ni libellés bruts.

## Mise en ligne sur GitHub Pages

1. Crée un dépôt et ajoute `index.html`.
2. Va dans **Settings → Pages**, puis choisis **Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. La page est servie à `https://<ton-compte>.github.io/<dépôt>/`.

## Limites

- Seuls les relevés Belfius « Compte courant » au format PDF sont reconnus.
- Les catégories sont devinées par mots-clés et se corrigent dans l'onglet Transactions.
- Un versement entrant de 800 € ou plus, ou dont la communication parle de salaire ou d'allocation, est considéré comme un revenu. Pour un revenu versé par une personne, crée un groupe lié à « Revenus » dans l'onglet Personnes.
- Les moyennes belges viennent de Statbel (2024). Les sources sont listées dans l'onglet « Le monde ».

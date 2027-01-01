# Telegram Bot de déclaration · Guide d’utilisation

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · **Français** · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Gérer les limites de reporting, le personnel et les commandes par groupe. Prévisualisez et publiez des rapports, obtenez la confirmation du client et suivez l'achèvement ou l'annulation par les deux parties. Les limites sont des enregistrements comptables seulement. Aucun fonds n'est détenu ou transféré.

[Page du produit](https://krgbot.com/intl/fr/bots/filing?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=filing_fr) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Tous les bots](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/fr.md)

## Fonctionnalités

- Définissez le numéro de groupe, la devise, la méthode de règlement, la limite et le statut d'activation. Vérifiez les montants utilisés et disponibles.
- Gérer les membres du groupe, les administrateurs Telegram et les autorisations de reporting par groupe.
- Entrez le client UID, le montant, l'expiration, le représentant du groupe, le projet et les règles supplémentaires. Prévisualisez avant de publier.
- Suivez la confirmation du client, l'achèvement ou l'annulation par les deux parties, le refus d'annuler et les examens mutuels en fonction du statut de la commande.
- Affichez les détails, filtrez par statut, examinez les statistiques et exportez les enregistrements. L’archivage préserve l’histoire. Vérifiez l'aperçu avant de supprimer.
- Ne jamais abaisser la limite en dessous de la quantité utilisée. Vérifiez les rapports ouverts et rapprochez l'utilisation avant de réinitialiser.

## Guide d’utilisation

### 1. Opérations quotidiennes

Créez une instance de déclarations via le bot principal et connectez-vous avec sa clé. Gérez fonctionnement, Token et clés dans le centre personnel du bot principal ; connexions distinctes. Ajoutez le bot comme administrateur, envoyez « 公群报备 », sélectionnez le groupe, vérifiez les droits et enregistrez ; saisissez son ID si absent. Vérifiez numéro, devise, règlement, activation et capacité. Autorisez personnel et administrateurs Telegram par groupe. La lecture seule interdit publication et configuration ; chacun respecte son périmètre.

### 2. Messages et paramètres

UID client obligatoire, nom d’utilisateur facultatif. Indiquez montant, échéance ou durée, partie du groupe, projet et règles complémentaires, par exemple livraison et réception du design. Vérifiez groupe, client, devise, montant et durée avant publication. Publier ne vaut pas confirmation du client. Suivez sa confirmation puis la clôture ou annulation des deux parties dans les détails. Clôture, annulation, refus et avis mutuels dépendent de l’état et de l’identité ; une action unilatérale ne termine pas le processus.

### 3. Vérification et permissions

La capacité mesure l’usage sans garde de fonds, garantie ni transfert. Elle ne peut passer sous l’usage ; historique conservé. Filtrez groupe et état, consultez détails et statistiques, exportez. L’archivage conserve commandes et statistiques de montant. Réinitialisation sûre : listez et traitez chaque déclaration ouverte, revérifiez usage nul et calcul cohérent, puis aperçu et confirmation. Aucune annulation massive ni effacement d’usage en cours. La suppression retire des recherches courantes, statistiques et exports, annule les déclarations ouvertes et libère la capacité. Audit et sauvegardes restent ; anciennes actions de messages expirent. Vérifiez l’aperçu ; supprimer un groupe vide diffère de l’archivage de commande.

## Questions fréquentes

### Puis-je me connecter avec la clé du bot tout-en-un ?

Utilisez la clé de gestion propre au bot de reporting sur la page de connexion dédiée aux reportings.

### Comment connecter un groupe ?

Ajoutez ce bot en tant qu'administrateur de groupe et ouvrez les rapports de groupe publics dans le groupe. Choisissez le groupe dans les paramètres, vérifiez les autorisations et enregistrez. Entrez le groupe ID si le groupe est manquant.

### Un nom d'utilisateur client peut-il remplacer le UID ?

Non. Le client UID est requis et le nom d'utilisateur est facultatif. Vérifiez l'identité, le montant, la devise et l'expiration avant de publier.

### Comment puis-je compléter ou annuler un rapport ?

Demande de complétion ou d'annulation dans les détails de la commande. Vérifiez les confirmations des deux parties en fonction du statut de la commande et des autorisations. Le démarrage du processus ne confirme pas l'accord.

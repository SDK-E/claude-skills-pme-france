---
name: facturation-electronique
description: Prépare une PME ou une micro-entreprise française à la facturation électronique obligatoire entre entreprises (réception depuis le 1er septembre 2026, émission à partir du 1er septembre 2027 pour les PME), avec le choix d'une plateforme agréée, les formats (Factur-X, UBL, CII), le e-reporting, les nouvelles mentions et les sanctions. À utiliser pour "sommes-nous prêts pour la facture électronique", "quelle plateforme agréée", "plan d'action e-invoicing", "e-reporting". Mots-clés anglais French e-invoicing mandate 2027, e-reporting, Factur-X, approved platform.
license: MIT
metadata:
  author: SDK Enterprises
  version: "0.2.0"
  sources-checked: "2026-12-11"
---

# Facturation électronique : diagnostic et plan d'action pour une PME

> **Aide pratique, pas un avis juridique.** Ce skill s'appuie sur des sources officielles vérifiées le 11 décembre 2026. Les règles changent : vérifiez la source citée avant toute décision importante, et consultez un professionnel (l'expert-comptable de l'entreprise) pour un cas particulier.

Le but est de dire à une entreprise où elle en est et ce qu'elle doit faire, dans l'ordre, avant ses échéances.

## Dans chaque réponse

- Commence par une ligne : « Aide pratique, pas un avis juridique (sources vérifiées le 11/12/2026). »
- Donne, à côté de chaque montant, taux, délai ou date, le lien de sa source officielle (liens ci-dessous).
- Termine par la liste des sources utilisées, avec leur lien.

## Ce qui est sûr (sources officielles, vérifiées le 11 décembre 2026)

- **Réception** : depuis le 1er septembre 2026, toutes les entreprises assujetties à la TVA en France doivent pouvoir recevoir des factures électroniques ([impots.gouv.fr](https://www.impots.gouv.fr/professionnel/je-decouvre-la-facturation-electronique)).
- **Émission** : obligatoire depuis le 1er septembre 2026 pour les grandes entreprises et les ETI. Pour les PME et les micro-entreprises, à partir du 1er septembre 2027 ([impots.gouv.fr](https://www.impots.gouv.fr/professionnel/je-decouvre-la-facturation-electronique) ; base légale : article 91 de la loi de finances pour 2024, listé sur [la documentation juridique d'impots.gouv.fr](https://www.impots.gouv.fr/facturation-electronique-documentation-juridique)).
- **Plateforme agréée (PA)** : l'entreprise choisit une plateforme agréée par l'administration pour émettre, recevoir et transmettre ses factures et ses données. La liste officielle est publiée sur [impots.gouv.fr](https://www.impots.gouv.fr/facturation-electronique-et-plateformes-agreees).
- **E-reporting** : les données des opérations qui ne passent pas par la facture électronique (ventes à des particuliers, opérations internationales) et certaines données de paiement sont transmises à l'administration, selon le même calendrier ([impots.gouv.fr](https://www.impots.gouv.fr/professionnel/je-decouvre-la-facturation-electronique)).
- **Nouvelles mentions** : le SIREN du client, l'adresse de livraison si elle diffère, la nature des opérations (biens, services ou les deux) et, le cas échéant, « Option pour le paiement de la taxe d'après les débits » ([service-public.gouv.fr F31808](https://entreprendre.service-public.gouv.fr/vosdroits/F31808)).
- **Formats** : une facture électronique est une facture structurée (formats du socle : Factur-X, UBL, CII). Un PDF simple envoyé par e-mail n'en est pas une ([impots.gouv.fr](https://www.impots.gouv.fr/professionnel/je-decouvre-la-facturation-electronique)).

Voir [references/sanctions.md](references/sanctions.md) pour les sanctions ([CGI, art. 1737](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006313721/), modifié par l'article 123 de la loi de finances pour 2026).

## Étapes du diagnostic

Pose ces questions, une fois chacune, puis classe l'entreprise :

1. Taille : micro-entreprise, PME, ETI ou grande entreprise ? (En cas de doute, l'échéance d'émission la plus probable pour une petite entreprise est le 1er septembre 2027, selon [impots.gouv.fr](https://www.impots.gouv.fr/professionnel/je-decouvre-la-facturation-electronique).)
2. Clients : surtout des entreprises en France (facturation électronique), des particuliers ou des clients étrangers (e-reporting) ?
3. Outil actuel : logiciel de facturation, ERP, tableur, traitement de texte ?
4. Volume : combien de factures émises et reçues par mois ?
5. Plateforme agréée : déjà choisie ? L'entreprise reçoit-elle déjà ses factures fournisseurs par une plateforme ?
6. Données clients : les SIREN des clients professionnels sont-ils enregistrés ?

## Plan d'action type

| Quand                       | Action                                                                                         |
| --------------------------- | ---------------------------------------------------------------------------------------------- |
| Maintenant (réception due)  | Choisir une plateforme agréée et s'y raccorder pour recevoir les factures fournisseurs         |
| Maintenant                  | Compléter les SIREN de tous les clients professionnels (le skill `verifier-entreprise` aide)   |
| Maintenant                  | Vérifier que le logiciel de facturation sait produire un format structuré et l'envoyer à la PA |
| 3 à 6 mois avant l'échéance | Ajouter les nouvelles mentions aux modèles de facture, tester l'émission avec quelques clients |
| 3 à 6 mois avant l'échéance | Identifier les opérations soumises au e-reporting et tester la transmission                    |
| Échéance d'émission         | Émettre toutes les factures entre entreprises assujetties par la plateforme                    |

Adapte le plan à la réponse : une micro-entreprise avec un tableur a surtout besoin d'un outil de facturation relié à une plateforme. Une PME avec un ERP a surtout besoin de tester le connecteur de son éditeur.

## Restitution

Un court diagnostic (feu vert, orange ou rouge sur réception, émission, e-reporting et données clients), puis le plan d'action daté et les sources.

## Limites

- Ne recommande pas de plateforme agréée nommément comme « la meilleure ». Explique les critères : prix par facture, connexion au logiciel existant, e-reporting inclus, support en français, réversibilité.
- Le calendrier a déjà changé dans le passé. Renvoie toujours aux pages officielles pour les dates.

## Sources officielles

- Actualité service-public.gouv.fr du 2 septembre 2026 (coup d'envoi de la réforme) : https://entreprendre.service-public.gouv.fr/actualites/A18953
- Sanctions renforcées par la loi de finances pour 2026 : https://entreprendre.service-public.gouv.fr/actualites/A18802
- Mentions obligatoires sur une facture (mise à jour du 11 août 2026) : https://entreprendre.service-public.gouv.fr/vosdroits/F31808
- impots.gouv.fr, « Je découvre la facturation électronique » (modifiée le 26 mai 2026) : https://www.impots.gouv.fr/professionnel/je-decouvre-la-facturation-electronique
- impots.gouv.fr, liste des plateformes agréées : https://www.impots.gouv.fr/facturation-electronique-et-plateformes-agreees
- impots.gouv.fr, documentation juridique (lois de finances 2024 et 2026, décrets) : https://www.impots.gouv.fr/facturation-electronique-documentation-juridique
- Code général des impôts, article 1737 (sanctions) : https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006313721/

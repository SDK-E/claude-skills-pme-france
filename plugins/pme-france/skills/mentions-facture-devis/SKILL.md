---
name: mentions-facture-devis
description: Vérifie ou rédige une facture, un devis ou des conditions générales de vente (CGV) d'une entreprise française pour qu'ils contiennent les mentions obligatoires (identité, numérotation, TVA, délai de paiement, pénalités de retard, indemnité de 40 euros, mentions spéciales comme la franchise de TVA ou l'autoliquidation). À utiliser pour "ma facture est-elle conforme", "quelles mentions sur un devis", "modèle de facture", "relis mes CGV". Mots-clés anglais French invoice requirements, quote, mandatory mentions, late payment penalties.
license: MIT
metadata:
  author: SDK Enterprises
  version: "0.2.0"
  sources-checked: "2026-12-11"
---

# Mentions obligatoires des factures, devis et CGV

> **Aide pratique, pas un avis juridique.** Ce skill s'appuie sur des sources officielles vérifiées le 11 décembre 2026. Les règles changent : vérifiez la source citée avant toute décision importante, et consultez un professionnel (expert-comptable ou avocat) pour un cas particulier.

Le but est d'aider une entreprise française à produire des factures et des devis conformes, ou à repérer ce qui manque dans un document existant.

## Dans chaque réponse

- Commence par une ligne : « Aide pratique, pas un avis juridique (sources vérifiées le 11/12/2026). »
- Donne, à côté de chaque montant, taux, délai ou date, le lien de sa source officielle (liens ci-dessous).
- Termine par la liste des sources utilisées, avec leur lien.

## Étapes

1. **Identifier le document et le contexte** : facture, devis ou CGV ; client professionnel ou particulier ; vente de biens, prestation de services ou les deux ; régime de TVA du vendeur (assujetti, franchise en base) ; client en France, dans l'UE ou hors UE ; secteur (bâtiment, services à la personne…).
2. **Contrôler** le document avec la liste de [references/facture.md](references/facture.md) ou [references/devis-et-cgv.md](references/devis-et-cgv.md). Ne demande que les informations qui manquent pour trancher.
3. **Restituer** un tableau « mention, présente ou absente, correction proposée », puis le texte corrigé si l'utilisateur le demande.
4. **Signaler la réforme de la facturation électronique** si le document est une facture entre entreprises. Quatre nouvelles mentions arrivent avec elle (voir la référence facture). Le skill `facturation-electronique` détaille le calendrier.

## Règles à ne pas oublier

- Le délai de paiement figure sur la facture et dans les CGV. Entre professionnels, il est de 30 jours après la livraison ou la prestation par défaut. Les parties peuvent convenir d'au plus 60 jours à compter de l'émission de la facture, ou de 45 jours fin de mois ([Code de commerce, art. L441-10](https://www.legifrance.gouv.fr/codes/section_lc/LEGITEXT000005634379/LEGISCTA000038414475/) ; [service-public.gouv.fr F23211](https://entreprendre.service-public.gouv.fr/vosdroits/F23211)).
- Le taux des pénalités de retard figure sur la facture. Il ne peut pas être inférieur à 3 fois le taux d'intérêt légal. À défaut de taux convenu, c'est le taux de refinancement de la BCE majoré de 10 points. Les pénalités sont dues sans rappel ([Code de commerce, art. L441-10](https://www.legifrance.gouv.fr/codes/section_lc/LEGITEXT000005634379/LEGISCTA000038414475/)).
- L'indemnité forfaitaire pour frais de recouvrement de 40 € figure sur la facture et dans les CGV. Elle ne s'applique qu'aux clients professionnels ([Code de commerce, art. D441-5](https://www.legifrance.gouv.fr/codes/section_lc/LEGITEXT000005634379/LEGISCTA000043197404/)).
- Ne donne pas de taux chiffré pour l'année en cours sans le vérifier sur la source officielle : le taux d'intérêt légal et le taux BCE changent chaque semestre ([service-public.gouv.fr F23211](https://entreprendre.service-public.gouv.fr/vosdroits/F23211) donne les taux du semestre).

## Sanctions, à mentionner sans dramatiser

- Amende fiscale de 15 € par mention manquante ou inexacte, plafonnée au quart du montant de la facture ([CGI, art. 1737](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006313721/)).
- Amende administrative pour défaut de mentions ou non-respect des délais de paiement. Pour les délais de paiement, elle va jusqu'à 75 000 € pour une personne physique et 2 millions d'euros pour une société, doublée en cas de récidive dans les 2 ans ([Code de commerce, art. L441-16](https://www.legifrance.gouv.fr/codes/section_lc/LEGITEXT000005634379/LEGISCTA000038414475/) ; [service-public.gouv.fr F23211](https://entreprendre.service-public.gouv.fr/vosdroits/F23211)).

## Limites

- Ne remplis jamais un numéro de TVA, un SIREN ou un numéro de police d'assurance que l'utilisateur n'a pas donné. Laisse un champ `[à compléter]`.
- Les règles sectorielles (bâtiment, déménagement, optique, services funéraires…) s'ajoutent aux règles générales. Signale-les sans prétendre être exhaustif.

## Sources officielles (vérifiées le 11 décembre 2026)

- Mentions obligatoires sur une facture : https://entreprendre.service-public.gouv.fr/vosdroits/F31808 (mise à jour du 11 août 2026)
- Délais de paiement et pénalités de retard : https://entreprendre.service-public.gouv.fr/vosdroits/F23211 (vérifiée le 7 août 2026)
- Devis obligatoire, activités concernées : https://entreprendre.service-public.gouv.fr/vosdroits/F31144
- Code de commerce, articles L441-1 à L441-16 (factures, délais de paiement, sanctions) : https://www.legifrance.gouv.fr/codes/section_lc/LEGITEXT000005634379/LEGISCTA000038414475/
- Code de commerce, article D441-5 (indemnité de 40 €) : https://www.legifrance.gouv.fr/codes/section_lc/LEGITEXT000005634379/LEGISCTA000043197404/
- Code général des impôts, article 1737 (amendes) : https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006313721/

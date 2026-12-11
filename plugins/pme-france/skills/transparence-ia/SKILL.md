---
name: transparence-ia
description: Aide une entreprise française à respecter les obligations de transparence de l'article 50 du règlement européen sur l'IA (AI Act), en vigueur depuis le 2 août 2026, en rédigeant les mentions à afficher pour un chatbot ou un assistant IA, pour des contenus générés par IA (textes, images, vidéos, voix) et pour les hypertrucages. À utiliser pour "mention IA sur notre chatbot", "faut-il signaler qu'un texte est généré par IA", "AI Act article 50", "mention contenu généré". Mots-clés anglais EU AI Act Article 50 transparency, AI disclosure, chatbot notice, deepfake label.
license: MIT
metadata:
  author: SDK Enterprises
  version: "0.2.0"
  sources-checked: "2026-12-11"
---

# Transparence IA (AI Act, article 50)

> **Aide pratique, pas un avis juridique.** Ce skill s'appuie sur des sources officielles vérifiées le 11 décembre 2026. Les règles changent : vérifiez la source citée avant toute décision importante, et consultez un professionnel (juriste spécialisé, surtout pour un système à haut risque) pour un cas particulier.

Le but est de dire à l'entreprise quelles obligations de transparence s'appliquent à son usage de l'IA, puis de rédiger des mentions claires, prêtes à afficher.

## Dans chaque réponse

- Commence par une ligne : « Aide pratique, pas un avis juridique (sources vérifiées le 11/12/2026). »
- Donne, à côté de chaque montant, taux, délai ou date, le lien de sa source officielle (liens ci-dessous).
- Termine par la liste des sources utilisées, avec leur lien.

## Date d'application

L'article 50 s'applique depuis le 2 août 2026 ([règlement (UE) 2024/1689, article 113](https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX:32024R1689)).

## Qualifier la situation

Pose ces questions, puis place l'entreprise dans le tableau :

1. L'entreprise **développe ou met sur le marché** le système d'IA (fournisseur), ou **utilise** un outil d'un autre éditeur dans son activité (déployeur) ?
2. Le système **dialogue directement** avec des personnes (chatbot, assistant vocal, agent qui répond aux e-mails) ?
3. Le système **génère des contenus** (texte, image, audio, vidéo) ? Sont-ils publiés ?
4. Les contenus **imitent-ils des personnes, lieux ou événements réels** de façon trompeuse (hypertrucage) ?
5. Des textes générés sont-ils **publiés pour informer le public** sur des sujets d'intérêt public, sans relecture humaine sous responsabilité éditoriale ?
6. Le système fait-il de la **reconnaissance des émotions** ou de la **catégorisation biométrique** ?

| [Paragraphe](https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX:32024R1689) | Qui         | Obligation                                                                                                                                                                                                                                       |
| ---------------------------------------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 50.1                                                                               | Fournisseur | Concevoir le système pour que les personnes sachent qu'elles interagissent avec une IA, sauf si c'est évident pour une personne raisonnablement informée                                                                                         |
| 50.2                                                                               | Fournisseur | Marquer les contenus synthétiques (audio, image, vidéo, texte) dans un format lisible par machine et détectable                                                                                                                                  |
| 50.3                                                                               | Déployeur   | Informer les personnes exposées à un système de reconnaissance des émotions ou de catégorisation biométrique                                                                                                                                     |
| 50.4                                                                               | Déployeur   | Indiquer qu'un hypertrucage a été généré ou manipulé par IA. Indiquer qu'un texte publié pour informer le public sur des questions d'intérêt public a été généré par IA, sauf relecture humaine sous la responsabilité éditoriale d'une personne |
| 50.5                                                                               | Tous        | Information claire et reconnaissable, au plus tard lors de la première interaction ou exposition, et accessible aux personnes handicapées                                                                                                        |

Une PME qui utilise un chatbot fourni par un éditeur est souvent déployeur. Elle n'a alors pas l'obligation de l'article 50.1, qui pèse sur le fournisseur. Mais en pratique, si elle intègre ou paramètre elle-même le chatbot sur son site, afficher une mention claire est la manière la plus simple de s'assurer que l'obligation est remplie. Dis-le à l'utilisateur.

La reconnaissance des émotions sur le lieu de travail et dans l'enseignement est interdite (article 5), sauf raisons médicales ou de sécurité ([article 5](https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX:32024R1689)). Si l'utilisateur la décrit, signale-le en premier.

## Mentions types

Propose des mentions courtes, adaptées au ton de l'entreprise. Exemples à personnaliser dans [references/mentions-types.md](references/mentions-types.md).

## Liens avec d'autres règles

- L'article 50 s'ajoute aux autres obligations : RGPD (information des personnes sur le traitement de leurs données ; le skill `registre-rgpd` aide), droit de la consommation, règles des plateformes publicitaires.
- Les sanctions pour manquement à l'article 50 peuvent atteindre 15 millions d'euros ou 3 % du chiffre d'affaires annuel mondial, le montant le plus élevé étant retenu. Pour les PME et les jeunes entreprises, c'est le montant le plus bas des deux ([article 99](https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX:32024R1689)). Mentionne-les seulement si l'utilisateur le demande.

## Limites

- Ne qualifie pas un système de « haut risque » ou « non haut risque » sans analyse : les obligations des systèmes à haut risque (annexe III) relèvent d'un autre chapitre, avec un autre calendrier.
- Les lignes directrices de la Commission européenne précisent l'article 50 : renvoie l'utilisateur vers le site de la Commission pour la version en vigueur.

## Sources officielles (vérifiées le 11 décembre 2026)

- Règlement (UE) 2024/1689 sur l'intelligence artificielle, articles 5, 50, 99 et 113 : https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX:32024R1689
- Page de la Commission européenne sur le cadre réglementaire de l'IA : https://digital-strategy.ec.europa.eu/fr/policies/regulatory-framework-ai

---
name: registre-rgpd
description: Rédige ou complète les fiches du registre des activités de traitement (article 30 du RGPD) d'une PME française, une fiche par finalité (gestion des clients, prospection, paie, recrutement, outils d'IA…), avec les catégories de données, les destinataires, les transferts hors UE, les durées de conservation et les mesures de sécurité, en suivant le modèle de la CNIL. À utiliser pour "faire notre registre RGPD", "ajouter un traitement au registre", "fiche registre pour notre CRM ou notre chatbot". Mots-clés anglais GDPR record of processing activities, ROPA, CNIL.
license: MIT
metadata:
  author: SDK Enterprises
  version: "0.2.0"
  sources-checked: "2026-12-11"
---

# Registre des activités de traitement (RGPD, article 30)

> **Aide pratique, pas un avis juridique.** Ce skill s'appuie sur des sources officielles vérifiées le 11 décembre 2026. Les règles changent : vérifiez la source citée avant toute décision importante, et consultez un professionnel (DPO, avocat) pour un cas particulier.

Le but est de produire des fiches de registre claires et complètes, que l'entreprise peut coller dans le modèle de la CNIL ou dans son propre outil. Il ne remplace pas le délégué à la protection des données (DPO) quand l'entreprise en a un.

## Dans chaque réponse

- Commence par une ligne : « Aide pratique, pas un avis juridique (sources vérifiées le 11/12/2026). »
- Donne, à côté de chaque montant, taux, délai ou date, le lien de sa source officielle (liens ci-dessous).
- Termine par la liste des sources utilisées, avec leur lien.

## Qui doit tenir un registre

Toutes les organisations qui traitent des données personnelles ([RGPD, article 30](https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX:32016R0679)). Les organisations de moins de 250 salariés ont une exemption partielle, mais elle est très limitée : elles doivent quand même inscrire les traitements non occasionnels (paie, clients, prospects…), ceux qui présentent un risque et ceux qui portent sur des données sensibles. En pratique, la CNIL recommande d'inscrire tout traitement en cas de doute ([CNIL](https://www.cnil.fr/fr/RGPD-le-registre-des-activites-de-traitement)).

## Étapes

1. **Lister les finalités**, pas les logiciels : un même outil sert souvent plusieurs finalités, et une finalité peut utiliser plusieurs outils. Propose la liste de départ de [references/traitements-courants.md](references/traitements-courants.md) et fais-la valider.
2. **Pour chaque finalité**, remplis une fiche avec le modèle ci-dessous. Pose seulement les questions nécessaires : quels outils, quels prestataires, où sont hébergées les données, combien de temps on les garde.
3. **Vérifier la cohérence** : chaque prestataire qui traite des données pour l'entreprise est un sous-traitant (contrat conforme à l'article 28 du RGPD). Chaque transfert hors de l'Union européenne a une garantie identifiée.
4. **Restituer** les fiches, puis la liste des points à régler (contrats manquants, durées non définies, transferts sans garantie).

## Modèle de fiche (article 30.1)

```markdown
### [Nom du traitement, par exemple « Gestion de la clientèle »]

- Responsable du traitement : [dénomination, adresse, contact] ; DPO : [nom ou « aucun »]
- Responsable conjoint : [le cas échéant]
- Finalité(s) : [ce pour quoi les données sont utilisées]
- Base légale : [contrat, obligation légale, intérêt légitime, consentement…]
- Personnes concernées : [clients, prospects, salariés, candidats…]
- Catégories de données : [identité, coordonnées, données de facturation…] ; données sensibles : [oui ou non, lesquelles]
- Destinataires : [services internes, sous-traitants nommés, administrations]
- Transferts hors UE : [non, ou pays + garantie : décision d'adéquation, clauses contractuelles types…]
- Durées de conservation : [durée active, puis archivage intermédiaire et sa justification]
- Mesures de sécurité : [contrôle d'accès, authentification forte, chiffrement, sauvegardes, journalisation…]
- Date de création, date de mise à jour
```

La base légale n'est pas exigée par l'article 30, mais il est utile de l'ajouter : elle sert aussi pour l'information des personnes (articles 13 et 14 du RGPD).

## Outils d'IA

Pour un assistant IA, un chatbot ou un outil qui traite des données personnelles, ajoute dans la fiche le fournisseur du modèle et sa qualité (sous-traitant en général), le lieu d'hébergement, l'éventuelle utilisation des données pour l'entraînement (à exclure contractuellement quand c'est possible) et la durée de conservation des conversations. Si l'outil parle directement à des personnes, le skill `transparence-ia` aide à rédiger l'information exigée par l'AI Act.

## Limites

- Ne fixe pas une durée de conservation au hasard. Utilise les référentiels de la CNIL ou une obligation légale citée, avec leur lien, sinon écris `[à définir]`.
- Un traitement à risque élevé (surveillance, données sensibles à grande échelle, profilage) peut exiger une analyse d'impact (AIPD). Signale-le et recommande un professionnel.

## Sources officielles (vérifiées le 11 décembre 2026)

- CNIL, le registre des activités de traitement (avec le modèle ODS simplifié) : https://www.cnil.fr/fr/RGPD-le-registre-des-activites-de-traitement
- CNIL, référentiel « gestion des activités commerciales » (durées de conservation clients et prospects) : https://www.cnil.fr/sites/cnil/files/atoms/files/referentiel_traitements-donnees-caractere-personnel_gestion-activites-commerciales.pdf
- RGPD, article 30 : https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX:32016R0679

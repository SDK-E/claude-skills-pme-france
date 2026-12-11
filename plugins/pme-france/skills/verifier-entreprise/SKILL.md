---
name: verifier-entreprise
description: Vérifie une entreprise française (fournisseur, client, prospect, sous-traitant) à partir des données publiques officielles Sirene et BODACC, à partir d'un nom, d'un SIREN ou d'un SIRET. À utiliser pour "est-ce que cette société existe", "est-elle toujours active", "a-t-elle une procédure collective", un contrôle avant de signer, de payer ou de faire un devis, ou un due diligence rapide. Mots-clés anglais French company check, SIREN, SIRET, Kbis, BODACC, liquidation, redressement judiciaire.
license: MIT
compatibility: Nécessite le connecteur "France companies (Sirene and BODACC)" (annuaire des connecteurs Claude) ou le serveur MCP https://mcp-france.sdk.enterprises/mcp.
metadata:
  author: SDK Enterprises
  version: "0.1.0"
---

# Vérifier une entreprise française

Le but est de produire une fiche courte et sourcée sur une entreprise, à partir de données publiques officielles uniquement. Les sources sont le répertoire Sirene (Insee), le RNE et le BODACC.

## Outils

Le skill utilise les outils du connecteur **France companies (Sirene and BODACC)** :

- `search_companies` : recherche par nom, adresse ou dirigeant, avec filtres (code postal, département, code NAF, état…)
- `get_company` : une entreprise par SIREN (9 chiffres) ou SIRET (14 chiffres)
- `company_announcements` : annonces BODACC de l'entreprise, les plus récentes d'abord

Si ces outils ne sont pas disponibles, dis-le clairement et propose à l'utilisateur :

1. d'ajouter le connecteur depuis https://claude.ai/directory/france-companies ;
2. ou de vérifier lui-même sur https://annuaire-entreprises.data.gouv.fr et https://www.bodacc.fr.

N'invente jamais de SIREN, de date ou d'annonce.

## Étapes

1. **Identifier l'entreprise sans ambiguïté.**
   - Avec un SIREN ou un SIRET, appelle `get_company`.
   - Avec un nom seul, appelle `search_companies`, en ajoutant un code postal ou une ville si tu les as. S'il y a plusieurs résultats plausibles, montre les 3 à 5 premiers (nom, SIREN, ville, activité) et demande lequel est le bon avant d'aller plus loin.
2. **Lire la fiche** avec `get_company` : état (active ou cessée), date de création, forme juridique, activité (code NAF), tranche d'effectif, siège, nombre d'établissements, dirigeants publics, derniers chiffres financiers s'ils sont publiés, labels (RGE, Qualiopi, ESS…).
3. **Lire les annonces BODACC** avec `company_announcements`, sur les 5 dernières années par défaut. Repère en priorité :
   - les procédures collectives (sauvegarde, redressement judiciaire, liquidation judiciaire, plan de cession ou de continuation) ;
   - les ventes et cessions de fonds ;
   - les radiations ;
   - les modifications récentes (dirigeant, siège, capital) ;
   - le dépôt des comptes annuels, et la date du dernier dépôt.
4. **Relever les signaux** et rédiger la fiche avec le modèle ci-dessous.

## Signaux à relever

| Signal                                                       | Lecture                                                     |
| ------------------------------------------------------------ | ----------------------------------------------------------- |
| Entreprise cessée ou radiée                                  | 🔴 Ne pas contracter sans éclaircissement                   |
| Procédure collective en cours (redressement, liquidation)    | 🔴 À signaler en premier                                    |
| Sauvegarde ou plan en cours                                  | 🟠 L'entreprise continue mais sous contrôle du tribunal     |
| Création il y a moins d'un an                                | 🟠 Pas d'historique, c'est normal pour une jeune entreprise |
| Changements de dirigeant ou de siège répétés en peu de temps | 🟠 À comprendre, sans conclure                              |
| Aucun dépôt de comptes récent (si la forme l'exige)          | 🟠 Information manquante, pas une preuve de difficulté      |
| Active, historique de plusieurs années, comptes déposés      | 🟢 Rien de particulier dans les sources publiques           |

Ne conclus jamais à une fraude ou à une insolvabilité. Décris ce que disent les sources et ce qu'elles ne disent pas.

## Modèle de fiche

```markdown
## [Nom] (SIREN [xxx xxx xxx])

**Verdict des sources publiques :** 🟢 / 🟠 / 🔴 en une phrase

- État : active depuis le [date] / cessée le [date]
- Forme : [forme juridique], activité [code NAF et libellé]
- Siège : [ville (département)], [n] établissement(s)
- Effectif : [tranche] ([année])
- Dirigeants publics : [noms et qualités, tels que publiés]
- Finances publiées : [CA, résultat, année] ou « non publiées »

### Annonces BODACC marquantes

- [date] : [type], [résumé en une ligne]

### Points d'attention

- …

Sources : Sirene et RNE (API Recherche d'entreprises), BODACC (DILA), consultés le [date].
```

## Limites à rappeler quand c'est utile

- Ce sont des données déclaratives publiques, pas une note de solvabilité ni un avis juridique.
- Les entrepreneurs individuels peuvent avoir demandé que leurs données ne soient pas diffusées : la fiche est alors partielle.
- Pour un contrat important, il faut demander à l'entreprise elle-même les justificatifs à jour (extrait Kbis ou avis de situation, attestations).
- Ne cherche pas d'informations personnelles sur les dirigeants au-delà de ce que publient Sirene, le RNE et le BODACC.

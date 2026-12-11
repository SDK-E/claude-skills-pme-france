---
name: veille-marches-publics
description: Trouve les appels d'offres publics français ouverts qui correspondent à l'activité d'une PME (BOAMP), aide à décider d'y répondre ou non, et analyse les marchés déjà attribués (DECP) pour connaître les acheteurs, les concurrents et les montants. À utiliser pour une veille marchés publics, "quels appels d'offres pour nous", un go / no-go, ou "qui gagne ces marchés et à quel prix". Mots-clés anglais French public tenders, BOAMP, DECP, appel d'offres, marché public, CPV, procurement.
license: MIT
compatibility: Nécessite le serveur MCP "French public tenders (BOAMP and DECP)" à l'adresse https://mcp-marches.sdk.enterprises/mcp, ajouté comme connecteur personnalisé.
metadata:
  author: SDK Enterprises
  version: "0.1.0"
---

# Veille marchés publics pour une PME

Le but est de trouver les marchés publics qui valent la peine d'une réponse, sans noyer l'utilisateur sous les avis. Ce skill ne fait que lire des données publiques. Il ne dépose ni ne télécharge rien au nom de l'entreprise.

## Outils

Le skill utilise le serveur MCP **French public tenders (BOAMP and DECP)** :

- `search_tenders` : avis BOAMP. Par défaut, il ne renvoie que les appels d'offres encore ouverts. Filtres : `q` (mots de l'objet), `departement`, `contract_type` (`services`, `works`, `supplies`), `buyer`, `keyword` (descripteur BOAMP), `published_since`, `kind` (`call`, `award`…)
- `get_tender` : un avis complet, avec l'URL des documents de consultation, le SIRET de l'acheteur, le code CPV principal et les critères d'attribution
- `search_awards` : marchés attribués (DECP), par `supplier` (SIREN ou SIRET du titulaire), `buyer`, `q`, `cpv` (préfixe), `place`, `since`, `until` et `min_amount`
- `award_stats` : nombre de marchés, montant total et montant médian, regroupés par `year`, `supplier`, `buyer`, `cpv` ou `procedure`

Si ces outils ne sont pas disponibles, explique comment ajouter le connecteur : dans Claude, Paramètres, Connecteurs, « Ajouter un connecteur personnalisé », avec l'URL `https://mcp-marches.sdk.enterprises/mcp`. Sinon, l'utilisateur peut chercher lui-même sur https://www.boamp.fr. N'invente jamais d'avis, de date limite ou de montant.

## 1. Construire le profil de recherche

Demande, ou déduis de la conversation :

- les activités, en mots simples et avec leurs synonymes. Par exemple « site internet » donne aussi « site web », « portail », « refonte » et « développement web » ;
- les codes CPV probables (voir [references/cpv-courants.md](references/cpv-courants.md)) ;
- la zone : départements ou régions où l'entreprise peut intervenir ;
- la taille de marché visée et les contraintes (références exigées, certifications).

Montre le profil en 3 à 5 lignes avant de chercher.

## 2. Chercher les appels d'offres ouverts

- Lance `search_tenders` plusieurs fois, une par mot-clé ou synonyme principal, avec `departement` et `contract_type` si c'est pertinent. Garde `open_only` par défaut.
- Dédoublonne par numéro d'avis.
- Pour les 3 à 8 avis les plus prometteurs, appelle `get_tender` pour lire les documents, la date limite et les critères.

## 3. Go / no-go

Pour chaque avis retenu, note de 0 à 2 :

| Critère     | Question                                                                               |
| ----------- | -------------------------------------------------------------------------------------- |
| Adéquation  | Le besoin correspond-il au cœur de métier ?                                            |
| Délai       | Reste-t-il assez de temps ? Moins de 10 jours pour une première réponse, c'est serré.  |
| Taille      | Le montant et le volume sont-ils à la portée de l'entreprise, seule ou en groupement ? |
| Exigences   | Références, certifications et chiffre d'affaires minimum sont-ils atteignables ?       |
| Concurrence | Le marché est-il souvent gagné par le même titulaire ? (voir l'étape 4)                |

Recommande « Go » à partir de 7 sur 10, « À étudier » de 5 à 6 et « No-go » en dessous, en une phrase de justification.

## 4. Analyser les marchés attribués (facultatif)

- **Prix de marché** : `award_stats` avec `cpv` et `group_by: "year"`. Donne la médiane plutôt que la moyenne, car quelques très gros marchés faussent les totaux.
- **Acheteurs actifs** : `award_stats` avec `cpv` et `group_by: "buyer"`.
- **Concurrents** : `award_stats` avec `group_by: "supplier"`, puis `search_awards` avec le SIREN d'un concurrent pour voir ses marchés.
- **Historique d'un acheteur** : `search_awards` avec `buyer` (SIREN) et `cpv`.

Les DECP n'indiquent que des numéros SIREN ou SIRET. Pour mettre un nom sur un numéro, utilise le skill `verifier-entreprise` s'il est disponible.

## Modèle de restitution

```markdown
## Veille marchés publics : [activité], [zone], au [date]

| Avis                 | Acheteur | Objet | Date limite  | Go / no-go |
| -------------------- | -------- | ----- | ------------ | ---------- |
| [n° avec lien BOAMP] | …        | …     | [jj/mm/aaaa] | Go (8/10)  |

### À regarder en premier

1. [Avis] : pourquoi, ce qu'il faut préparer, où sont les documents

### Marché (DECP)

- [n] marchés attribués en [année] sur ce CPV, médiane [x] € HT
- Acheteurs les plus actifs : …

Sources : BOAMP (DILA) et DECP (ministère de l'Économie), consultés le [date].
```

## Limites à rappeler quand c'est utile

- Les montants des DECP sont des montants déclarés par les acheteurs (souvent des maximums d'accords-cadres), pas des sommes payées.
- Les DECP arrivent avec un délai : les marchés notifiés récemment peuvent manquer.
- Le BOAMP ne couvre pas tout. Certains marchés ne sont publiés que sur le profil d'acheteur ou au JOUE (TED).
- Vérifie toujours la date limite et les pièces sur l'avis officiel avant de lancer une réponse.

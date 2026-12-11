# Skills Claude pour les PME françaises

[![CI](https://github.com/SDK-E/claude-skills-pme-france/actions/workflows/ci.yml/badge.svg)](https://github.com/SDK-E/claude-skills-pme-france/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Des [Agent Skills](https://agentskills.io) gratuits et open source pour les tâches courantes d'une PME française. Ils s'appuient sur des données publiques officielles et sur deux connecteurs MCP gratuits, sans compte ni clé.

Ce pack est fait par [SDK Enterprises](https://sdk.enterprises), un studio IA et logiciel à Paris. Il n'est affilié ni à l'administration française ni à Anthropic.

## Skills

| Skill                                                                                     | Ce qu'il fait                                                                                                    | Connecteur nécessaire                                                                                                             |
| ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| [`verifier-entreprise`](plugins/pme-france/skills/verifier-entreprise/SKILL.md)           | Fiche sourcée sur une entreprise (Sirene, RNE, BODACC) : état, dirigeants, procédures collectives                | [France companies (Sirene and BODACC)](https://claude.ai/directory/france-companies)                                              |
| [`veille-marches-publics`](plugins/pme-france/skills/veille-marches-publics/SKILL.md)     | Appels d'offres ouverts (BOAMP), go / no-go, marchés attribués et prix médians (DECP)                            | [French public tenders (BOAMP and DECP)](https://github.com/SDK-E/mcp-marches-publics), `https://mcp-marches.sdk.enterprises/mcp` |
| [`mentions-facture-devis`](plugins/pme-france/skills/mentions-facture-devis/SKILL.md)     | Contrôle ou rédaction d'une facture, d'un devis ou de CGV : mentions obligatoires, délais de paiement, pénalités | Aucun                                                                                                                             |
| [`facturation-electronique`](plugins/pme-france/skills/facturation-electronique/SKILL.md) | Diagnostic et plan d'action pour la facture électronique obligatoire (2026-2027), e-reporting, sanctions         | Aucun                                                                                                                             |
| [`registre-rgpd`](plugins/pme-france/skills/registre-rgpd/SKILL.md)                       | Fiches du registre des traitements (article 30 du RGPD), une par finalité, selon le modèle CNIL                  | Aucun                                                                                                                             |
| [`transparence-ia`](plugins/pme-france/skills/transparence-ia/SKILL.md)                   | Obligations de l'article 50 de l'AI Act et mentions prêtes à afficher (chatbot, contenus générés, hypertrucages) | Aucun                                                                                                                             |

Exemples de demandes :

- « Vérifie la société 552 100 554 avant qu'on signe avec elle. »
- « Quels appels d'offres ouverts en Île-de-France pour une agence web, et lesquels valent une réponse ? »
- « Qui gagne les marchés de formation de la Région Occitanie, et à quel prix médian ? »
- « Relis cette facture : manque-t-il des mentions obligatoires ? »
- « Rédige la mention à afficher sur notre chatbot pour l'AI Act. »

## Installer

### Claude Code

```bash
claude plugin marketplace add SDK-E/claude-skills-pme-france
claude plugin install pme-france@sdk-pme-france
```

Le plugin ajoute aussi les deux connecteurs MCP publics (France companies et French public tenders) : il n'y a rien d'autre à configurer. Les skills s'appellent ensuite `/pme-france:<nom-du-skill>` (par exemple `/pme-france:verifier-entreprise`), ou se déclenchent seuls quand la demande correspond.

### Claude (web, bureau, mobile)

1. Téléchargez le `.zip` du skill voulu depuis la [dernière version](https://github.com/SDK-E/claude-skills-pme-france/releases/latest).
2. Dans Claude, ouvrez les paramètres, section Skills, puis importez le fichier.
3. Ajoutez le connecteur indiqué dans le tableau. France companies est dans l'annuaire des connecteurs. Pour les marchés publics, utilisez « Ajouter un connecteur personnalisé » avec l'URL `https://mcp-marches.sdk.enterprises/mcp`.

### Autres agents compatibles Agent Skills

Copiez le dossier du skill (par exemple `plugins/pme-france/skills/verifier-entreprise/`) dans le dossier de skills de votre agent.

## Principes

- **Sources officielles uniquement**, citées dans chaque réponse avec la date de consultation.
- **Lecture seule** : aucun skill n'envoie, ne dépose ni ne signe quoi que ce soit.
- **Pas d'invention** : si un outil manque ou ne renvoie rien, le skill le dit.
- **Données personnelles** : seulement ce que les registres publics publient.
- **Pas d'avis juridique** : les skills sur les factures, le RGPD et l'AI Act aident à rédiger et à vérifier, citent leurs sources officielles avec la date de vérification, et renvoient vers un professionnel pour les cas particuliers.

## Confidentialité

Les skills sont des fichiers d'instructions : ils ne collectent rien. Le plugin Claude Code ajoute deux serveurs MCP publics, exploités par SDK Enterprises, qui ne stockent ni les requêtes ni les réponses. Voir leurs politiques : [France companies](https://github.com/SDK-E/mcp-france-entreprises/blob/main/PRIVACY.md) et [French public tenders](https://github.com/SDK-E/mcp-marches-publics/blob/main/PRIVACY.md). Détails : [PRIVACY.md](PRIVACY.md).

## Contribuer

Voir [CONTRIBUTING.md](CONTRIBUTING.md). La CI valide chaque `SKILL.md` avec la [bibliothèque de référence Agent Skills](https://github.com/agentskills/agentskills) et le manifeste du plugin avec `claude plugin validate`.

## English

Free, open-source Agent Skills for French small businesses: check a French company in the official registers (Sirene, BODACC), watch French public tenders (BOAMP) and awarded contracts (DECP), check invoices and quotes for mandatory mentions, prepare for the 2026-2027 e-invoicing mandate, write GDPR record-of-processing entries, and draft EU AI Act Article 50 disclosures. They're written in French for French users. Install them in Claude Code with `claude plugin marketplace add SDK-E/claude-skills-pme-france`, or upload a skill's `.zip` from the releases page in Claude. Licensed under MIT.

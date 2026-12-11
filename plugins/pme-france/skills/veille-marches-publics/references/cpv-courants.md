# Codes CPV courants pour les PME

Le CPV (vocabulaire commun pour les marchés publics) classe l'objet d'un marché. Les outils `search_awards` et `award_stats` acceptent **les premiers chiffres** d'un code : `72` couvre tous les services informatiques, et `7221` est plus précis.

Pour un code exact, consulte la nomenclature officielle (règlement (CE) n° 213/2008) ou un moteur comme https://www.marche-public.fr/cpv/. Si tu as un doute, commence large (2 ou 3 chiffres) et regarde les codes qui reviennent dans les résultats.

| Activité                                | Préfixe CPV | Code complet de départ |
| --------------------------------------- | ----------- | ---------------------- |
| Services informatiques (tous)           | `72`        | 72000000               |
| Développement et conseil en logiciel    | `722`       | 72200000               |
| Progiciels et systèmes d'information    | `48`        | 48000000               |
| Matériel informatique                   | `302`       | 30200000               |
| Publicité et marketing                  | `7934`      | 79340000               |
| Conseil en gestion et organisation      | `794`       | 79400000               |
| Comptabilité, audit et fiscalité        | `792`       | 79200000               |
| Services juridiques                     | `791`       | 79100000               |
| Traduction                              | `7953`      | 79530000               |
| Organisation d'événements               | `79952`     | 79952000               |
| Impression                              | `798`       | 79800000               |
| Formation                               | `805`       | 80500000               |
| Architecture, ingénierie, contrôle      | `71`        | 71000000               |
| Travaux de construction                 | `45`        | 45000000               |
| Nettoyage                               | `9091`      | 90910000               |
| Espaces verts (plantation et entretien) | `7731`      | 77310000               |
| Restauration collective et traiteur     | `5552`      | 55520000               |
| Sécurité et gardiennage                 | `7971`      | 79710000               |
| Réparation et entretien                 | `50`        | 50000000               |
| Transport                               | `60`        | 60000000               |
| Recherche et développement              | `73`        | 73000000               |
| Culture, sport, loisirs                 | `92`        | 92000000               |

Le BOAMP classe aussi les avis par **descripteurs** (par exemple « Logiciel », « Prestations informatiques », « Formation »). Ils servent dans le filtre `keyword` de `search_tenders`, en plus des mots de l'objet.

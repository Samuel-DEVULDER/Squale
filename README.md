# Squale

Squale rassemble plusieurs projets de développement autour de matériel 8 bits,
d'une machine FLEX/6809 et de l'outil **SQpix**.

## SQpix

SQpix est un outil de conversion d'images pour ordinateurs 8 bits. Il lit des
images courantes, applique éventuellement le tramage ou la réduction de
palette, puis produit les formats utilisés par les outils associés.

Les fichiers originaux écrits pour SQpix par Samuel Devulder sont distribués
sous licence MIT. Le texte de licence se trouve dans
[SQpix/LICENSE](SQpix/LICENSE).

## Licences des sous-modules

Ce dépôt contient des sous-modules qui restent la propriété de leurs auteurs
respectifs. Leur licence ne change pas :

| Sous-module | Licence |
| --- | --- |
| `SQpix/stb` | Domaine public ou MIT, au choix |
| `SQpix/exomizer` | Licence personnalisée non commerciale / sans but lucratif |
| `SQpix/A09` | GNU GPL v2 |
| `SQpix/gifenc` | Domaine public |
| `SQpix/salvador` | zlib, sauf `src/matchfinder.c` sous CC0 |
| `flextools`, `ESCParser_FX80`, `Apollo_7_Squale_Forth83` | Voir les licences de leurs dépôts |

Les sous-modules ne sont pas modifiés par cette licence MIT. Consultez leur
répertoire et leur propre fichier de licence avant redistribution.

L'ensemble du dépôt ne doit pas être présenté comme étant uniquement sous
MIT : plusieurs composants tierces utilisent des licences différentes.

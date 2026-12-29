# SQpix

SQpix est un outil en ligne de commande qui convertit des images en formats adaptés aux projets 8 bits du dépôt Squale. Il peut appliquer différents trames, ajuster le rapport d’aspect et compresser les données avec Exomizer ou ZX0/Salvador. Des sorties GIF, PNG et PGM sont aussi disponibles pour prévisualiser le résultat.

## Compilation

Depuis la racine du dépôt, initialisez les sous-modules :

```sh
git submodule update --init --recursive
```

Puis compilez SQpix :

```sh
cd SQpix
make sqpix
```

Le binaire créé est `sqpix` (ou `sqpix.exe` avec la configuration Windows prévue par le Makefile). La compilation nécessite `make` et un compilateur C compatible avec le Makefile, notamment GCC.

## Utilisation

```sh
./sqpix --help
./sqpix --exo -o portrait.SQP samples/portrait.png
```

La commande prend une ou plusieurs images en entrée. `-o` définit le fichier de sortie. Les options principales sont :

- `--exo` : compression Exomizer ;
- `--zx0` : compression ZX0/Salvador ;
- `--ratio w:h` (ou `-r w:h`) : rapport d’aspect ;
- `--gif`, `--png` ou `--pgm` : génération d’une prévisualisation ;
- `-v` : sortie détaillée.

Les options de tramage sont également listées par `./sqpix --help`. Les formats d’image en entrée sont ceux pris en charge par la bibliothèque `stb_image` embarquée dans les sous-modules.

## Licence

Le code original de SQpix est sous licence MIT (voir [`LICENSE`](LICENSE)). Les sous-modules conservent leurs licences respectives ; voir le [README du dépôt](../README.md) avant toute redistribution.

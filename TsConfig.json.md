# tsconfig.json :

- `incremental`: true : Cette option permet d'activer la compilation incrémentielle, ce qui signifie que TypeScript sauvegardera les informations de compilation dans des fichiers .tsbuildinfo. Cela permet une compilation plus rapide en ne recompilant que les fichiers modifiés depuis la dernière compilation.

- `composite`: true : Lorsque cette option est activée, TypeScript prend en compte les références de projet. Cela signifie que vous pouvez diviser votre projet en plusieurs sous-projets et spécifier les dépendances entre eux. Cela permet une compilation plus efficace en ne recompilant que les parties du projet qui ont été modifiées.

- `tsBuildInfoFile`: `./.tsbuildinfo` : Cette option spécifie le chemin vers le fichier .tsbuildinfo qui contient les informations de compilation incrémentielle. Par défaut, le fichier est enregistré dans le répertoire du projet.

- `disableSourceOfProjectReferenceRedirect`: true : Lorsque cette option est activée, TypeScript désactive la préférence des fichiers source par rapport aux fichiers de déclaration lors de la résolution des références de projet composite. Cela peut être utile si vous souhaitez utiliser uniquement les fichiers de déclaration pour les références de projet.

- `disableSolutionSearching`: true : Lorsque cette option est activée, TypeScript désactive la recherche de références de projet dans toute la solution lorsque vous modifiez un fichier. Cela peut améliorer les performances lors de l'édition de projets volumineux avec de nombreuses références de projet.

- `disableReferencedProjectLoad`: true : Lorsque cette option est activée, TypeScript réduit le nombre de projets chargés automatiquement. Cela peut améliorer les performances lors de l'ouverture de projets volumineux avec de nombreuses références de projet.

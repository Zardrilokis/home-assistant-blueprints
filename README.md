# home-assistant-blueprints

Blueprints Home Assistant de la maison Colbert. Version minimale : Home Assistant 2024.10.

## Groupe dynamique (automatisation)

Crée et tient à jour un groupe `group.<id>` à partir de domaines, pièces, étiquettes et mots-clés, avec des ajouts et retraits manuels. Le groupe est recalculé au démarrage, au rechargement des groupes, quand une entité est ajoutée, supprimée ou renommée, et chaque heure.

[![Importer le blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/create-link/?redirect=blueprint_import&blueprint_url=https%3A%2F%2Fgithub.com%2FZardrilokis%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fautomation%2Fdynamic_group.yaml)

Fichier : [`automation/dynamic_group.yaml`](automation/dynamic_group.yaml)

Ordre d'application des filtres :

1. Entités des domaines choisis (toutes si aucun domaine).
2. Restreintes aux pièces puis aux étiquettes choisies.
3. Restreintes à celles dont l'ID ou le nom contient un mot-clé à inclure.
4. Retrait de celles qui contiennent un mot-clé à exclure.
5. Ajouts puis retraits manuels.

Sans aucun filtre dynamique, le groupe ne contient que les ajouts manuels.

## Supprimer un groupe (script)

Supprime un groupe créé par `group.set`. Supprimez d'abord l'automatisation qui le crée.

[![Importer le blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/create-link/?redirect=blueprint_import&blueprint_url=https%3A%2F%2Fgithub.com%2FZardrilokis%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fscript%2Fremove_group.yaml)

Fichier : [`script/remove_group.yaml`](script/remove_group.yaml)

## Crédits

Le blueprint de groupe dynamique s'inspire de celui de [mwolter805](https://gist.github.com/mwolter805/965fb5c3b4d6bf8e9aeba8acd82fd224).

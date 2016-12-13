# But du projet

Le but du projet est de créer un langage semblable au markdown mais qui permet plus de fonctionnalités et qui permet de générer du HTML.

# Syntaxe du langage

## Mise en page

Définir des mises en page : 

| Fonctionnalité |     Balise      | Regex |
| -------------             |  -------------  | --------- |
| Gras                      |     `**mot**`     |     `\*\*.*\*\*` |
| Italique                  |      `*mot*`      |`\*.*\*`|
| Fond fluo                 | `!mot!`                                                | `!.*!`|
| Retour à la ligne         |  `deux lignes vides consécutives dans le fichier`      | `^(\n){2}` |
| Liste à puce non ordonnée |  `* niveau 1 - ** Niveau 2 - *** niveau 3`             | `^[\*]+.*`|
| Liste à puce ordonnée     |  `1. (niveau 1) - 1.1. (Niveau 2) - 1.1.1 (niveau 3)`  | N1 : `^[0-9]+\.{1}\s{1}.+` N2: `^[0-9]+\.{1}[0-9]+\s{1}.+` N3: `^[0-9]+\.{1}[0-9]+\.{1}[0-9]+\s{1}.+` |
| Titre                     |  `# (titre 1)  ## (titre2)  ###(titre3) ####(titre4)`  | N1:`^#{1}\s{1}.+` N2:`^#{2}\s{1}.+`|
| Liens                     |  `[texte_du_line](url)`                              | `\[.*\]\({1}.*\){1}`|
| Référence (note de bas de page) |  `le_mot_a_referencer{le texte de la référence}` | `\w*\{{1}.*\}{1}` |
| Image                     | `![texte_du_line](url)`                              | `!{1}\[{1}.*\]{1}\({1}.*\){1}` |
| Ligne de séparation       | `___   (deux sous-tirets au moins sur une ligne sans autre texte)` | `__{2,}\s{0,}\n` |

## Variables

Définir des variables en début de document

| Fonctionnalité    |     Balise                  | Regex |
| -------------     |  -------------              | --- |
| Auteur            |       `$AUTH`                 |  `\$AUTH{1}\s*={1}\s*.*\n` |
| Date de création  |       `$DATE_CREATION`        |  `\$DATE_CREATION{1}\s*={1}\s*\d{2}.{1}\d{2}.{1}\d{4}\n` |
| Titre du document |       `$TITLE`                |  `\$TITLE{1}\s*={1}\s*.*\n` |
| Date de dernière modification |     `$DATE_MODIF` |  `\$DATE_MODIF{1}\s*={1}\s*\d{2}.{1}\d{2}.{1}\d{4}\n` |

Et en plus de définir et d'utiliser les variables : 
```
$variable=valeur
la valeur de ma variable est print(variable)
```

Si le temps le permet, nous pourrions aussi définir des mises en forme telles que : 

| Fonctionnalité                      |     Balise      |
| -------------                       |  -------------  |
| Couleur des paragraphes             |    à définir    |  
| Couleur de fond                     |    à définir    |
| Taille de la police des paragraphes |    à définir    |

## Tableaux
Définition du tableau : 

```
$my_tab = createArray(nb_lines, nb_columns)
$my_tab[line,column] = Mon texte
```

Affichage du tableau

`print(my_tab)`

## Idées supplémentaires

* Boucles for


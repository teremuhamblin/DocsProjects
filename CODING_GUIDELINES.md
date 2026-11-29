# Directives de codage

- Vous pouvez valider que votre code est conforme à ces directives en exécutant **`stuff/php-format.py validate`**
- Tabulations, pas d'espaces
- La fin de ligne doit être de style Unix (**`\n`**), et non de style Windows (**`\r\n`**)
- L'accolade ouvrante se place sur la même ligne que la dernière instruction

---

```text
if (condition) {
    stuff;
}
```

---

```text
- Un espace entre les mots-clés et les parenthèses pour : **`if`, `else`, `while`, `switch`, `catch`, `function`**
- Les appels de fonction n'ont pas d'espace avant les parenthèses
- Aucun espace n'est laissé à l'intérieur des parenthèses
- Un espace après chaque virgule, mais sans espace avant
- Tous les opérateurs binaires doivent avoir un espace avant et un espace après
- Il ne doit pas y avoir plus d'une ligne vide consécutive
- Il ne doit pas y avoir de commentaires vides
- Vous ne devez pas utiliser de commentaires en bloc **`/ * ... * /`**, uniquement des commentaires de ligne **`// ...`**
- Les changements de fonctionnalité doivent être accompagnés de leurs tests respectifs nouveaux / modifiés
- Les exceptions doivent être utilisées pour signaler les états erronés. L'utilisation de fonctions qui renvoient true / false est autorisée lorsqu'il s'agit de valeurs attendues
- Utilisez [RAII] (http://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization) lorsque c'est approprié, principalement dans l'administration des ressources (fichiers, etc...)
```

---

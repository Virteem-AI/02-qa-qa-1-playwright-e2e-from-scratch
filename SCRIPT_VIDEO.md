# Script vidéo - QA-1

## Alignement avec `New_training_content.md`

"Ce script reprend directement `Script — Creating & Automating New Test Cases`. Dans le contenu source, la logique est : partir d'une user story, extraire les scénarios de test, configurer Playwright, structurer les tests, puis appliquer les bonnes pratiques."

"Il reprend aussi `Script — Ensuring Quality and Compliance`, en particulier le framework SAFE : Semantic, Assertions, Flakiness, Edge cases. Ici, l'exemple source en TypeScript est transposé vers Python/pytest, conformément à la translation cheat sheet."

## Concept couvert

"Ce Hands On couvre la phase Verification de l'AIDLC, avec un focus sur les tests end-to-end. L'idée n'est pas seulement de générer du code de test avec Copilot, mais de vérifier un comportement utilisateur complet."

"Un test E2E valide une chaîne fonctionnelle : l'utilisateur ouvre l'application, interagit avec l'interface, déclenche des appels API, puis observe un résultat. C'est différent d'un test unitaire : on ne teste pas une fonction isolée, on teste un parcours."

"Le point important est que Copilot peut accélérer la création de tests, mais il peut aussi générer des tests trop optimistes. Par exemple, un test peut cliquer sur un bouton sans vérifier que l'effet métier s'est réellement produit. C'est pour cela que la revue QA reste indispensable."

"Le framework SAFE sert de grille de lecture. Semantic : est-ce que le test teste bien ce que son nom annonce ? Assertions : les assertions sont-elles précises ? Flakiness : le test peut-il échouer de manière intermittente ? Edge cases : les cas limites sont-ils couverts ?"

## Mise en situation

"Nous avons une petite application TaskFlow. Elle permet d'ajouter une tâche, de lui donner une priorité, de la marquer comme terminée, de la supprimer et de filtrer la liste."

"Copilot va nous aider à produire rapidement une première suite de tests Playwright en Python, mais notre rôle est de vérifier que les tests prouvent réellement le comportement attendu."

"À l'écran, montrez les éléments UI que les tests devront manipuler : le champ `#title`, le select `#priority`, le bouton Add, la liste `#task-list`, les boutons Done et Delete, et le filtre de status."

"Expliquez que ces détails doivent être fournis à Copilot. Plus on donne de contexte sur le DOM et les parcours attendus, plus les tests générés ont de chances d'être exécutables."

## Démonstration du début

"Je lance l'application Flask avec `python app.py`, puis j'ouvre `http://localhost:5000`. Je montre le parcours utilisateur : ajouter une tâche, vérifier qu'elle apparaît, la marquer comme done, puis la supprimer."

"Ensuite, je demande à Copilot de générer des tests Playwright avec pytest. Je lui donne explicitement les parcours à couvrir et je lui demande d'inclure les fixtures nécessaires."

"Montrez ensuite le fichier généré. Expliquez la structure : imports, fixtures, helper `add_task`, puis tests individuels. Soulignez qu'un bon test doit avoir un nom lisible et une intention claire."

"Prenez un test et appliquez SAFE en direct. Par exemple, pour le test 'add task', vérifiez que le test ne se contente pas de cliquer sur Add, mais confirme bien que la tâche apparaît dans la liste avec le bon titre."

"Montrez aussi un risque de flakiness : si Copilot utilise des `wait_for_timeout`, expliquez pourquoi c'est fragile et demandez-lui de remplacer par des attentes sur l'état de l'élément."

## Consignes pour l'exercice

"Vous devez créer `tests/test_e2e.py`, exécuter les tests, puis les relire avec SAFE. Si un test passe mais ne vérifie pas vraiment le comportement, il doit être amélioré."

"À la fin, ajoutez au moins un test par vous-même. Cela permet de ne pas rester dans une logique de simple acceptation de la sortie IA, mais de garder une vraie responsabilité QA."

## Erreurs fréquentes à mentionner

"Première erreur : accepter des tests qui ne contiennent pas d'assertions fortes. `toBeTruthy` ou 'element exists' ne prouvent pas toujours le comportement métier."

"Deuxième erreur : laisser Copilot utiliser des sélecteurs CSS trop fragiles. Quand c'est possible, préférez des sélecteurs stables ou explicites."

"Troisième erreur : ne tester que le happy path. Il faut au moins envisager des cas alternatifs : filtre vide, suppression, plusieurs tâches, tâche terminée."

## Conclusion

"Ce Hands On montre que l'IA accélère fortement la création de tests, mais que la qualité vient de la revue. La responsabilité QA consiste à transformer une génération rapide en suite fiable."

"Le réflexe à retenir : générez vite, mais relisez méthodiquement avec SAFE avant de faire confiance au test."

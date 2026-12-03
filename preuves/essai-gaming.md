# Trace d’atelier A02 · Soirée gaming

Cette trace fictive est réservée à l’atelier. Elle est exclue du dossier S1 et du portfolio présenté. Elle illustre l’essai en binôme de l’atelier A02. À 19 h 15, la console C03 et la manette M05 sont disponibles. Dans le scénario, un pair suit la procédure écrite et relève l’état du registre.

| Action | Résultat attendu avant l’essai | Observation simulée |
|---|---|---|
| 19 h 20 · U05 emprunte C03 et M05 jusqu’à 19 h 50. | Les deux matériels sont attribués à U05 avec un retour prévu à 19 h 50. | Les deux lignes indiquent U05 et l’heure prévue. |
| 19 h 35 · U05 rend uniquement M05. | M05 redevient disponible et son retour réel est enregistré à 19 h 35. C03 reste attribuée à U05. | Seule la ligne M05 affiche un retour réel et l’état « Disponible ». |
| 19 h 36 · U06 demande C03. | Le registre conserve U05 comme détenteur et signale le conflit de prêt. | La console reste attribuée à U05. Le prêt à U06 est refusé. |
| 19 h 55 · U06 redemande C03. Aucun retour réel de la console n’a été enregistré. | L’heure de retour prévue est dépassée. C03 reste attribuée à U05 et le conflit est signalé. | C03 est toujours empruntée. Le pair refuse le prêt et demande quelle règle appliquer après 19 h 50. |

La dernière action correspond à la variante A. Elle vérifie que le dépassement de l’heure prévue laisse le prêt en cours jusqu’à l’enregistrement du retour réel.

## Retour du pair et nouvelle vérification

Dans le scénario, la procédure permet de refuser le prêt mais explique mal le rôle de l’heure prévue. La règle est précisée dans la procédure. Une console reste indisponible tant que son retour réel n’a pas été enregistré.

Au second essai simulé, le pair retrouve la règle, refuse le prêt et vérifie que le registre conserve U05 comme détenteur. La ligne C03 montre le retour prévu à 19 h 50 et le champ de retour réel encore vide.

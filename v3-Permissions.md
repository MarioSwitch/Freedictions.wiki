Depuis la version 3.0.100-alpha, il existe 4 niveaux de permissions (attribut `mod` de 0 à 3) :

| Niveau (`mod`) | Par défaut (0) | Vérificateur (1) | Modérateur (2) | Administrateur (3) |
| -------------- | -------------- | ---------------- | -------------- | ------------------ |
| Couleur        | Noir           | Marron           | Vert           | Rouge              |
| Utilisateur : changer de mot de passe | 👤 | 👤 | 🟤 | ✅ |
| Utilisateur : supprimer               | 👤 | 👤 | 🟤 | ✅ |
| Utilisateur : modifier                | ❌ | ❌ | ❌ | ✅ |
| File d'attente : accéder              | ❌ | ✅ | ✅ | ✅ |
| File d'attente : actions              | ❌ | ✅ | ✅ | ✅ |
| Prédictions : fermer les paris        | ❌ | 🟤 | 🟢 | ✅ |
| Prédictions : valider les résultats   | ❌ | 🟤 | 🟢 | ✅ |
| Prédictions : modifier                | ❌ | ❌ | 🟤 | ✅ |
| Prédictions : supprimer               | ❌ | ❌ | 🟤 | ✅ |
| Créer une prédiction approuvée        | ❌ | ✅ | ✅ | ✅ |

❌ = Aucune permission, même sur leur(s) propre(s) compte/prédictions.\
👤 = Permission uniquement sur leur(s) propre(s) compte/prédictions.\
✅ = Permission sur tous les comptes/prédictions.

🟤 = Permission uniquement jusqu'au (prédictions créées par les) vérificateurs (`mod` ≤ 1).\
🟢 = Permission uniquement jusqu'au (prédictions créées par les) modérateurs (`mod` ≤ 2).

Pour voir l'implémentation réelle, regardez la [fonction ``isAuthorized`` du fichier ``functions.php``](https://github.com/MarioSwitch/Freedictions/blob/v3/functions.php#L233).
Depuis la version 3.0.100-alpha, il existe 4 niveaux de permissions (attribut `mod` de 0 à 3) :

| Niveau (`mod`) | Par défaut (0) | Vérificateur (1) | Modérateur (2) | Administrateur (3) |
| -------------- | -------------- | ---------------- | -------------- | ------------------ |
| Couleur        | Noir           | Marron           | Vert           | Rouge              |
| Utilisateur : changer de mot de passe | 👤 | 👤 | ✅ | ✅ |
| Utilisateur : supprimer               | 👤 | 👤 | ✅ | ✅ |
| Utilisateur : modifier                | ❌ | ❌ | ❌ | ✅ |
| File d'attente : accéder              | ❌ | 🟡 | ✅ | ✅ |
| File d'attente : approuver / rejeter  | ❌ | 🟡 | ✅ | ✅ |
| Prédictions : fermer les paris        | ❌ | 🟡 | ✅ | ✅ |
| Prédictions : valider les résultats   | ❌ | 🟡 | ✅ | ✅ |
| Prédictions : modifier                | ❌ | 🟠 | ✅ | ✅ |
| Prédictions : supprimer               | ❌ | 🟠 | ✅ | ✅ |
| Créer une prédiction approuvée        | ❌ | ❌ | ✅ | ✅ |

❌ = Aucune permission, même sur leur(s) propre(s) comptes/prédictions.\
👤 = Permission uniquement sur leur(s) propre(s) comptes/prédictions.\
✅ = Permission sur tous les comptes/prédictions.

🟡 = Les vérificateurs peuvent accéder à la file d'attente, mais ne voient uniquement les prédictions auxquelles ils ont accès, c'est-à-dire à celles créées par des utilisateurs par défaut.\
🟠 = Les vérificateurs peuvent modifier et supprimer uniquement les prédictions auxquelles ils ont accès, tant qu'elles ne sont pas encore approuvées.

Pour voir l'implémentation réelle, regardez la [fonction ``isAuthorized`` du fichier ``functions.php``](https://github.com/MarioSwitch/Freedictions/blob/v3/functions.php#L212).
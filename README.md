# LAB-14-Sauvegarde-des-donn-es-SharedPreferences-et-fichiers-avec-bonnes-pratiques-de-s-curit-

<img width="512" height="562" alt="image" src="https://github.com/user-attachments/assets/8360b843-8014-4407-83e3-d78c38f3a9d4" />
<img width="310" height="412" alt="image" src="https://github.com/user-attachments/assets/dbc29d13-0b5a-4fa5-a9c8-427f3b281a28" />

### Dépendance Security Crypto non disponible
### Relancer “Sync Project with Gradle Files”.
### Vérifier configuration Gradle standard (repositories).
### En mode strictement hors ligne : s’assurer que l’artefact est déjà en cache.
### Crash sur EncryptedSharedPreferences
### Tester API 24+.
### Vérifier contexte valide (Activity).
### Capturer l’exception et afficher uniquement un message générique.
### Fichiers internes invisibles
### Lancer l’application au moins une fois.
### Vérifier le bon package et le bon device.
### Chemin : /data/data/<package>/files/
### JSON vide
### Fichier absent ou supprimé : re-sauvegarder.
### JSON corrompu : supprimer students.json via “Effacer”, puis re-générer.
### Logs sensibles détectés
### Supprimer immédiatement les logs contenant un secret.
### Remplacer par tokenLength ou hasToken.

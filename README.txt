FLOW RATE - GUIDE DE PUBLICATION RENDER + ADSENSE

1. AVANT PUBLICATION
- Compléter mentions-legales.html, contact.html, confidentialite.html avec les informations réelles.
- Ne PAS renommer ads.txt.example en ads.txt avant d’avoir obtenu votre identifiant AdSense réel.

2. GITHUB
- Créer un dépôt public GitHub nommé flow-rate-calculateur.
- Extraire ce ZIP et importer les FICHIERS à la racine du dépôt (index.html doit être visible à la racine).
- Valider les fichiers via Commit changes.

3. RENDER
- Dashboard Render > New > Static Site > connecter GitHub et sélectionner le dépôt.
- Branch: main (ou branche principale effective).
- Build Command: echo ready
- Publish Directory: .
- Deploy Static Site. Ouvrir l’adresse https://...onrender.com fournie par Render.
- Tester les calculs et les liens de confidentialité / mentions légales / contact.

4. ADSENSE
- Créer un compte sur https://adsense.google.com/ et ajouter le site publié.
- Dans AdSense > Sites, choisir la méthode de validation par code.
- Copier EXACTEMENT le script fourni par Google dans le <head> de index.html, à l’emplacement du commentaire ADSENSE.
- Mettre à jour index.html sur GitHub, attendre le redéploiement, puis demander la vérification dans AdSense.
- Si Google demande ads.txt, copier la ligne exacte fournie par AdSense dans un nouveau fichier ads.txt à la racine du dépôt; ne pas utiliser l’exemple tel quel.
- Dans AdSense > Confidentialité et messages, configurer une CMP certifiée par Google adaptée aux visiteurs européens, avec choix de refus et consentement. Vérifier la configuration avant toute diffusion.
- Une fois le site approuvé, configurer les annonces automatiques dans AdSense. L’emplacement « espace publicitaire prévu » est uniquement informatif, ce n’est pas une annonce active.

5. MISES À JOUR
- Modifier les fichiers dans GitHub et valider; Render peut redéployer automatiquement.

IMPORTANT : L’approbation AdSense n’est pas garantie. Une page utilitaire seule peut nécessiter davantage de contenu original et informatif pour être approuvée. Le domaine .onrender.com peut aussi rencontrer des restrictions d’acceptation selon les règles AdSense; si l’ajout est refusé, utiliser un nom de domaine personnel.

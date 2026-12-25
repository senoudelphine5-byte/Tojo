# TOJO Android — version 0.2.0

Prototype Android natif en Kotlin + Jetpack Compose.

## Fonctionnalités démontrables localement
- Écran d'entrée avec validation simple des champs (nom, e-mail, mot de passe).
- Fil d'actualité et publications texte locales.
- J'aime, commentaires locaux et stories de démonstration.
- Écrans Profil, Amis, Recherche, Vidéos, Messages et Notifications.
- Paramètres et déconnexion de la session de démonstration.

## Limites importantes
Cette version est une maquette locale : elle ne crée pas de compte réel et n'envoie aucune donnée à Internet. Les informations et interactions sont conservées uniquement en mémoire pendant l'exécution et peuvent disparaître à la fermeture de l'application. Les photos/vidéos, le chat, les amis entre appareils et les notifications push ne sont pas encore connectés.

## Construire l'APK
1. Ouvrir ce dossier dans Android Studio.
2. Laisser Gradle effectuer la synchronisation.
3. Choisir Build > Build Bundle(s) / APK(s) > Build APK(s).
4. L'APK de test sera généralement dans `app/build/outputs/apk/debug/`.

## Pour passer à un vrai réseau social
Il faudra créer un projet backend, configurer une authentification sécurisée, une base de données, le stockage média et les règles d'accès. Il faudra également ajouter modération, signalement, blocage, contrôle de confidentialité, politique de confidentialité et tests avant diffusion publique.

Application ID : `com.tojo.social`
Version : `0.2.0`

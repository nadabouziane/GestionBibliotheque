# Documentation du pipeline Jenkins

Ce projet intègre un pipeline Jenkins afin d’automatiser le processus d’intégration continue (CI) du projet GestionBibliotheque.  
L’objectif principal de ce pipeline est de garantir la qualité du code, de faciliter la détection précoce des erreurs et d’assurer une construction fiable et reproductible de l’application.

Le pipeline s’exécute automatiquement à chaque changement du code source et suit une série d’étapes bien définies, décrites ci-dessous.

# 1. Récupération du code source

La première étape du pipeline consiste à récupérer le code source du projet. Jenkins clone automatiquement le dépôt GitHub contenant l’application **GestionBibliotheque**, assurant ainsi que la dernière version du code est utilisée pour chaque build.

Cette étape permet de maintenir une synchronisation continue entre le dépôt distant et le processus de build automatisé.

# 2. Configuration de l’environnement

Avant de lancer la compilation, Jenkins configure l’environnement d’exécution nécessaire au projet.  
Les outils et versions utilisés sont les suivants :

- **JDK 17 (Amazon Corretto)**, requis pour la compatibilité avec **Spring Boot 3**
- **Maven 3.9.11**, utilisé pour la gestion des dépendances, la compilation et le packaging du projet

Cette configuration garantit une cohérence entre l’environnement de développement et l’environnement d’intégration continue.

# 3. Construction du projet (Build)

Une fois l’environnement prêt, Jenkins exécute la commande suivante :

```bash
mvn clean install

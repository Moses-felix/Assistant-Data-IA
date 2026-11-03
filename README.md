---
title: Assistant Data
emoji: 📊
colorFrom: blue
colorTo: indigo
sdk: docker
pinned: false
---



# Assistant Data AI

Assistant conversationnel permettant d'interroger une base SQL Server
avec des questions en langage naturel.

## Fonctionnalités

- Connexion SQL Server avec SQLAlchemy et pyodbc.
- Chargement automatique du schéma de la base.
- Construction d'une Semantic Layer.
- Dictionnaire métier et synonymes.
- Gestion des KPI.
- Génération de requêtes T-SQL.
- Validation des tables et colonnes autorisées.
- Blocage des instructions d'écriture.
- Exécution en lecture seule.
- Résultats sous forme de DataFrame.
- Export CSV.
- Interface Gradio.
- Compatible avec un fournisseur LLM et un modèle local.

## Architecture

Question utilisateur
→ Semantic Layer
→ LLM
→ Générateur SQL
→ Validateur
→ Exécuteur
→ Résultats

## Technologies

- Python
- SQL Server
- SQLAlchemy
- pyodbc
- pandas
- Gradio
- OpenAI API
- SQLGlot

## Lancement local (Windows)

Prérequis : Python 3.12, le pilote ODBC SQL Server 18 et une base SQL Server
accessible. Créez ou complétez le fichier `.env` à la racine du dépôt avec les
paramètres de connexion et une clé OpenAI. Adaptez le nom d'instance et utilisez
un modèle disponible dans votre compte :

```dotenv
SQL_SERVER=localhost\SQLEXPRESS
SQL_DATABASE=Assistant_Data_IA
SQL_DRIVER=ODBC Driver 18 for SQL Server
SQL_TRUSTED_CONNECTION=yes
SQL_TRUST_SERVER_CERTIFICATE=yes
OPENAI_API_KEY=votre_cle_api
OPENAI_MODEL=nom_du_modele_disponible
```

Si l'environnement virtuel existe déjà dans `D:\A_PROJET\.venv`, réutilisez-le :
aucun nouvel environnement ni réinstallation des dépendances n'est nécessaire.
Dans PowerShell, lancez l'application ainsi (sans activer ni recréer
l'environnement) :

```powershell
Set-Location "D:\A_PROJET\assistant-data-ai-main"
& "D:\A_PROJET\.venv\Scripts\python.exe" -m app.App_IA_Assistant_Gradio
```

Ouvrez ensuite http://127.0.0.1:7860 dans votre navigateur. Laissez le terminal
ouvert pendant l'utilisation ; `Ctrl+C` arrête le serveur. Pour les démarrages
suivants, relancez simplement la commande Python ci-dessus. Le bouton « Mode
sombre » dans l'en-tête bascule entre les deux thèmes.

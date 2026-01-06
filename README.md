# 🤖 ChatBot Assistant - Psychologie de l'Enfant

Un chatbot intelligent utilisant RAG (Retrieval Augmented Generation) pour répondre aux questions sur la psychologie de l'enfant.

## ⚡ Démarrage Rapide

### Option 1 : Installation Automatique (Recommandé pour débutants)

1. **Ouvrez PowerShell** dans le dossier du projet
2. **Autorisez l'exécution de scripts** (une seule fois) :
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```
3. **Exécutez le script d'installation** :
   ```powershell
   .\installer.ps1
   ```
4. **Installez Ollama** (si pas déjà fait) :
   - Téléchargez depuis : https://ollama.ai/download
   - Installez l'application
   - Téléchargez le modèle Mistral :
     ```powershell
     ollama pull mistral
     ```
5. **Lancez l'application** :
   ```powershell
   .\lancer.ps1
   ```

### Option 2 : Installation Manuelle

Voir le fichier `GUIDE_INSTALLATION.md` pour les instructions détaillées.

## 📋 Prérequis

- Python 3.8+
- Ollama installé avec le modèle `mistral`
- Toutes les dépendances Python (voir `requirements.txt`)

## 🛠️ Commandes Essentielles

```powershell
# Créer environnement virtuel
python -m venv venv

# Activer l'environnement
.\venv\Scripts\Activate.ps1

# Installer les dépendances
pip install -r requirements.txt

# Installer Ollama et le modèle Mistral
# (Télécharger depuis https://ollama.ai/download)
ollama pull mistral

# Lancer l'application
streamlit run "ChatBotAssistant (1).py"
```

## 📁 Structure du Projet

```
chatbot/
├── ChatBotAssistant (1).py  # Application principale
├── rag.py                    # Framework RAG
├── requirements.txt          # Dépendances
├── installer.ps1             # Script d'installation
├── lancer.ps1               # Script de lancement
└── GUIDE_INSTALLATION.md    # Guide détaillé
```

## ❓ Problèmes Courants

**Erreur "Module not found"** : Activez l'environnement virtuel avec `.\venv\Scripts\Activate.ps1`

**Erreur Ollama** : Vérifiez qu'Ollama est installé et que le modèle mistral est téléchargé avec `ollama list`

**Erreur d'exécution de script** : Exécutez `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

## 📚 Documentation Complète

Consultez `GUIDE_INSTALLATION.md` pour plus de détails.


# Workshop Data Science - Deviner le genre d'un morceau

## Lancer le workshop

Deux options, au choix.

### Option 1 - Google Colab (rien à installer)

1. Va sur [colab.research.google.com](https://colab.research.google.com).
2. `Fichier` → `Importer un notebook` → sélectionne `workshop_DS.ipynb` (ou ouvre-le depuis
   l'onglet `GitHub` du même menu).
3. Exécute les cellules une par une.

Les bibliothèques nécessaires sont déjà installées sur Colab. La première cellule télécharge le
dataset automatiquement (il faut donc une connexion internet).

### Option 2 - En local avec VS Code

Il faut Python 3.10 ou plus récent et [VS Code](https://code.visualstudio.com/) avec l'extension
**Python** (et si besoin **Jupyter**).

1. Récupère le notebook sur ce dépôt :

   ```bash
   git clone <url-du-depot>
   cd <depot>
   git checkout workshop2/intro-data-science
   ```

2. Ouvre le dossier dans VS Code (`Fichier` → `Ouvrir le dossier`).

3. Crée un environnement virtuel à la racine du projet :

   ```bash
   python -m venv .venv
   ```

4. Active-le :

   ```bash
   # Linux / macOS
   source .venv/bin/activate
   ```

   ```powershell
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   ```

   ```bash
   # Windows (cmd)
   .venv\Scripts\activate.bat
   ```

   Dans VS Code, tu peux aussi faire `Ctrl+Shift+P` → `Python : Select Interpreter` → choisir
   `.venv`.

5. Installe les bibliothèques du notebook et le kernel Jupyter :

   ```bash
   python -m pip install --upgrade pip
   python -m pip install numpy pandas matplotlib seaborn scikit-learn ipykernel
   ```

6. Enregistre l'environnement comme kernel Jupyter :

   ```bash
   python -m ipykernel install --user --name workshop-ds --display-name "Workshop DS"
   ```

7. Ouvre `workshop_DS.ipynb` dans VS Code, puis clique sur **Select Kernel** en haut à droite et
   choisis `.venv` (ou « Workshop DS »). Si le kernel n'apparaît pas, recharge la fenêtre
   (`Ctrl+Shift+P` → `Developer: Reload Window`).

8. Exécute les cellules une par une, ou `Run All` pour tout lancer d'un coup.

La première cellule charge le dataset : elle essaie `dataset.csv` dans le dossier courant, puis le
télécharge depuis Hugging Face. Pour travailler hors ligne, télécharge `dataset.csv` depuis
[Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset) et place-le à côté
du notebook.

### Problèmes fréquents

- `ModuleNotFoundError` : le notebook n'utilise pas le bon kernel. Refais l'étape 7 en vérifiant
  que `.venv` est bien sélectionné.
- `Données introuvables` : pas de connexion internet et pas de `dataset.csv` local.
- Le kernel `.venv` n'apparaît pas : installe `ipykernel` dans cet environnement (étape 5) et
  recharge la fenêtre VS Code.

## Pour aller plus loin

Le notebook se termine par un exercice sur le dataset des **manchots de Palmer** : prédire l'espèce
d'un manchot à partir de ses mesures, en refaisant la même démarche de bout en bout.


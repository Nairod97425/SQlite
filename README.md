# Exercices — SQL Niveau 1 — CRUD & bases

## 📚 Description

Ce projet propose des exercices interactifs pour apprendre les bases du SQL (CRUD) avec SQLite. Il inclut des notebooks Jupyter, des fichiers de cours, des exemples et des corrigés, centrés sur l’univers Dragon Ball Z.

## 🗂 Structure du projet

- `basededonne.db` : Base SQLite principale pour les exercices.
- `basededonne.ipynb` : Notebook principal avec 15 exercices SQL progressifs.
- `basededonne.html` / `basededonne.tex` : Export HTML/PDF/LaTeX du notebook.
- `jour5_sql/` : Dossier du cours et des exercices complémentaires.
  - `cours/cours.qmd` : Slides du cours (Quarto/Reveal.js).
  - `exos/exos.ipynb` : Exercices supplémentaires.
- `requirements.txt` : Liste des dépendances Python.
- `basededonne_files/` : Fichiers annexes (libs, figures, etc.).

## 🚀 Installation

1. **Installer Python (≥3.9)**  
   [Télécharger Python](https://www.python.org/downloads/)  
   *Ne pas utiliser le Microsoft Store ou Anaconda.*

2. **Créer un environnement virtuel**  
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS/Linux
   source .venv/bin/activate
   pip install --upgrade pip
   ```

3. **Installer les dépendances**  
   ```bash
   pip install -r requirements.txt
   ```

4. **Installer les extensions SQL pour Jupyter**  
   (incluses dans `requirements.txt`, mais à vérifier si besoin)
   ```bash
   pip install ipython-sql sqlalchemy pandas tabulate
   ```

5. **Lancer Jupyter Notebook**  
   ```bash
   jupyter notebook
   ```
   Ouvre `basededonne.ipynb` ou les notebooks du dossier `jour5_sql/exos/`.

## 💡 Utilisation

- Exécute la cellule d’initialisation dans chaque notebook :
  ```python
  %load_ext sql
  %sql sqlite:///basededonne.db
  ```
- Suis les exercices dans l’ordre pour progresser sur les requêtes SQL (CREATE, INSERT, SELECT, UPDATE, DELETE, etc.).
- Les corrections et exports sont disponibles en `.html` et `.tex`.

## 📂 Contenu pédagogique

- 15 exercices SQL progressifs (CRUD, contraintes, agrégats, etc.).
- Slides de cours interactifs.
- Corrigés et projet final.

## 🔗 Liens utiles

- [SQLite : présentation](https://www.ionos.fr/digitalguide/sites-internet/developpement-web/sqlite/)
- [SQLite3 Cheat Sheet](https://opensource.com/sites/default/files/gated-content/cheat_sheet_sqlite_0.pdf)
- [SQL sur Jupyter notebook](https://ploomber.io/blog/sql-on-jupyter/)
- [SQLite3 avec Python](https://www.ionos.fr/digitalguide/sites-internet/developpement-web/sqlite3-avec-python/)

---

Bon apprentissage ! 🐉
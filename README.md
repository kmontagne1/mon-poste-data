# Mon poste de Data Analyst

Dépôt de validation de mon environnement de travail, réalisé par **Kilian Montagné**.

## Outils installés

| Outil | Version | Statut |
|---|---|---|
| Git / Git Bash | ... | OK |
| VS Code | ... | OK |
| Python | ... | OK |
| pandas | ... | OK |
| Notebook (Jupyter VS Code ou Colab) | ... | OK |
| MySQL Server | ... | OK |
| MySQL Workbench | ... | OK |
| Power BI Desktop | ... | OK |

## Structure du dépôt

- `donnees/` : fichier de ventes de Café Data (janvier 2026)
- `scripts/` : `hello.py` et `ventes.py`
- `notebooks/` : analyse exploratoire avec graphique
- `sql/` : requêtes MySQL
- `powerbi/` : rapport Power BI
- `captures/` : preuves de fonctionnement de chaque outil

## Lancer le projet

```bash
python -m venv .venv
source .venv/Scripts/activate
pip install -r requirements.txt
python scripts/ventes.py
```

## Résultat : chiffre d'affaires par produit

| Produit | CA (euros) |
|---|---|
| ... | ... |
| **Total** | **...** |

Le même résultat est obtenu en Python, dans le notebook, en SQL et dans Power BI.

## Captures

### Terminal CMD
![CMD](captures/01_cmd.png)

### Git Bash
![Git Bash](captures/02-gitbash.png)

### Dépôt GitHub
![GitHub](captures/03-github.png)

### Python : hello.py
![hello.py](captures/04_python_hello.png)

### Python : ventes.py
![ventes.py](captures/05_python_ventes.png)

### Notebook
![Notebook](captures/06_notebook.png)

### MySQL Workbench
![MySQL](captures/07_mysql.png)

### Power BI
![Power BI](captures/08_powerbi.png)

## Ce que j'ai appris / mes difficultés

- J'ai appris à installer différents logiciels et à m'en servir rapidement pour m'assurer de leur fonctionnement
- La seule difficulté était que je n'ai pas pu importer le csv sur workbench en faisant le plan A
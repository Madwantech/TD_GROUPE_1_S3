# TD3 de Groupe — Workflow KNIME (nettoyage de données)

Construire un workflow KNIME : charger un dataset, renommer les colonnes, filtrer les valeurs manquantes, exporter.

- Cours : Data Mining & KDD — Séance 3 (Master 1)
- Université Kofi Annan de Guinée — Faculté des Sciences Informatiques
- Travail Dirigé de Groupe (3-4 étudiants) — contribue au Projet
- Groupe : G1 (à ajuster : 3-4 membres réels)
- Outil : KNIME Analytics Platform (gratuit)
- Livrable : capture d'écran du workflow KNIME + fichier CSV exporté
- Deadline : Mercredi 20 mai 23h59

## Le workflow

```
CSV Reader  ->  Column Rename  ->  Row Filter  ->  CSV Writer
 (charger)      (renommer FR)     (sans NA)       (exporter)
```

Voir l'image `workflow_knime.png`.

## Fichiers de ce dépôt

- `ventes_brutes.csv` : dataset d'entraînement (20 lignes, colonnes en anglais, quelques valeurs manquantes).
- `ventes_nettoyees.csv` : résultat attendu après le workflow (14 lignes, colonnes en français).
- `workflow_knime.png` : schéma du workflow.
- (à ajouter) `capture_workflow_knime.png` : votre capture d'écran KNIME réelle.

## Étapes dans KNIME

1. **Installer KNIME** : knime.com/downloads -> KNIME Analytics Platform. Créer un nouveau workflow (TD3_Groupe1).
2. **CSV Reader** : charger `ventes_brutes.csv` (cocher l'en-tête, séparateur virgule) -> Execute.
3. **Column Rename** : renommer les colonnes en français (voir tableau ci-dessous) -> Execute.
4. **Row Filter** : exclure les lignes avec valeurs manquantes (option « is missing » / « only missing values »). Pour couvrir toutes les colonnes : enchaîner plusieurs Row Filter ou utiliser le node Missing Value -> Execute.
5. **CSV Writer** : exporter vers `ventes_nettoyees.csv` (cocher l'en-tête) -> Execute.
6. Vérifier que les 4 nodes sont verts, faire la **capture d'écran** du workflow, récupérer le CSV exporté.

## Renommage des colonnes

| Colonne d'origine (anglais) | Nouveau nom (français) |
|---|---|
| date | date_vente |
| product | produit |
| category | categorie |
| quantity | quantite |
| unit_price | prix_unitaire |
| amount | montant |
| customer_id | id_client |
| region | region |
| payment_method | mode_paiement |

## Résultat attendu

Sur le dataset d'entraînement : 20 lignes en entrée -> 14 lignes en sortie (6 lignes contenaient au moins une valeur manquante).

> Remplacer `ventes_brutes.csv` par le dataset réel fourni par le formateur et adapter les noms de colonnes si besoin.

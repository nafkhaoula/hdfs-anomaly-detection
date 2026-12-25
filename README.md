# Détection d'anomalies dans les logs HDFS

Autoencoder (PyTorch) comparé à un Isolation Forest, explications avec Gemini, dashboard Streamlit.
Données : HDFS, collection Loghub (fichiers prétraités).

## Résultats sur le test (86 260 blocs, dont 2 526 anomalies), obtenus dans le notebook Colab

| Modèle | Precision | Recall | F1 | Fausses alertes | Anomalies manquées |
|---|---|---|---|---|---|
| Autoencoder | 0.973 | 1.000 | 0.987 | 69 | 0 |
| Isolation Forest | 0.843 | 0.784 | 0.812 | 370 | 545 |

Limites : les seuils sont choisis avec les labels de validation ; l'Isolation Forest retenu est
entraîné sur tout le train, l'Autoencoder sur les blocs normaux ; les comptages d'événements ne
gardent pas leur ordre ; des vecteurs identiques peuvent exister dans le train et le test.

## Exécution (depuis la racine du projet)

Placer `anomaly_label.csv`, `Event_occurrence_matrix.csv` et `Event_traces.csv` dans `data/raw/`.

    pip install -r requirements.txt
    python -m src.preprocessing.create_sequences
    python -m src.models.train
    python -m src.models.predict
    python -m src.models.isolation_forest
    python -m src.evaluation.metrics
    python -m src.evaluation.visualization
    python -m src.ai.explanation
    streamlit run src/dashboard/app.py

Pour Gemini : copier `.env.example` en `.env` et y mettre sa clé. Ne jamais publier `.env`.

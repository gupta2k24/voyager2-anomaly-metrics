# voyager2-anomaly-metrics
# Voyager 2 Anomaly Metrics Reproducibility Repository  This repository contains the supplementary materials for  "Voyager 2 Plasma Wave Anomaly Detection Using Machine Learning”

### Files
- `ground_truth_events.xlsx` — published event windows from Krimigis 2019, Stone 2008, Jasinski 2025, Hosteaux 2022, Richardson 2003  
- `pws_anomaly_detections.xlsx` — model detections (timestamps + anomaly scores)  
- `evaluate_metrics.ipynb` — code to compute precision, recall, F1  
- `pws_detections_with_matches.xlsx` / `ground_truth_with_flags.xlsx` — output with match indicators  

All timestamps are UTC; tolerance = ±3 hours.  
Precision, recall, and F1 quantify detector performance.

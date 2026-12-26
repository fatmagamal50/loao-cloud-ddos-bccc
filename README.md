# Leave-One-Attack-Out Evaluation on BCCC-cPacket-Cloud-DDoS-2024

Code for the paper "Leave-One-Attack-Out Evaluation of Cloud DDoS Detection and the Role of the Suspicious Class".

## Dataset
BCCC-cPacket-Cloud-DDoS-2024 (Shafi et al., Information 2024, 15, 195).
The dataset is not included here. Download it from its official source and set the path at the top of the first notebook.

## Notebooks (run in this order)
1. `after_preprocessing.ipynb`: cleaning, 679,058 flows x 348 features.
2. `ddos_baseline_pp.ipynb`: leave-one-attack-out baseline (XGBoost, Random Forest, Isolation Forest).
3. `ddos_feature_selection_pp.ipynb`: correlation filter, feature-count sweep, suspicious-class modes, and the seen-versus-unseen comparison.
4. `ddos_ablation_ports.ipynb`: ablation without `src_port` and `dst_port`.

## Setup
- 17 folds, one per attack type; seeds 0, 1, 2 (51 folds in total).
- Training set subsampled to at most 100,000 flows (`MAX_TRAIN = 100000`).
- XGBoost: 100 trees, depth 6, learning rate 0.1. Random Forest: 40 trees. Isolation Forest: 100 trees, trained on benign flows only.
- Developed and run on Google Colab.

## License
MIT

# Cross-Paradigm Knowledge Distillation: Bidirectional Transfer Between Random Forests and Deep Neural Networks

This repository contains the complete dataset and analysis code for the paper:

**"Cross-Paradigm Knowledge Distillation: A Comprehensive Study of Bidirectional Transfer Between Random Forests and Deep Neural Networks for Big Data Applications"**

## 📊 Dataset Overview

This repository provides comprehensive analysis of **bidirectional knowledge transfer** between **Random Forest (RF)** and **Deep Neural Network (DNN/MLP)** paradigms. Through systematic evaluation of cross-paradigm distillation methods, we reveal fundamental insights into knowledge transfer across different machine learning architectures.

### Key Findings

- **Bidirectional Transfer**: Successful knowledge distillation in both directions (RF→DNN and DNN→RF)
- **Multiple Transfer Methods**: Probability matching, feature alignment, decision boundary, and ensemble guidance
- **Cross-Paradigm Compatibility**: Paradigm compatibility scores ranging from 0.75 to 0.80
- **Performance Preservation**: Student models achieve high teacher-student agreement (94.7%+) and confidence correlation (67-82%)
- **Big Data Applications**: Comprehensive evaluation across multiple datasets (breast_cancer, digits, synthetic)

## 🗂️ Repository Structure

```
cross-paradigm-knowledge-distillation/
├── data/
│   ├── raw/                    # Original analysis data
│   │   ├── cross_paradigm_knowledge_distillation_results.xlsx
│   │   ├── comprehensive_ieee_evaluation_1754999922.json
│   │   └── experiments/
│   │       ├── rf_to_mlp/      # Random Forest → MLP experiments
│   │       ├── mlp_to_rf/      # MLP → Random Forest experiments
│   │       ├── rf_to_dnn/      # Random Forest → DNN experiments
│   │       └── dnn_to_rf/      # DNN → Random Forest experiments
│   └── processed/              # Cleaned and processed data
├── results/                    # Analysis results and outputs
├── figures/                    # Generated visualizations
├── paper/                      # Paper manuscript
├── scripts/                    # Analysis and visualization scripts
└── README.md                   # This file
```

## 🔄 Transfer Directions

### RF → MLP/DNN (Tree-Based → Neural)
- **Teacher Paradigm**: Tree-based (Random Forest)
- **Student Paradigm**: Neural (MLP/DNN)
- **Knowledge Types**: Probabilities, feature importance, leaf indices
- **Methods**: Probability matching, feature alignment, decision boundary

### MLP/DNN → RF (Neural → Tree-Based)
- **Teacher Paradigm**: Neural (MLP/DNN)
- **Student Paradigm**: Tree-based (Random Forest)
- **Knowledge Types**: Probabilities, hidden activations
- **Methods**: Feature alignment, ensemble guidance, probability matching

## 🎯 Cross-Paradigm Methods

### 1. Probability Matching
Matches probability distributions between teacher and student models.

### 2. Feature Alignment
Aligns feature representations across paradigms using feature importance and hidden activations.

### 3. Decision Boundary
Transfers decision boundary knowledge from teacher to student.

### 4. Ensemble Guidance
Uses ensemble methods to guide knowledge transfer across paradigms.

## 📈 Key Metrics

- **Accuracy**: Classification accuracy of teacher and student models
- **F1 Score**: Weighted and macro F1 scores
- **ROC-AUC**: Area under the ROC curve
- **PR-AUC**: Area under the Precision-Recall curve
- **KL Divergence**: Kullback-Leibler divergence between teacher and student predictions
- **Teacher-Student Agreement**: Percentage of samples where teacher and student agree
- **Confidence Correlation**: Correlation between teacher and student confidence scores
- **Paradigm Compatibility Score**: Measure of compatibility between paradigms (0.75-0.80)

## 🔬 Experimental Results

### Example: RF → MLP (Probability Matching)
- **Teacher Accuracy**: 95.61%
- **Student Accuracy**: 95.61%
- **Teacher-Student Agreement**: 94.74%
- **Confidence Correlation**: 82.17%
- **Paradigm Compatibility**: 0.80

### Example: MLP → RF (Feature Alignment)
- **Teacher Accuracy**: 95.61%
- **Student Accuracy**: 95.61%
- **Teacher-Student Agreement**: 94.74%
- **Confidence Correlation**: 67.82%
- **Paradigm Compatibility**: 0.75

## 📊 Datasets

- **Breast Cancer**: Binary classification (569 samples, 30 features)
- **Digits**: Multi-class classification
- **Synthetic**: Various synthetic datasets (big/medium/small variants)

## 🚀 Usage

### Loading the Data
```python
import pandas as pd
import json

# Load Excel results
results_df = pd.read_excel('data/raw/cross_paradigm_knowledge_distillation_results.xlsx')

# Load comprehensive evaluation
with open('data/raw/comprehensive_ieee_evaluation_1754999922.json') as f:
    evaluation_data = json.load(f)

# Load specific experiment
with open('data/raw/experiments/rf_to_mlp/example_rf_to_mlp_probability_matching.json') as f:
    experiment = json.load(f)
```

## 📋 Key Findings

1. **Successful Bidirectional Transfer**: Knowledge can be effectively transferred in both RF→DNN and DNN→RF directions
2. **High Agreement Rates**: Student models achieve 94.7%+ agreement with teachers
3. **Paradigm Compatibility**: Compatibility scores indicate feasibility of cross-paradigm transfer
4. **Method Effectiveness**: Different methods (probability matching, feature alignment) show varying effectiveness
5. **Performance Preservation**: Student models maintain high performance while being more efficient

## 🔗 Citation

If you use this dataset in your research, please cite:

```bibtex
@article{cross2024paradigm,
  title={Cross-Paradigm Knowledge Distillation: A Comprehensive Study of Bidirectional Transfer Between Random Forests and Deep Neural Networks for Big Data Applications},
  journal={arXiv preprint},
  year={2024}
}
```

## 📄 License

This dataset is released under the MIT License. See LICENSE file for details.

## 🤝 Contributing

We welcome contributions to extend this analysis:
- Additional transfer methods
- New model paradigms
- Extended datasets
- Optimization strategies

## 📞 Contact

For questions about this dataset, please open an issue in this repository.

## 🙏 Acknowledgments

Special thanks to:
- Open-source machine learning community
- Scikit-learn and PyTorch frameworks
- Research community for knowledge distillation innovations

---

**This comprehensive study demonstrates the feasibility and effectiveness of bidirectional knowledge transfer between tree-based and neural network paradigms, providing critical insights for big data applications.**

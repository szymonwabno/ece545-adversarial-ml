# ECE 545: Adversarial Machine Learning on Traffic Sign Classifiers

Attack and defense pipeline evaluating a fine-tuned ResNet-18 on the German Traffic Sign Recognition Benchmark (GTSRB).

## Structure
- `notebooks/`: Original Google Colab notebook
- `src/`: Python implementation
- `models/`: Saved baseline model, adversarially trained model, and universal digital sticker
- `results/`: Accuracy curves and visual attack/defense comparisons

## Key Results
- **Clean Accuracy:** 94.62% overall (99.63% Stop Signs)
- **PGD (eps=8/255):** Baseline ~8% | Gaussian Blur ~22% | Fast Adv. Training ~43%
- **Universal Sticker (200 Stop Signs):** Baseline 0% | Gaussian Blur 3.5% | Fast Adv. Training 59%
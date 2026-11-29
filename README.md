# ResNet-18 Data-Efficiency Study on CIFAR-10

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Sayed-Tayyaba/resnet-data-efficiency-cifar10/blob/main/ResNet_Data_Efficiency_CIFAR10.ipynb)

An experimental computer vision research project investigating the relationship between labeled training data availability and pretrained convolutional neural network performance under computational constraints.

## Research Motivation

Deep learning models typically require substantial amounts of labeled training data and computational resources. However, acquiring annotated datasets and accessing high-performance hardware can be challenging.

This project investigates how pretrained convolutional neural networks can be adapted to image classification tasks using limited labeled data and CPU-based computation.

## Research Question

How does the availability of labeled training data influence the classification performance of a pretrained ResNet-18 model on CIFAR-10?

## Research Objectives

- Investigate data efficiency in pretrained convolutional neural networks.
- Evaluate classification performance under limited training-data conditions.
- Implement computationally efficient transfer learning.
- Investigate classification errors through quantitative and visual analysis.
- Establish a reproducible experimental pipeline.

## Dataset

CIFAR-10 consists of 60,000 color images distributed across 10 categories:

Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship and Truck.

![Dataset Samples](dataset_samples.png)

## Experimental Methodology

| Parameter | Configuration |
|---|---|
| Model | ResNet-18 |
| Pretrained weights | ImageNet |
| Dataset | CIFAR-10 |
| Learning approach | Transfer learning |
| Feature extractor | Frozen pretrained backbone |
| Classifier | Linear classification layer |
| Training sizes | 250, 1,000 and 3,000 |
| Testing images | 1,000 |
| Epochs | 1 |
| Batch size | 64 |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Random seed | 42 |
| Input resolution | 96 × 96 |
| Hardware | CPU |
| Environment | Google Colab |

## System Architecture

The experimental pipeline consists of:

1. Dataset acquisition and preprocessing.
2. Pretrained ResNet-18 feature extraction.
3. Generation of 512-dimensional image feature vectors.
4. Feature caching and reuse across experimental conditions.
5. Linear classifier training.
6. Performance evaluation.
7. Classification error analysis.

## Computational Optimization

Instead of repeatedly extracting image features for each experiment, the pretrained ResNet-18 backbone extracts features once.

The extracted features are reused across all three training-data configurations.

This reduces redundant computation and enables experimentation without GPU acceleration.

## Experimental Results

| Metric | Result |
|---|---|
| Accuracy with 250 training images | 20.70% |
| Accuracy with 3,000 training images | 72.00% |
| Macro F1 with 3,000 training images | 71.65% |
| Accuracy improvement | 51.30 percentage points |
| Total feature extraction time | 69.54 seconds |
| Correctly classified test images | 720 |
| Misclassified test images | 280 |

Complete experimental results are available in `experiment_results.csv`.

## Performance Visualization

![Data Efficiency](data_efficiency.png)

## Computational Performance

![Training Time](training_time.png)

Classifier training time is measured separately from the shared feature extraction stage.

The total feature extraction time for 3,000 training images and 1,000 testing images was 69.54 seconds.

## Confusion Matrix

![Confusion Matrix](confusion_matrix.png)

The confusion matrix illustrates classification performance across all ten CIFAR-10 categories for the classifier trained on 3,000 images.

## Visual Error Analysis

![Misclassified Images](misclassified_images.png)

Examples of classification errors include confusion between trucks and automobiles, cats and dogs, and horses and deer.

These examples motivate further investigation into the model's ability to distinguish visually similar categories.

## Key Findings

- Increasing the training dataset from 250 to 3,000 images improved classification accuracy by 51.30 percentage points.
- The pretrained model achieved 72% accuracy using a frozen feature extractor and a linear classifier.
- The model achieved a Macro F1 score of 71.65% with 3,000 training examples.
- Feature caching enabled CPU-based experimentation without repeated backbone computation.
- Classification errors highlight opportunities for improving feature representation and class discrimination.

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## How to Run

1. Clone or download this repository.
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Open `ResNet_Data_Efficiency_CIFAR10.ipynb` in Google Colab or Jupyter Notebook.
4. Run the notebook cells.
5. Review the generated experimental results and visualizations.

GPU acceleration is optional.

## Real-World Applications

- Resource-constrained computer vision
- Low-resource image classification
- Edge AI systems
- Efficient machine learning experimentation
- Transfer learning with limited annotated datasets

## Research Limitations

- Experiments use a single random seed.
- Classifiers are trained for only one epoch.
- Evaluation uses a subset of the CIFAR-10 test dataset.
- The pretrained backbone remains frozen.
- Images are resized to 96 × 96 pixels.
- Larger training subsets receive more optimization steps.
- Classifier training time excludes shared feature extraction.
- Results are preliminary and require further validation.

## Future Research Directions

- Evaluate performance across multiple random seeds.
- Compare ResNet-18 with MobileNet and EfficientNet.
- Investigate partial and full fine-tuning.
- Evaluate active learning strategies.
- Compare performance under equal optimization budgets.
- Investigate deployment on resource-constrained edge devices.
- Evaluate generalization across additional image datasets.

## Conclusion

This preliminary study demonstrates the potential of pretrained convolutional neural networks for image classification under limited labeled data and computational resources.

The observed improvement from 20.70% to 72.00% accuracy highlights the importance of labeled data availability, while feature caching provides a practical approach to reducing redundant computation.

The findings motivate further investigation into data-efficient and computationally efficient deep learning.

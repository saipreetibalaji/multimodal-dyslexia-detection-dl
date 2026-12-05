# 🧠 Multimodal Dyslexia Detection Using Deep Learning

## Overview

Dyslexia is a learning difference that can affect an individual's reading, writing and language-processing abilities. Identifying potential indicators at an early stage can help support timely assessment and appropriate educational interventions.

This project explores the application of deep learning techniques to identify dyslexia-related patterns through two modalities: handwritten character patterns and speech signals.

The implementation focuses on CNN-based feature extraction and classification for handwriting analysis, alongside GAN-based synthetic data generation to study the effect of data augmentation. A separate speech-processing pipeline explores audio feature extraction using Mel-spectrograms and CNN-based classification.

## Key Components

### 1. Handwriting Analysis Using CNN

- Processes handwritten character images for pattern identification.
- Uses YOLO-annotated character-level data for classification.
- Implements binary classification to distinguish normal characters from reversed characters.
- Evaluates model performance using classification metrics, including the F1-score.
- Achieved an approximately 83% F1-score in the reported baseline experiment.

### 2. GAN-Based Data Augmentation

- Explores Generative Adversarial Networks (GANs) for generating synthetic handwriting samples.
- Trains the generator using reversal-class handwriting images.
- Investigates the impact of synthetic samples on class balancing.
- Compares experimental settings involving balanced and imbalanced datasets.

**Key observations:**
- Synthetic augmentation did not produce significant improvements in the balanced-data experiments.
- The impact of GAN-generated samples was limited in the evaluated imbalanced setting.
- Dataset quality, diversity and distribution play an important role in classification performance.

### 3. Speech Signal Processing

- Explores speech-based feature extraction as a complementary modality.
- Converts audio recordings into Mel-spectrogram representations.
- Investigates CNN-based approaches for processing extracted audio features.
- Uses the TORGO dataset for exploratory speech-processing experiments.

The speech component is an exploratory implementation, with its integration into the handwriting-based pipeline remaining part of the project's future development.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | PyTorch |
| Image Processing | OpenCV |
| Audio Processing | Librosa |
| Data Handling | NumPy |
| Visualization | Matplotlib |
| Dataset Access | Hugging Face Datasets |
| Generative Models | GAN |

## Repository Structure

```text
multimodal-dyslexia-detection/
│
├── results/
│
├── DL_endsem4.py
├── DL_pretrained.py
├── shared_classifier.py
│
└── README.md
```

- `DL_endsem4.py` – Deep learning implementation and experimental pipeline.
- `DL_pretrained.py` – Pretrained-model-based implementation.
- `shared_classifier.py` – Shared classification components.
- `results/` – Experimental outputs and generated results.

## Experimental Findings

The experiments provide insights into the application of deep learning for handwriting-based pattern classification.

Some of the key observations include:

- CNN-based approaches can learn visual patterns from handwritten character images.
- Class distribution and data preparation influence classification performance.
- GAN-based augmentation does not necessarily improve results in every dataset setting.
- The availability of representative training samples is important when evaluating synthetic data generation techniques.

## Datasets and Important Considerations

The project uses different data sources for its experimental components:

- **Handwriting Dataset:** Synthetic handwriting samples with character-level annotations, used for studying normal and reversed character patterns.
- **Speech Dataset:** TORGO, which contains dysarthric speech recordings.

**Important distinction:** Dysarthria and dyslexia are different conditions. TORGO is used as an exploratory speech-data source and should not be interpreted as a dyslexia-specific dataset.

The current experiments are intended for research and educational purposes. The system is not a clinically validated dyslexia screening or diagnostic tool.

## Future Scope

Potential extensions to this work include:

- Integrating handwriting and speech representations into a unified multimodal learning framework.
- Exploring early and late feature-fusion strategies.
- Investigating attention-based architectures for multimodal feature learning.
- Evaluating the approach using real-world, dyslexia-specific datasets.
- Improving generalization through more diverse and representative training data.

## Acknowledgements

- Hugging Face Datasets
- TORGO Speech Dataset
- Open-source deep learning community

This project was developed collaboratively as part of an academic deep learning course project.

For the original team repository and implementation, refer to [Multimodal Dyslexia Detection](https://github.com/JosheniKS23/multimodal-dyslexia-detection_DL).

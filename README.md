# Skin Cancer Classification with Deep Learning

A machine learning project for classifying skin lesions using the HAM10000 dataset and deep learning techniques with TensorFlow/Keras.

## 📋 Project Overview

This project implements a deep learning model to classify different types of skin lesions using dermoscopic images. The model is trained on the HAM10000 dataset, which contains over 10,000 dermatoscopic images of common pigmented skin lesions.

### Skin Lesion Types Classified:
- **nv** - Melanocytic nevi (moles)
- **mel** - Melanoma
- **bkl** - Benign keratosis-like lesions
- **bcc** - Basal cell carcinoma
- **akiec** - Actinic keratoses and intraepithelial carcinoma
- **vasc** - Vascular lesions
- **df** - Dermatofibroma

## 🚀 Features

- **Data Exploration**: Comprehensive analysis of the HAM10000 dataset
- **Class Distribution Analysis**: Understanding dataset imbalance
- **Deep Learning Model**: EfficientNetB0-based architecture for image classification
- **Data Augmentation**: Image preprocessing and augmentation techniques
- **Model Evaluation**: Performance metrics and visualization
- **GPU Support**: Optimized for NVIDIA Tesla T4 GPU training

## 🛠️ Technologies Used

- **Python 3.12**
- **TensorFlow 2.19.0**
- **Keras** - Deep learning framework
- **EfficientNetB0** - Pre-trained model for transfer learning
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Matplotlib & Seaborn** - Data visualization
- **PIL (Pillow)** - Image processing
- **Scikit-learn** - Machine learning utilities

## 📊 Dataset

The project uses the **HAM10000** (Human Against Machine with 10000 training images) dataset:
- **Total Images**: 10,015 dermoscopic images
- **Image Format**: Various sizes, preprocessed for model input
- **Metadata**: Includes diagnosis, patient demographics, and lesion location
- **Source**: Available on Kaggle

### Dataset Distribution:
- Melanocytic nevi (nv): 6,705 images
- Melanoma (mel): 1,113 images  
- Benign keratosis (bkl): 1,099 images
- Basal cell carcinoma (bcc): 514 images
- Actinic keratoses (akiec): 327 images
- Vascular lesions (vasc): 142 images
- Dermatofibroma (df): 115 images

## 🏗️ Project Structure

```
├── medskinf.ipynb          # Main Jupyter notebook with complete implementation
├── README.md               # Project documentation
└── data/                   # Dataset directory (not included in repo)
    ├── HAM10000_metadata.csv
    └── images/
```

## 🔧 Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/[your-username]/skin-cancer-classification.git
   cd skin-cancer-classification
   ```

2. **Install required packages**:
   ```bash
   pip install tensorflow pandas numpy matplotlib seaborn pillow scikit-learn
   ```

3. **Download the HAM10000 dataset**:
   - Visit [Kaggle HAM10000 Dataset](https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000)
   - Download and extract to `data/` directory

4. **Run the notebook**:
   ```bash
   jupyter notebook medskinf.ipynb
   ```

## 📈 Model Architecture

The model uses **EfficientNetB0** as the base architecture with:
- Transfer learning from ImageNet weights
- Custom classification head for 7-class skin lesion classification
- Data augmentation for improved generalization
- Class weight balancing to handle dataset imbalance

### Key Components:
- **Image Preprocessing**: Resizing, normalization, and augmentation
- **Base Model**: EfficientNetB0 (frozen/fine-tuned layers)
- **Classification Head**: Dense layers with dropout for regularization
- **Callbacks**: Early stopping, learning rate reduction, model checkpointing

## 📊 Results & Performance

The model achieves competitive performance on skin lesion classification:
- Detailed performance metrics available in the notebook
- Confusion matrix and classification reports
- ROC curves and AUC scores for each class
- Visualization of model predictions

## 🔬 Medical Disclaimer

**Important**: This project is for educational and research purposes only. It should not be used for actual medical diagnosis or treatment decisions. Always consult qualified healthcare professionals for medical advice.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- HAM10000 dataset creators and contributors
- TensorFlow and Keras development teams
- EfficientNet architecture developers
- Kaggle for hosting the dataset

## 📧 Contact

For questions or collaboration opportunities, please reach out through GitHub issues or [your-email@example.com].

---

**Note**: This project demonstrates the application of deep learning in medical image analysis and serves as a learning resource for computer vision in healthcare applications.
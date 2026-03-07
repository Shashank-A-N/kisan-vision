# 🌾 Kisan Vision

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Deep%20Learning-Enabled-orange?style=for-the-badge&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
  <img src="https://img.shields.io/github/stars/Shashank-A-N/kisan-vision?style=for-the-badge" />
  <img src="https://img.shields.io/github/forks/Shashank-A-N/kisan-vision?style=for-the-badge" />
  <img src="https://img.shields.io/github/issues/Shashank-A-N/kisan-vision?style=for-the-badge" />
</p>

<p align="center">
  <strong>AI-powered crop disease detection & plant health analysis for Indian farmers 🇮🇳</strong><br/>
  Upload an image of your crop leaf → Get instant disease diagnosis & treatment recommendations.
</p>

<p align="center">
  <img src="https://via.placeholder.com/850x350.png?text=🌿+Kisan+Vision+—+Healthy+vs+Diseased+Leaf+Demo" alt="Kisan Vision Banner" width="85%"/>
</p>

---

## 📋 Table of Contents

- [🌟 About the Project](#-about-the-project)
- [✨ Features](#-features)
- [🛠️ Tech Stack](#️-tech-stack)
- [📦 Installation](#-installation)
- [🚀 Usage](#-usage)
- [📊 Model Details](#-model-details)
- [📁 Project Structure](#-project-structure)
- [📸 Screenshots](#-screenshots)
- [🗺️ Roadmap](#️-roadmap)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Contact](#-contact)

---

## 🌟 About the Project

**Kisan Vision** is an intelligent agricultural assistant that leverages **computer vision** and **deep learning** to help farmers identify crop diseases early, minimize crop losses, and make informed decisions — all from a simple photograph of a plant leaf.

> 🌱 *"Empowering farmers with the power of AI — one leaf at a time."*

### 🎯 Problem Statement

- Indian farmers lose **15–25% of crop yield** annually due to plant diseases.
- Most farmers lack access to agricultural experts for timely diagnosis.
- Early detection can prevent widespread crop damage and financial loss.

### 💡 Solution

Kisan Vision provides an **accessible, fast, and accurate** AI tool that:
1. Accepts an image of a crop/plant leaf.
2. Classifies the disease (if any) using a trained deep learning model.
3. Provides **treatment suggestions** and **preventive measures**.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🔍 **Disease Detection** | Identify diseases from leaf images with high accuracy |
| 🌿 **Multi-Crop Support** | Works with crops like Tomato, Potato, Corn, Rice, Wheat, etc. |
| 📊 **Confidence Score** | Displays prediction confidence percentage |
| 💊 **Treatment Suggestions** | Get recommended remedies for detected diseases |
| 📱 **User-Friendly Interface** | Simple web UI — upload & get results instantly |
| ⚡ **Real-Time Predictions** | Fast inference powered by optimized deep learning models |
| 🌐 **Accessible** | Works on any device with a browser |
| 🏷️ **Healthy vs Diseased** | Distinguishes healthy plants from diseased ones |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Language** | Python 3.8+ |
| **Deep Learning** | TensorFlow / Keras / PyTorch |
| **Model Architecture** | CNN / ResNet / MobileNet / EfficientNet |
| **Image Processing** | OpenCV, Pillow |
| **Web Framework** | Streamlit / Flask / Gradio |
| **Dataset** | PlantVillage / Custom Dataset |
| **Visualization** | Matplotlib, Seaborn |
| **Deployment** | Streamlit Cloud / Heroku / Render |

> ⚠️ *Update this table to reflect the actual technologies used in your project.*

---

## 📦 Installation

### Prerequisites

- **Python 3.8+**
- **pip** package manager
- **Git**

### Steps

1. **Clone the repository**

   ```bash
   git clone https://github.com/Shashank-A-N/kisan-vision.git
   cd kisan-vision
   ```

2. **Create a virtual environment** *(recommended)*

   ```bash
   python -m venv venv
   source venv/bin/activate        # Linux / macOS
   venv\Scripts\activate           # Windows
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Download the trained model** *(if not included in the repo)*

   ```bash
   # Example: Download model weights
   # Place the .h5 / .pth / .pkl file in the models/ directory
   ```

---

## 🚀 Usage

### 🖥️ Run the Web Application

```bash
# If using Streamlit
streamlit run app.py

# If using Flask
python app.py

# If using Gradio
python app.py
```

Then open your browser and navigate to:
- **Streamlit:** `http://localhost:8501`
- **Flask:** `http://localhost:5000`
- **Gradio:** `http://localhost:7860`

### 📷 How to Use

1. Open the web application in your browser.
2. **Upload** a clear image of a crop/plant leaf.
3. Click **"Predict"** or **"Analyze"**.
4. View the **disease name**, **confidence score**, and **treatment recommendations**.

### 🐍 Python API (Programmatic Use)

```python
from model import predict_disease
from PIL import Image

# Load image
image = Image.open("test_leaf.jpg")

# Predict
result = predict_disease(image)

print(f"Disease: {result['disease']}")
print(f"Confidence: {result['confidence']:.2f}%")
print(f"Treatment: {result['treatment']}")
```

---

## 📊 Model Details

| Parameter | Details |
|-----------|---------|
| **Architecture** | CNN / ResNet50 / MobileNetV2 / EfficientNet *(update)* |
| **Dataset** | PlantVillage Dataset (~54,000 images) |
| **Number of Classes** | 38 *(update with actual count)* |
| **Input Size** | 224 × 224 × 3 |
| **Training Accuracy** | ~96% *(update)* |
| **Validation Accuracy** | ~94% *(update)* |
| **Optimizer** | Adam |
| **Loss Function** | Categorical Cross-Entropy |

### 🌾 Supported Crops & Diseases *(example list — update accordingly)*

<details>
<summary>Click to expand full list</summary>

| Crop | Diseases Detected |
|------|-------------------|
| 🍅 Tomato | Early Blight, Late Blight, Leaf Mold, Septoria Leaf Spot, Mosaic Virus, Healthy |
| 🥔 Potato | Early Blight, Late Blight, Healthy |
| 🌽 Corn (Maize) | Common Rust, Northern Leaf Blight, Gray Leaf Spot, Healthy |
| 🍇 Grape | Black Rot, Esca, Leaf Blight, Healthy |
| 🍎 Apple | Apple Scab, Black Rot, Cedar Apple Rust, Healthy |
| 🍊 Orange | Citrus Greening (Huanglongbing) |
| 🫑 Pepper (Bell) | Bacterial Spot, Healthy |
| 🍓 Strawberry | Leaf Scorch, Healthy |
| 🍑 Peach | Bacterial Spot, Healthy |
| 🌿 Rice | Blast, Brown Spot, Leaf Smut, Healthy |

</details>

### 📈 Training Curves

<p align="center">
  <img src="https://via.placeholder.com/400x300.png?text=Accuracy+Curve" alt="Accuracy" width="45%"/>
  <img src="https://via.placeholder.com/400x300.png?text=Loss+Curve" alt="Loss" width="45%"/>
</p>

> *Replace with actual training/validation accuracy & loss plots.*

---

## 📁 Project Structure

```
kisan-vision/
│
├── dataset/                    # Training & testing data
│   ├── train/
│   └── test/
│
├── models/                     # Saved model weights
│   └── kisan_model.h5          # Trained model file
│
├── static/                     # Static assets (CSS, JS, images)
├── templates/                  # HTML templates (Flask)
│
├── notebooks/                  # Jupyter notebooks for EDA & training
│   └── training.ipynb
│
├── utils/                      # Utility/helper functions
│   ├── preprocess.py
│   └── predict.py
│
├── app.py                      # Main application entry point
├── model.py                    # Model loading & prediction logic
├── train.py                    # Model training script
├── requirements.txt            # Python dependencies
├── README.md                   # Project documentation
└── LICENSE                     # License file
```

> **Note:** Update this structure to match your actual repository layout.

---

## 📸 Screenshots

<p align="center">
  <em>Add your own screenshots or demo GIFs below!</em>
</p>

<!-- Example layout — replace placeholders with real images -->

| Home Page | Upload & Predict | Results |
|:---------:|:----------------:|:-------:|
| ![Home](https://via.placeholder.com/280x200.png?text=Home+Page) | ![Upload](https://via.placeholder.com/280x200.png?text=Upload+Leaf) | ![Result](https://via.placeholder.com/280x200.png?text=Disease+Result) |

<!--
### Demo GIF
<p align="center">
  <img src="screenshots/demo.gif" alt="Kisan Vision Demo" width="80%"/>
</p>
-->

---

## 🗺️ Roadmap

- [x] Build & train CNN model for crop disease classification
- [x] Create web interface for image upload & prediction
- [ ] Add support for more Indian crops (Rice, Wheat, Sugarcane, Cotton)
- [ ] Multi-language support (Hindi, Kannada, Tamil, Telugu)
- [ ] Mobile app (Android) using TFLite / Flutter
- [ ] Real-time camera-based detection
- [ ] Integration with weather data for risk analysis
- [ ] Voice-based results for low-literacy users
- [ ] SMS/WhatsApp bot for farmers without smartphones
- [ ] Deploy on cloud (AWS / GCP / Streamlit Cloud)

---

## 🤝 Contributing

Contributions make the open-source community amazing! 🙌

### How to Contribute

1. **Fork** the repository
2. **Create** your feature branch
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. **Commit** your changes
   ```bash
   git commit -m "Add: AmazingFeature"
   ```
4. **Push** to the branch
   ```bash
   git push origin feature/AmazingFeature
   ```
5. **Open** a Pull Request

### 💡 Contribution Ideas

- 🐛 Bug fixes & code improvements
- 🌾 Add new crop/disease classes
- 🌐 Add multilingual support
- 📱 Build a mobile-friendly UI
- 📝 Improve documentation
- 🧪 Add unit tests
- 🐳 Add Docker support

---

## 🙏 Acknowledgements

- [PlantVillage Dataset](https://plantvillage.psu.edu/) — For the open-source plant disease dataset
- [TensorFlow](https://www.tensorflow.org/) / [PyTorch](https://pytorch.org/) — Deep learning frameworks
- [Streamlit](https://streamlit.io/) — For rapid web app development
- Open-source community ❤️

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## 📬 Contact

**Shashank A N**

- 🐙 GitHub: [@Shashank-A-N](https://github.com/Shashank-A-N)
<!-- - 💼 LinkedIn: [Your LinkedIn](https://linkedin.com/in/your-profile) -->
<!-- - 📧 Email: your.email@example.com -->

---

<p align="center">
  <img src="https://img.shields.io/badge/Made%20in-India%20🇮🇳-orange?style=for-the-badge" />
</p>

<p align="center">
  ⭐ <strong>If this project helped you, please give it a star!</strong> ⭐
</p>

<p align="center">
  Made with ❤️ by <a href="https://github.com/Shashank-A-N">Shashank A N</a> for Indian Farmers 🌾
</p>
```

---

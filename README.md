# 🌱 Plant Disease Detection Using Leaf Image Processing

### Smart Agriculture | Python | Computer Vision | Deep Learning

A machine-learning project that explores plant disease identification using leaf images through image processing and deep learning.

**Developed by:** Barnali Ray  
**University:** Brainware University  
**Project:** Project 4 – Smart Agriculture

---

## 📌 About the Project

Plant diseases can affect crop growth and agricultural production. Identifying visible symptoms at an early stage can help farmers understand possible plant health problems.

This project uses image processing and a MobileNetV2-based deep-learning model to analyse plant leaf images and predict their disease categories.

The system also examines leaf colour, texture and possible affected regions to provide additional information about the image.

## 🎯 Project Objectives

- Analyse plant leaf images using Python.
- Apply HSV colour segmentation to identify different leaf regions.
- Extract useful image features such as colour, texture and affected area.
- Use MobileNetV2 for plant disease classification.
- Evaluate the model using test images.
- Generate predictions for individual leaf images.

## ⚙️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| OpenCV | Image processing |
| TensorFlow | Deep-learning model |
| MobileNetV2 | Image classification |
| NumPy | Numerical operations |
| Pandas | Data handling |
| Matplotlib | Image and graph visualisation |
| Scikit-image | Texture feature extraction |

## 🔄 Project Workflow

1. **Image Input:** Load plant leaf images.
2. **Preprocessing:** Resize and prepare the images.
3. **HSV Segmentation:** Separate colour regions and possible lesion areas.
4. **Feature Extraction:** Calculate affected area, lesion count, colour and texture features.
5. **Model Training:** Train a MobileNetV2-based classification model.
6. **Prediction:** Predict the category of an uploaded leaf image.
7. **Result:** Display the predicted category, confidence and severity estimate.

## 🧠 Model Information

This project uses **MobileNetV2**, a pre-trained convolutional neural network.

The model uses transfer learning with ImageNet weights and is adapted for plant leaf image classification.

Training is performed in two stages:
- Training the newly added classification layers.
- Fine-tuning the final layers of MobileNetV2.

## 📊 Dataset and Results

The project uses the PlantVillage dataset.

- **Number of categories:** 38
- **Training images:** 7,858
- **Validation images:** 1,684
- **Testing images:** 1,685
- **Recorded test accuracy:** 90.74%

The model is evaluated using accuracy, a classification report and a confusion matrix.

*Note: These are the recorded results from the project notebook, not a newly performed training run.*

## 📷 Project Demonstration

The notebook includes visual outputs for:

- HSV colour segmentation.
- Leaf feature extraction.
- Training and validation accuracy and loss.
- Confusion matrix.
- Single-leaf disease prediction.

## 🚀 How to Run the Project

1. Open the project notebook from this repository.
2. Open it using Google Colab.
3. Connect the required dataset.
4. Run the notebook cells in order.
5. Wait for image processing and model training.
6. Upload a leaf image in the prediction section.
7. View the prediction and other generated results.

## 📁 Project Structure

```text
Plant-Disease-Detection/
│
├── Barnali_Ray_Porject_4(BWU_BCA_23_276).ipynb
│
└── README.md
```

## ⚠️ Limitations

- Prediction quality depends on image quality and training data.
- Unfamiliar backgrounds and lighting conditions may affect predictions.
- Similar disease symptoms may cause incorrect classification.
- Predictions should be confirmed by an agricultural expert before treatment decisions.

## 🔮 Future Improvements

- Test the system with more real-world field images.
- Improve performance under different lighting conditions.
- Explore additional plant disease datasets.
- Develop a user-friendly interface for farmers.
- Improve prediction reliability through further testing.

## 👩‍💻 Author

**Barnali Ray**  
Brainware University

Academic Project – Smart Agriculture

---

⭐ Thank you for visiting this project!

If you find this project useful for learning image processing and deep learning, feel free to explore the notebook.

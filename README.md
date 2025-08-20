# Handwritten Image Classification

This project uses a Convolutional Neural Network (CNN) to classify images into categories based on training data. It preprocesses images, trains a model, and allows predictions on new unseen images (Hindi Language Letters in this Case).

---

##  How to Run

### 1. Clone the repository
```bash
git clone KARSRV/Hindi-Language-Image-Classification
cd Hindi-Language-Image-Classification
```

### 2.Install dependencies
```bash
pip install tensorflow keras numpy matplotlib
```

### 3.Run the notebook
```bash
jupyter notebook
```

### 4.Run all Cells

### 5.Make predictions
```bash
result = predict_image("test_img.jpg", model, train_generator.class_indices)
print("Predicted class:", result)
```

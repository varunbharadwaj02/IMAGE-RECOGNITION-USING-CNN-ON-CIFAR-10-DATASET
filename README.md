# CIFAR-10 Image Recognition Using CNN

A deep learning project that uses a **Convolutional Neural Network (CNN)** built with TensorFlow and Keras to classify images from the CIFAR-10 dataset into 10 different categories.

## 📌 Project Overview

Image classification is a computer vision task that identifies the objects present in an image. In this project, a CNN is trained on the CIFAR-10 dataset to recognize objects such as airplanes, automobiles, birds, cats, deer, dogs, frogs, horses, ships, and trucks.

The model learns visual patterns from images through convolutional and pooling layers and predicts the most likely class for each input image.

## 🎯 Objectives

- Build a CNN model for image classification.
- Preprocess and normalize image data.
- Train the model using TensorFlow and Keras.
- Evaluate performance on unseen test images.
- Visualize sample images and model predictions.

## 🗂️ Dataset

This project uses the **CIFAR-10 dataset**, which contains 60,000 color images distributed across 10 classes.

| Dataset split | Number of images |
|---|---:|
| Training set | 50,000 |
| Test set | 10,000 |
| Image dimensions | 32 × 32 × 3 |
| Number of classes | 10 |

### Classes

Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, Truck.

The dataset is loaded directly through TensorFlow/Keras.

```python
from tensorflow.keras import datasets

(X_train, y_train), (X_test, y_test) = datasets.cifar10.load_data()
```

## 🛠️ Technologies Used

- **Python**
- **TensorFlow**
- **Keras**
- **NumPy**
- **Matplotlib**
- **Convolutional Neural Networks (CNN)**

## 🧠 Model Architecture

The Sequential CNN model consists of the following layers:

1. **Convolutional Layer:** 32 filters with a 3 × 3 kernel and ReLU activation.
2. **Max Pooling Layer:** Reduces spatial dimensions.
3. **Convolutional Layer:** 64 filters with a 3 × 3 kernel and ReLU activation.
4. **Max Pooling Layer:** Further reduces spatial dimensions.
5. **Flatten Layer:** Converts feature maps into a one-dimensional vector.
6. **Dense Layer:** 64 neurons with ReLU activation.
7. **Output Layer:** 10 neurons with Softmax activation for multiclass classification.

### Model Configuration

- **Optimizer:** Adam
- **Loss function:** Sparse Categorical Crossentropy
- **Evaluation metric:** Accuracy
- **Training epochs:** 10

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/varunbharadwaj02/IMAGE-RECOGNITION-USING-CNN-ON-CIFAR-10-DATASET.git
cd IMAGE-RECOGNITION-USING-CNN-ON-CIFAR-10-DATASET
```

Install the required libraries:

```bash
pip install tensorflow numpy matplotlib
```

## ▶️ How to Run

1. Open the project notebook in Jupyter Notebook or Google Colab.
2. Install the required dependencies.
3. Run the notebook cells in sequence.
4. Allow TensorFlow to download the CIFAR-10 dataset on the first run.
5. Train the CNN model and evaluate its performance.
6. View sample images and predicted classes.

## 📊 Results

The model was trained for 10 epochs. The following results were obtained in the recorded run:

| Metric | Result |
|---|---:|
| Final training accuracy | 80.50% |
| Test accuracy | 70.35% |
| Test loss | 0.9412 |

The model achieved **70.35% test accuracy** on unseen CIFAR-10 images. The difference between training and test accuracy suggests that further improvements, such as data augmentation, dropout, and hyperparameter tuning, could help improve generalization.

*Note: Results may vary depending on the training environment and configuration.*

## 🔍 Sample Predictions

The trained model outputs a probability distribution across the 10 classes. The class with the highest predicted probability is selected as the final prediction.

```python
y_pred = cnn.predict(X_test)
y_classes = [np.argmax(element) for element in y_pred]

print("Predicted class:", classes[y_classes[0]])
print("Actual class:", classes[y_test[0]])
```

## 🚀 Future Improvements

- Apply data augmentation to improve generalization.
- Add dropout and regularization.
- Experiment with deeper CNN architectures.
- Tune learning rates, batch sizes, and epochs.
- Generate a confusion matrix and classification report.
- Save the trained model for future inference.

## 📚 Learning Outcomes

- Understanding CNN architecture and image classification.
- Working with image datasets using TensorFlow/Keras.
- Implementing data normalization and preprocessing.
- Training and evaluating a deep learning model.
- Interpreting classification predictions and accuracy metrics.

## 👨‍💻 Author

**Varun Bharadwaj**

## 📄 License

This project is intended for educational and research purposes. Check the CIFAR-10 dataset's terms and the repository's license before redistribution or commercial use.

# 🧠 Convolutional Denoising Autoencoder (MNIST)

A Convolutional Denoising Autoencoder built in **TensorFlow / Keras** using the Functional API to remove Gaussian noise from `28x28` grayscale MNIST digits.

## 🔍 Overview
- **Input & Noise:** Normalized MNIST images (`[0.0, 1.0]`, shape `(28, 28, 1)`) corrupted with Gaussian noise (`noise_factor = 0.25`) and clipped to valid pixel bounds.
- **Architecture:** Encoder (`Conv2D` + `MaxPooling2D`) compressing spatial dimensions from `28x28` $\rightarrow$ `14x14` $\rightarrow$ `7x7` bottleneck (`16` filters), followed by a symmetric decoder (`Conv2D` + `UpSampling2D`) and `sigmoid` output layer (`12,193` total parameters)[cite: 2].
- **Training:** Compiled with `Adam` and `binary_crossentropy` loss against clean ground-truth targets.

## 📊 Results
- Successfully removes speckled Gaussian background noise while preserving digit strokes and structure (`0`–`9`)[cite: 4].
- Visualized side-by-side across **Noisy Input**, **Denoised Output**, and **Clean Target** rows[cite: 4].

## 🛠️ Tech Stack
- Python, NumPy, Matplotlib, TensorFlow / Keras, Google Colab

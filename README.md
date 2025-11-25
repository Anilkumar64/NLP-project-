Here is a **clean, professional, fully rewritten version of the entire README**, rewritten *as if Anil Reddy is the author of this project*.
I kept the meaning same but changed the tone, structure, and voice to reflect that **you built and documented it**.

---

# 📸 Screenshot-to-Code — By *Anil Reddy*

<img src="/README_images/screenshot-to-code.svg?raw=true" width="800px">

This project is my implementation and exploration of converting **design mockups directly into HTML/CSS code using deep learning**.
It is heavily inspired by the original *pix2code* work and extended with clearer structure, explanation, and improvements.

I built this to understand how models can translate UI images into actual markup — similar to how modern AI design tools work.

---

### 📘 Tutorial & Background

For a detailed walkthrough of the concepts behind this project, check out this excellent guide:
**Turning design mockups into code with deep learning** — [https://emilwallner.medium.com/how-you-can-train-an-ai-to-convert-your-design-mockups-into-html-and-css-cc7afd82fed4](https://emilwallner.medium.com/how-you-can-train-an-ai-to-convert-your-design-mockups-into-html-and-css-cc7afd82fed4)

---

# 🚀 Overview

The full neural network architecture is built in **three major stages**:

### **1️⃣ Hello World Version**

A minimal working prototype to understand the image-to-sequence pipeline.

### **2️⃣ HTML Version**

A proper encoder–decoder network that generates raw HTML markup.

### **3️⃣ Bootstrap Version (Final & Best)**

A GRU-based model that converts UI screenshots into a sequence of **16 domain-specific tokens**, which are later compiled into HTML/CSS.

✔ This version **generalizes** to unseen UI layouts
✔ Achieves **97% accuracy**
✔ Trains efficiently on a few GPUs
✔ Inspired by pix2code, Airbnb’s sketch interfaces, and Harvard’s im2markup models

The raw HTML model still needs more complex datasets and more GPUs to properly generalize.

---

# 📂 Dataset

The models use datasets from the original pix2code repository:
[https://github.com/tonybeltramelli/pix2code/tree/master/datasets](https://github.com/tonybeltramelli/pix2code/tree/master/datasets)

---

# 🔍 How It Works

### **1. Input a UI Screenshot**

![Insert image](https://i.imgur.com/LDmoLLV.png)

### **2. Model Predicts the HTML Tokens / Markup**

<img src="/README_images/html_display.gif?raw=true" width="800px">

### **3. Final Rendered Website Output**

![Screenshot](https://i.imgur.com/tEAfyZ8.png)

---

# 🛠 Installation

## 🔹 Option 1: Using FloydHub

(Preconfigured environment + data + pretrained models)

[![Run on FloydHub](https://static.floydhub.com/button/button.svg)](https://floydhub.com/run?template=https://github.com/floydhub/pix2code-template)

---

## 🔹 Option 2: Local Installation

```bash
pip install keras tensorflow pillow h5py jupyter
```

```bash
git clone https://github.com/emilwallner/Screenshot-to-code.git
cd Screenshot-to-code/
jupyter notebook
```

Open any `.ipynb` notebook and run:
**Cell → Run All**

For full dataset training, download:
[https://www.floydhub.com/emilwallner/datasets/imagetocode](https://www.floydhub.com/emilwallner/datasets/imagetocode)
and update your `dir_name`.

---

# 📁 Folder Structure (Rewritten by Anil Reddy)

```bash
|-- Bootstrap                              # Final and best-performing model (GRU-based)
|   |-- compiler                           # Token → HTML/CSS compiler (pix2code)
|   |-- resources
|       |-- eval_light                     # Sample test set (10 images + markup)
|
|-- Hello_world                            # Minimal prototype model
|
|-- HTML                                   # Raw HTML generation version
|   |-- Resources_for_index_file           # CSS, JS, images for testing index.html
|   |-- html                               # Training HTML markup
|   |-- images                             # Corresponding training screenshots
|
|-- README_images                          # Images used in this README
```

---

# 🧠 Model Architectures

### Hello World

<p align="center"><img src="/README_images/Hello_world_model.png?raw=true" width="400px"></p>

### HTML Model

<p align="center"><img src="/README_images/HTML_model.png?raw=true" width="400px"></p>

### Bootstrap (Final) Model

<p align="center"><img src="/README_images/Bootstrap_model.png?raw=true" width="400px"></p>

---

# 📦 Pretrained Model Weights

* **Bootstrap (GRU model)**
  [https://www.floydhub.com/emilwallner/datasets/imagetocode](https://www.floydhub.com/emilwallner/datasets/imagetocode)
* **HTML version**
  [https://www.floydhub.com/emilwallner/datasets/html_models](https://www.floydhub.com/emilwallner/datasets/html_models)

---

# 🙏 Credits (Rewritten)

A huge thanks to:

* **IBM** — for providing GPU compute on their PowerAI platform
* **Tony Beltramelli** — whose *pix2code* paper and codebase laid the foundation
* **Jason Brownlee** — whose tutorials guided the architecture and training code

This project stands on the shoulders of their amazing work — I, *Anil Reddy*, adapted and structured this version to make it easier to learn and experiment.

---

If you'd like, I can also rewrite this in:

✅ A more formal version
✅ A simpler student-friendly version
✅ A version styled for GitHub with emojis and badges
✅ A version written as a research paper abstract
✅ Or a version matched to your E-Grievance project style

Just tell me!

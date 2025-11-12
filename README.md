# 🎨 Style Transfer App

## 🧠 Overview

This project implements a **Neural Style Transfer** model that blends the **content of one image** with the **artistic style of another** using **Convolutional Neural Networks (CNNs)**.

The system extracts content and style representations using a **pretrained VGG-19** network, and optimizes an output image by minimizing a **total loss** combining both **content** and **style distances**.  
It’s wrapped in an **interactive Streamlit web application**, enabling users to **upload their own images** and generate stylized outputs in real time.  

The full application is **deployed on a DigitalOcean Ubuntu server** with **NGINX** configured as a **reverse proxy** for production stability and scalability.

---

## ⚙️ Features

✅ Real-time neural style transfer on custom images  
✅ Upload both content and style images through the web UI  
✅ Adjustable hyperparameters for customization  
✅ Fast inference using pretrained VGG-19  
✅ Interactive visualization with Streamlit  
✅ Deployed on **DigitalOcean + NGINX** for public access  

**🔗 Link App:** [http://165.232.129.108:8501](#) 

---

## 🧰 Tech Stack

| Component | Technology |
|------------|-------------|
| **Language** | Python 3.x |
| **Deep Learning Framework** | PyTorch |
| **Frontend / UI** | Streamlit |
| **Model Backbone** | Pretrained VGG-19 (ImageNet) |
| **Deployment** | DigitalOcean (Ubuntu) |
| **Reverse Proxy** | NGINX |
| **Environment Management** | Virtualenv |

---

## 🧩 How It Works

1. **Content & Style Image Upload** – Users upload two images:  
   - **Content image:** Provides structure and objects.  
   - **Style image:** Provides artistic patterns, colors, and textures.

2. **Feature Extraction** – The pretrained **VGG-19** model extracts:
   - **Content features** from deeper convolutional layers.  
   - **Style features** from multiple layers, computed as **Gram matrices**.

3. **Optimization** – The model iteratively updates a generated image to minimize the total loss:  
   - `Total Loss = α * Content Loss + β * Style Loss`  
   where `α` and `β` balance the influence of each component.

4. **Stylized Output** – The optimized image preserves the **content** structure while reflecting the **artistic style** of the reference image.

---


git clone https://github.com/huynhduongtien171003/Style-Transfer.git
cd Style-Transfer

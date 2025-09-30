# 🐦 Is It a Bird? – Image Classifier with Fastai  

This project builds a deep learning model to classify images as **bird** or **not bird** using the [Fastai](https://www.fast.ai/) library and PyTorch. The dataset is collected programmatically from DuckDuckGo image search, making it easy to replicate the workflow for any custom dataset.  

---

## 🔹 Project Overview
- Developed in **Kaggle Notebooks** with GPU acceleration.  
- Uses **ResNet18** as the CNN backbone via Fastai’s `vision_learner`.  
- End-to-end pipeline:
  1. Collect images with DuckDuckGo search  
  2. Clean and resize data  
  3. Train a classifier  
  4. Evaluate accuracy and export model  

---

## 📂 Repository Structure
.
├── is_it_a_bird.ipynb # Main notebook with code & outputs
├── export.pkl # Saved model (after training)
└── README.md # Project documentation


---

## 🚀 Tech Stack
- **Python 3**  
- **Fastai / PyTorch**  
- **DuckDuckGo Search API**  
- **Kaggle GPU environment**  

---

## 📊 Results
- Trained ResNet18 model for 3 epochs.  
- Achieved **~XX% accuracy** on the validation set.  
- Demonstrates the power of transfer learning with a small dataset.  

---

## 📎 Links
- 📓 [View the Kaggle Notebook](https://www.kaggle.com/code/sahilchawla971/is-it-a-bird)  
- 💻 [View on GitHub](https://github.com/chawla971/is-it-a-bird-classifier)  

---

## ✨ Future Improvements
- Experiment with deeper architectures (ResNet34, ResNet50).  
- Expand dataset with more diverse “not bird” categories.  
- Deploy the model as a simple web app (e.g., Streamlit or FastAPI).  

---

## 📝 License
This project is released under the MIT License. Feel free to use and adapt!  

> 📖 Built as part of the [fast.ai Practical Deep Learning for Coders](https://course.fast.ai/) course.


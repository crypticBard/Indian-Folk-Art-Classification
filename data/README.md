# 📂 Dataset Download Center

This project relies on two specific zip files hosted on Google Drive. You must download these files and place them in the **Project Root Directory** before running any notebooks.

## ⬇️ Download Links

### 1. Classification Dataset
**File Name:** `final_dataset.zip`
* **Description:** Contains the 7-class Indian Folk Art image dataset (Gond, Kalighat, Madhubani, etc.).
* **🔗 Link:** [**Download final_dataset.zip**](https://drive.google.com/file/d/18ENyWnV139fIWMWai2yAzvqkN7kesHKy/view?usp=sharing)

### 2. Object Detection Dataset
**File Name:** `kalighat_paintings_annotated.zip`
* **Description:** Contains images and labels specifically for YOLOv8 object detection on Kalighat paintings.
* **🔗 Link:** [**Download kalighat_paintings_annotated.zip**](https://drive.google.com/file/d/11T15ODFjsNnE63wt1IHxCbOPzMJaaZ3T/view?usp=sharing)

---

## ⚙️ Setup Instructions

1. **Download** both zip files using the links above.
2. **Move** them to the **Root Directory** of this repository (the folder that contains `notebooks/`, `docs/`, and the main `README.md`).
   * *Do NOT extract them manually inside this `data/` folder.*
3. **Run** any notebook in the `notebooks/` directory.
   * The scripts include code to automatically detect these zip files in the root and extract them into this `data/` folder structured correctly.

## ⚠️ Troubleshooting
* If the notebook says *"File not found"*, ensure the zip file names match exactly: `final_dataset.zip` and `kalighat_paintings_annotated.zip`.
* Ensure the files are in the **Root** folder, not inside `data/` or `notebooks/`.

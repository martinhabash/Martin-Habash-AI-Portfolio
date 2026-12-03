# ITAI 1378: Computer Vision and AI

Houston Community College, Applied AI and Robotics program, 2026.

This folder holds my work for the course: a final project that ships a working app, seven labs and assignments, and the reflections I wrote for them. The course took me from how a photo is stored as numbers to training and testing models that recognize what is in a photo.

## What I learned

- An image is a grid of numbers. Brightness, contrast, filters, and file formats all change those numbers.
- A classic classifier such as an SVM needs images turned into flat lists of numbers first. A neural network learns its own features.
- Transfer learning lets me start from a model trained on millions of photos and adapt it to a small dataset of my own.
- Classification says what is in a photo. Detection also says where. Segmentation gives the exact outline.
- A model must be tested on photos it never trained on, and its failures matter as much as its accuracy.

## Final project: EcoSort

A Streamlit app that takes a photo of a waste item and answers cardboard, glass, metal, paper, plastic, or trash, with a confidence score and a sorting tip. When the model is less than 60% sure, the app says "Not sure" and shows its best guess.

Repository with code, notebook, results, and slides: [ecosort-computer-vision](https://github.com/martinhabash/ecosort-computer-vision)

| | |
|---|---|
| Problem | People are unsure which bin an item belongs in. |
| Data | TrashNet, 2,527 photos in 6 classes, split 70/15/15 into train, validation, and test with a fixed random seed. |
| Model | MobileNetV2 pretrained on ImageNet, with a new classification head, trained in two stages. |
| Model choice | I trained two runs and picked the better one on the validation set only. The test set was used once. |
| Result | 83.2% accuracy on the 380 test photos. My goal was 85%, so I missed it. |
| Speed | 0.09 seconds per photo for the model, under 1 second in the app. The goal of under 2 seconds was met. |
| Weak spot | The trash class has only 137 photos and is the hardest. Shiny items are often called metal with high confidence. |

The project README explains the failures with real examples from the app.

## Labs and assignments

| Work | What I did | Key finding | Format |
|---|---|---|---|
| [A01 Jupyter Exploration](A01-Jupyter-Exploration) | Created a repository and a first notebook in Colab | Commits save changes. Code cells and text cells do different jobs. | Report and [repository](https://github.com/martinhabash/jupyter-exploration) |
| [A02 Image Processing Adventure Quest](A02-Image-Processing-Adventure-Quest) | Compared JPEG, PNG, BMP, and TIFF | No format is best for everything. It depends on the use. | Reflection |
| [L01 Computer Vision in Autonomous Vehicles](L01-Computer-Vision-in-Autonomous-Vehicles) | Wrote about cameras, LiDAR, and radar in self-driving cars | The capture, preprocess, model, interpret, and act pipeline applies to cars. Weather and privacy are the main risks. | Paper |
| [L02 Image Processing Fundamentals](L02-Image-Processing-Fundamentals) | Changed brightness, contrast, and blur on one photo | Every edit is a change to pixel numbers. | Reflection |
| [L03 SVM Image Classification](L03-SVM-Image-Classification) | Classified cat, dog, and ship photos with an SVM | Images must be converted to numbers, and results must be evaluated after training. | Reflective journal |
| [L04 Chihuahua vs Muffin](L04-Chihuahua-vs-Muffin) | Trained a small PyTorch network on 120 photos | Validation accuracy was only 56.7% with default settings, so settings matter. | Notebook and reflection |
| [L06 Object Detection and Segmentation](L06-Object-Detection-and-Segmentation) | Ran YOLO11 and SAM 2 on test photos | A lower confidence threshold finds more objects and adds false alarms. | Notebook and journal |

## Technologies used

Python, Google Colab, Jupyter Notebook, TensorFlow and Keras, PyTorch, scikit-learn, Ultralytics (YOLO11 and SAM 2), Streamlit, NumPy, Matplotlib, Pillow, Git and GitHub.

## Datasets

I did not upload any public dataset to this repository.

- TrashNet, used for EcoSort: [github.com/garythung/trashnet](https://github.com/garythung/trashnet)
- CIFAR-10, used in L03: loads directly from common machine learning libraries.
- Chihuahua and muffin photos, used in L04: downloaded by the notebook from the workshop repository.
- Sample photos in L06: shipped with the Ultralytics library.

## How to run the notebooks

Open the `.ipynb` file in Google Colab, choose Runtime, then Run all. Each lab folder has its own README with the details. To run EcoSort, follow the instructions in its repository.

## Credits

Lab notebooks and the Chihuahua workshop come from the course materials. The workshop was created by Patitimoner, with original code from DeepSense.ai. TrashNet was created by Gary Thung and Mindy Yang at Stanford.

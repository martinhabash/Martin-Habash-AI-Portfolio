# ITAI 1378: Computer Vision and AI

Houston Community College, 2026. This folder holds my assignments, labs, and final project for the course.

## Final project: EcoSort

A waste photo classifier with a web app. Full code, notebook, results, and slides are in the project repository:

[github.com/martinhabash/ecosort-computer-vision](https://github.com/martinhabash/ecosort-computer-vision)

| | |
|---|---|
| Task | Sort a waste photo into cardboard, glass, metal, paper, plastic, or trash |
| Model | MobileNetV2 pretrained on ImageNet, with a new classification head, fine-tuned on TrashNet |
| Data | TrashNet, 2,527 images, split 70/15/15 into train, validation, and test |
| Result | 83.2% accuracy on the test set (goal was 85%) |
| Weakest class | trash, which has only 137 training photos |

## Assignments and labs

| Folder | Topic | Contents |
|---|---|---|
| [A01-Jupyter-Exploration](A01-Jupyter-Exploration) | GitHub and Jupyter basics | Report and [repository](https://github.com/martinhabash/jupyter-exploration) |
| [A02-Image-Processing-Adventure-Quest](A02-Image-Processing-Adventure-Quest) | Image file formats | Reflection |
| [L01-Computer-Vision-in-Autonomous-Vehicles](L01-Computer-Vision-in-Autonomous-Vehicles) | Computer vision in self-driving cars | Paper |
| [L02-Image-Processing-Fundamentals](L02-Image-Processing-Fundamentals) | Pixels, brightness, contrast, filters | Reflection |
| [L03-SVM-Image-Classification](L03-SVM-Image-Classification) | Classifying images with an SVM | Reflective journal |
| [L04-Chihuahua-vs-Muffin](L04-Chihuahua-vs-Muffin) | Neural network in PyTorch | Notebook and reflection |
| [L06-Object-Detection-and-Segmentation](L06-Object-Detection-and-Segmentation) | YOLO11 and SAM 2 | Notebook and journal |

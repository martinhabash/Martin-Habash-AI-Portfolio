# L06: Object Detection and Image Segmentation

Lab on three vision tasks: classification (what is in the image), detection (what and where), and segmentation (the exact shape). I used YOLO11 and SAM 2 through the Ultralytics library.

- Notebook with outputs: [Lab06_Object_Detection_and_Segmentation.ipynb](Lab06_Object_Detection_and_Segmentation.ipynb)
- Reflection questions and journal: [L06-Lab-Journal.pdf](L06-Lab-Journal.pdf)

## Approach

- YOLO11 nano detection on the Ultralytics bus photo, then on the Zidane soccer photo as my own test image.
- Detection at three confidence thresholds.
- YOLO11 nano segmentation, compared side by side with detection.
- SAM 2 small, prompted with the boxes YOLO found.
- A visual demo of IoU, which measures how much a predicted box overlaps the correct one.

## Results

- On the bus photo, YOLO found the bus at 94.0% confidence and four people.
- On the Zidane photo it found both people correctly. It also reported a tie, which I judged wrong.
- Threshold test: 6 detections at 0.10, 5 at 0.25, and 4 at 0.70. A lower threshold catches more objects and adds more false alarms.
- YOLO gives labels and boxes. SAM 2 gives masks without names.

## Midterm idea

A PPE compliance check that uses computer vision to see whether workers wear helmets, vests, and goggles.

## How to run

Open the notebook in Google Colab and run all cells. The first cell installs `ultralytics`, and the model weights download automatically.

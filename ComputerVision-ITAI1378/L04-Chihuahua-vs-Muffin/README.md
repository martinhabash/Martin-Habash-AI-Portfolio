# L04: Chihuahua or Muffin

Workshop where I trained a small neural network in PyTorch to tell a chihuahua from a muffin.

- Notebook with outputs: [Chihuahua_vs_Muffin_Workshop.ipynb](Chihuahua_vs_Muffin_Workshop.ipynb)
- Reflection: [L04-Reflection.pdf](L04-Reflection.pdf)

## Approach

- Resize every photo to 224 x 224, convert it to a tensor, and normalize it.
- Fully connected network with layers of 128, 64, and 32 units and a 2-unit output.
- 120 training photos and 30 validation photos, loaded in batches.
- Cross-entropy loss, trained for 3 epochs.

## Results

Validation accuracy after 3 epochs was 56.7%. Training accuracy was 54.2%. That is barely above guessing between two classes. The notebook used the workshop's starting settings, and I did not tune them.

## What I learned

Photos must become tensors before a model can use them, and a validation set shows how the model does on photos it has not trained on. The workshop ends with a challenge to improve accuracy by changing epochs, learning rate, optimizer, image size, and augmentation. My reflection explains why these settings matter.

## Credit

Workshop by Patitimoner, with original idea and code from DeepSense.ai: [workshop-chihuahua-vs-muffin](https://github.com/patitimoner/workshop-chihuahua-vs-muffin).

## How to run

Open the notebook in Google Colab and choose Runtime, then Run all. The notebook downloads the workshop images from the repository above.

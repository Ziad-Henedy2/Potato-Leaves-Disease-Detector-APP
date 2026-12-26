# Potato Leaf Disease Detector

A mobile app that looks at a photo of a potato leaf and says which disease it has. It marks the part of the leaf the model based its answer on and can save the result as a PDF report.

My family grows potatoes, and that is where the idea came from. I built it alone as my graduation project at the Arab Open University (2024-2025), from the model to the app.

| Pick a photo | Get the result |
|---|---|
| <img src="assets/upload_images.png" width="260"> | <img src="assets/resultscreen.png" width="260"> |

## Results

The final model gets **95% of 1,110 test images** right. These are images it did not see during training.

| Class | Precision | Recall | Test images |
|---|---|---|---|
| Alternaria solani | 1.00 | 0.98 | 420 |
| Healthy | 0.93 | 0.92 | 256 |
| Insect damage | 0.95 | 0.85 | 47 |
| Phytophthora infestans | 0.97 | 0.99 | 235 |
| Virus | 0.85 | 0.92 | 152 |

Virus is the weakest class: about 15% of the leaves it calls "virus" are something else. Insect damage has only 47 test images, so I would not read too much into that row.

It took several rounds of training and fine-tuning to get here. All of them are in `models_file.ipynb`.

## How it works

1. The Flutter app sends the photo to a Flask API.
2. A ResNet-50 model, pre-trained on ImageNet and fine-tuned on leaf photos, picks one of the five classes.
3. Grad-CAM shows which area of the leaf the model looked at.
4. If the user asks for a report, the API puts the photo, the heatmap and a description of the disease (written by Gemini) in a PDF and stores it in Supabase.

Firebase handles sign-in.

![Architecture](assets/systemarchitecture.png)

## Data

About 11,500 images in five classes, from PlantVillage and local farms: 8,794 for training (including augmented copies), 1,559 for validation and 1,110 for testing. Images are resized to 224 x 224.

I first planned to mark the infected area with a U-Net. That needs hand-drawn masks for every image, which I did not have, so I used Grad-CAM.

## Running it

The trained model is too large for this repository, so `potato_disease_final4.keras` has to be next to `app.py`. The notebook shows how it was trained.

```bash
git clone https://github.com/Ziad-Henedy2/Potato-Leaves-Disease-Detector-APP.git
cd Potato-Leaves-Disease-Detector-APP
pip install -r requirements.txt
cp .env.example .env      # add your own Gemini and Supabase keys
python app.py
```

Then start the app. It expects the API on `10.0.2.2:5000`, which is how the Android emulator reaches your computer.

```bash
cd flutter-app
flutter pub get
flutter run
```

## What is in here

```
app.py              Flask API: prediction, heatmap, PDF report
models_file.ipynb   data preparation, training and evaluation
flutter-app/        the mobile app
assets/             screenshots and diagrams
```

The use case, class, sequence and activity diagrams are in `assets/`.

## What I would do next

- Run the model on the phone, because fields often have no signal
- Collect more photos of insect damage and virus
- Add Arabic

Thanks to Dr. Ramadan Babers, who supervised the project.

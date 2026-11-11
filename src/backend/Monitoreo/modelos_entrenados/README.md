# Trained models

| File | Tracked | Provenance |
|------|---------|------------|
| `haarcascade_frontalface_default.xml` | yes | OpenCV Haar cascade for frontal face detection. Copyright (c) 2000, Intel Corporation; redistributed under the OpenCV BSD-3-Clause licence. Not trained by the authors. |
| `model.h5` | yes | Weights of the facial-expression CNN (four convolutional, three pooling and two dense layers, 48x48 greyscale input, 7 expression classes). The architecture is defined in `../reconocimiento.py`, which loads these weights. |
| `keras_model2.h5`, `labels2.txt` | yes | Distracting-object classifier used by the system (`../reconocimiento.py` loads it): MobileNetV2 feature extractor (width multiplier 0.35, 224x224 RGB input) with a 100-unit dense layer and a 7-class softmax output. |
| `keras_model.h5`, `labels.txt` | yes | Earlier 15-class version of the distracting-object classifier, same architecture. Not loaded by the code; kept for provenance. |
| `reconocedor_facial.xml` | **no** | Per-child LBPH face-identity recogniser. Generated at run time; never committed. |

## Why the face-identity recogniser is not distributed

The face-identity module is enrolled separately for each child. At enrolment,
`Monitoreo/entrenamiento_facial.py` captures 200 frames of the child's face
through the ESP32-CAM stream, detects the face region with the Haar cascade
above, and fits an OpenCV LBPH model (radius 1, 8 neighbours, 8x8 grid,
16 384-bin histogram per training image). The resulting `reconocedor_facial.xml`
is a biometric template of an identified minor: its purpose is precisely to
decide whether a newly observed face belongs to that individual.

Such a file is biometric data for the purpose of unique identification. It is
therefore excluded from version control, from the public repository and from
the Zenodo deposit, and is listed in `.gitignore`. Reducing its numerical
precision or shuffling its histograms would not anonymise it; it would only
destroy the model while retaining the underlying data.

Excluding it costs nothing in reproducibility. The file recognises exactly one
individual, who is not the person reading this repository, and it is
regenerated from scratch on every enrolment.

### Regenerating it for your own deployment

1. Register a guardian account and a supervised child (use case UC-01).
2. Run the facial-training use case (UC-02) with the ESP32-CAM streaming.
3. The file is written to this directory automatically and ignored by Git.

## Training data of the distributed models

| Model | Training data | Reported accuracy |
|-------|---------------|-------------------|
| Facial expression (`model.h5`) | FER-2013 (48x48 greyscale, 7 expression classes): the 28,709 images of the training partition for training and the 7,178 images of the two test partitions as held-out set; 50 epochs, batch size 64. | 86.28% training, 81% on the held-out set (monitored during training, so an upper bound) |
| Distracting object, earlier version (`keras_model.h5`) | Fifteen classes: eraser, bottle, mobile phone, notebook, pen, pencil, laptop, glasses, backpack, plate, ruler, sharpener, scissors, USB stick, drinking glass (`labels.txt`); 25 licensed stock images (iStock, PNG) per class, 375 in total; trained in Teachable Machine for 800 epochs with batch size 32. | not recorded |
| Distracting object (`keras_model2.h5`) | Seven of the fifteen classes above: eraser, bottle, mobile phone, backpack, pencil sharpener, scissors, drinking glass (`labels2.txt`). | not recorded |

Drowsiness is not detected by a trained model: it is derived geometrically from MediaPipe Face Mesh landmarks (see `../reconocimiento.py`).

### How the object classifiers were built

Both object classifiers were exported from Google Teachable Machine (image project). The evidence is in the files themselves: the architecture is Teachable Machine's transfer-learning model (a MobileNetV2 feature extractor with width multiplier 0.35 and a 224x224 input, followed by a 100-unit dense layer and the class layer), the layer names (`dense_Dense1`, `dense_Dense2`, `model1`) are those that TensorFlow.js gives when the browser model is converted to Keras, and `labels*.txt` use Teachable Machine's `index name` format. The training set is documented in the final project report (3 May 2023): 25 stock images per class, obtained from iStock, for the fifteen classes listed above, 375 images in total, trained for 800 epochs with a batch size of 32. The images are licensed stock content whose licence does not permit redistribution, so they are not included here; the class list and the per-class count allow an equivalent set to be assembled. The PNG files in `../../media/Objetos/` are the icons shown in the mobile application, one per class, not training data.

### Known limitations

FER-2013 consists of low-resolution greyscale images of predominantly adult
faces, and was not validated on children or on Latin American populations.
Neither the expression model nor the object model was re-validated on the
study population. This is reported as a limitation in the manuscript.

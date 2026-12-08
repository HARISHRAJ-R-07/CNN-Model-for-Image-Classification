# Dataset

The full flower dataset (about 3,670 images, ~220 MB) is **not stored in this repository** because it is large.

It is downloaded automatically when you run the first cell of `cnn_model.ipynb`:

```python
dataset_url = "https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz"
data_dir = tf.keras.utils.get_file("flower_photos", origin=dataset_url, untar=True)
```

Direct link: https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz

Classes (5): daisy, dandelion, roses, sunflowers, tulips

After extracting, the folder structure looks like this:

```
flower_photos/
├── daisy/
├── dandelion/
├── roses/
├── sunflowers/
└── tulips/
```

You can also copy a few sample images from each class into this `dataset/` folder if you want a small demo set.

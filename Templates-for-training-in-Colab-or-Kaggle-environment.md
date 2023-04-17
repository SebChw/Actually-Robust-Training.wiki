### Kaggle
Here you have the [notebook](https://www.kaggle.com/sebastianchwilczyski/art-training) To omit recreaction of dataset every time you lounch training you need to first create huggingface dataset and save it to disk something like this 

```
dataset = datasets.load_dataset("org_name/dataset")
dataset.save_to_disk("name")
```

Later you need to upload created folder as kaggle dataset attach it to the notebook and pass path to it in the config like this

```
python -m art.train +datamodule.dataset_path=/kaggle/input/path_to_your_dataset
```

### Colab
Here you have the [notebook](https://colab.research.google.com/drive/19Z_79YLyLpwwH-Rw_JDb6x3tVUWLPzxS?usp=sharing).
Procedure for ommiting recreation is similar. However, here if you have enough space on Google Drive you can set your HF cache destination to point out on your Google Disk e.g. `export HF_DATASETS_CACHE="/content/drive/MyDrive/hfcache"` so that if you create dataset every next time it will be reloaded. 


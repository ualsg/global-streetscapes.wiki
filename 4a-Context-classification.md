Please download the folder [`code/model_training/context`](https://github.com/ualsg/global-streetscapes/tree/main/code/model_training/context).

This repo trains classification models based on the contextual labels in [`manual_labels/*`](https://huggingface.co/datasets/NUS-UAL/global-streetscapes/tree/main/manual_labels).

```
python -m virtualenv .venv
pip install -r requirements-cv-linux.txt
```

Adjust parameters in the `config.yaml` and run `python train_and_test.py`


## Training

Download train and test data [here](https://huggingface.co/datasets/NUS-UAL/global-streetscapes/tree/main/manual_labels).

To train the model and replicate the results from the paper, adjust the root-path in the `config.yaml` to point at the directory where the `manual_labels` directory lies, in which `train`, `test`, and `img` folders are expected to exist.

Please also make sure you have a [wandb](https://wandb.ai/site) account and have created a team which is set as the default location for storing runs. After that, run `wandb login` in your terminal.  

### To run the CV-calculations all scenarios can be run with

```
chmod +x cv.multiruns.sh
bash cv_multiruns.sh
```

### To run the training configurations

```
chmod +x run_combinations.sh
bash run_combinations
```

All trained models, their performance metrics and confusion matrix plots are stored [here](https://huggingface.co/pihalf/gss-models/tree/main). 

## Inference

The script `inference.py` classifies each image for the following eight contextual attributes: 
* panoramic status (True, False)
* lighting condition (day, night, dawn/dusk)
* weather (clear, cloudy, rainy, snowy, foggy)
* platform (walking surface, driving surface, cycling surface, railway, fields, tunnel)
* view direction (front/back, side)
* quality (good, slightly poor, very poor)
* presence of glare (yes, no)
* presence of reflection (yes, no)

**Input**

The input CSV should:
- have each row representing an image to process, and
- contain minimally two columns, named `uuid` and `path`, to specify image UUID and the local image file path, respectively

**Output**

One CSV for each contextual attribute.

Each CSV contains two columns: `uuid`s and the inferred contextual classes.

**Models**

The pretained models will be automatically downloaded when running `inference.py` (recommended method). 
You can also manually download the models [here](https://huggingface.co/datasets/NUS-UAL/global-streetscapes/tree/main/models).

### To reproduce [`sample_output`](https://github.com/ualsg/global-streetscapes/tree/main/code/model_training/context/sample_output)

Modify `inference.py`:

1. Modify `out_folderPath` to the directory you wish to store the output CSVs
2. Modify `batch_size` to suit your GPU capacity

Run:
```
python3 inference.py
```

### To run inference for other images

Modify `inference.py`:

1. Modify `out_folderPath` to the directory you wish to store the output CSVs
2. Modify `in_csvPath` to your input CSV file path
3. Modify `batch_size` to suit your GPU capacity

Run:
```
python3 inference.py
```
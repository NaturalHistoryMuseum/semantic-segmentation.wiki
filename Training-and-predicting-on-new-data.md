A minimal training and evaluation process can be seen in the [example notebook](https://github.com/NaturalHistoryMuseum/semantic-segmentation/blob/db200fbc5b8fb01508722fb070406767a4bf2804/Example.ipynb), covering:

1. Initialising the Pytorch model
1. Loading the training data
1. Training the model
1. Evaluating on new data

### Structure of training data
Labelled data is loaded in the notebook using the `Slides` class from [datasets.py](https://github.com/NaturalHistoryMuseum/semantic-segmentation/blob/db200fbc5b8fb01508722fb070406767a4bf2804/segmentation/datasets.py). This expects a `TrainingSlidesInstances` directory in the same folder as the notebook that contains images with a `.JPG` extension, class maps with a `.png` extension (and 'label' in their name), and instance maps with a `.png` extension (and 'instance' in their name). There must also be a `label_colours.txt` file as described in [[Labelling training data|Labelling-training-data]]

For unlabelled data then a straightforward `ImageFolder` dataset is used.

These included data classes do not have to be used as they are. It may advisable to use the `SemiSupervisedDataLoader` loader since it corresponds to the semi-supervised learning procedure, however the data loaders (and datasets) can be any [torchvision](https://github.com/pytorch/vision)-style loaders provided they iterate through data in the correct way. For unlabelled images this is simply the (transformed) RGB images. For labelled images this is `tuple`'s of `(images, class maps, instance maps)`. 

### Training
If using this notebook, training on new data is just a matter of pointing the data sets towards a different directory. It may be necessary to adjust parameters that are dependent on the size of the new images.

### Predicting
For inference given an already trained model, the 
```python
train(model, instance_clustering, train_loader, test_loader)
```
line can be ignored. The important thing is pass a model path to
```python
model.load_state_dict(torch.load('{model_path}'))
```
And make sure that the network is in evaluation mode using `model.eval()`. This will no longer track gradients and make sure that batch normalisation behaves correctly.
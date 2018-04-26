A minimal training and evaluation process can be seen in the [example notebook](https://github.com/NaturalHistoryMuseum/semantic-segmentation/blob/db200fbc5b8fb01508722fb070406767a4bf2804/Example.ipynb), covering:

1. Initialising the Pytorch model
1. Loading the training data
1. Training the model
1. Evaluating on new data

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
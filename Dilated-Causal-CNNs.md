Convolution neural networks are extended in two ways: using causal convolution and using dilated convolutions.
Causal convolutions are introduced in order to:
- Assure the model cannot violate the ordering in which we model the data.
- Prediction at timestep t cannot depend on any future timesteps.

Here is attached the schematic of a causal convolution network.

![NNfig20](https://user-images.githubusercontent.com/58798680/71704990-16d8bf00-2d92-11ea-9502-ea0fc8d290f5.png)
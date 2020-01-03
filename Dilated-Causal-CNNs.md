Convolution neural networks are extended in two ways: using causal convolution and using dilated convolutions.
Causal convolutions are introduced in order to:
- Assure the model cannot violate the ordering in which we model the data.
- Prediction at timestep t cannot depend on any future timesteps.

Here is attached the schematic of a causal convolution network.

![NNfig20](https://user-images.githubusercontent.com/58798680/71704990-16d8bf00-2d92-11ea-9502-ea0fc8d290f5.png)

Source: Oord, et al. WaveNet: A Generative Model for Raw Audio. ArXiv.org, 19 Sept. 2016,
arxiv.org/abs/1609.03499.

Dilated convolution:
- Dilated convolution is a convolution where the filter is applied over an area greater than its length by skipping some input values with a certain step.
- Dilated convolutions are used to increase the receptive field by orders of magnitude, without significantly increasing computational cost.

![NN_fig21](https://user-images.githubusercontent.com/58798680/71705366-3ffa4f00-2d94-11ea-90d8-35ee4207853d.png)

Source: Oord, et al. WaveNet: A Generative Model for Raw Audio. ArXiv.org, 19 Sept. 2016,
arxiv.org/abs/1609.03499.

The concept of dilated causal convolutions will be used in the wavenet and seriesnet structure.
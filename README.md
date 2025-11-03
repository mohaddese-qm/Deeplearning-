Reconstruction of spontaneous neural activity from the low-dimensional dynamics of the v1 neurons using deep learning models:

Understanding and predicting neural activity is a crucial aspect of neuroscience and data science.
Computation in neural networks has been hypothesized to occur at the level of low-dimensional latent dynamics, both in artificial systems and in the brain.
However, large-scale mouse brain recordings show high-dimensional neuronal activity, which contradicts this. 
We demonstrate that low-dimensional latent dynamics and high-dimensional activity can be two sides of the same coin. We introduce an analytically solvable Variational Autoencoder (VAE) with a Convolutional Neural Network (CNN) model. 
This model's dynamics can be exactly reduced to a low-dimensional dynamical system, yet it generates an activity manifold with a high linear embedding dimension. We used the Stringer dataset with 10000 of v1 neurons. We focused on the spontaneous dataset and tried to figure out how neurons in this area will behave in the presence of stimuli.
We aimed to use low dimensionality in order to understand and get the core behavior of neurons. 
Analyzing high-dimensional data presents considerable challenges across various fields, necessitating substantial computational resources and time. 
The effectiveness of our model was evaluated using (Mean Squared Error) MSE, R^2 factor, and Pearson correlation.
Throughout this project, we navigated through a variety of models, each contributing to our understanding and progress. 
We started with MLP, a solid starting point, and then advanced to more sophisticated models like CNN. 
The VAE and CNN encoder with residual blocks was the pinnacle of our journey, surpassing all others in performance.
Finally, we used a statistical test (t-test) and found a significant performance between the two groups of actual neurons and the predicted neurons, which confirms our hypothesis.


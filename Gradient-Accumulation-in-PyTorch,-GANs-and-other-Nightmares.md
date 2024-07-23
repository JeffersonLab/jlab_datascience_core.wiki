You are using [PyTorch](https://pytorch.org/) and you would like to utilize gradient accumulation ? Preferably within a GAN ? Well, then you might have already encountered what is summarized within this document. Please feel free to ignore this page, in case you are a PyTorch expert. 

# Training Step for a single Model
The standard procedure to run one training step for a single model is as follows:
```
import torch
# And import all other libraries

# Define a model and optimizer:
model = ...
optimizer = torch.optim.Adam(parameters=model.parameters(),lr=1e-4)

# Load data, define training loop, etc.
#...
# Run single training step:
# 1. Resets all the model gradients:
optimizer.zero_grad(set_to_none=True) 
# 2. Get the model predictions:
y_pred = model(x) #--> Get the model 
# 3. Formulate the loss:
loss = torch.nn.losses.MSE()(y_pred,y_true)
# 4. Run backpropagation:
loss.backward()
# 5. Update model weights / biases with a single optimization step:
optimizer.step()

# Monitor everything and evaluate performance...
```
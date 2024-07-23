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
So far so good. The first item in the above code snippet is important, because it sets all existing gradients (that the model may have) to zero. 

## Autograd
Item 4 (backpropagation) uses [PyTorch's autograd ](https://pytorch.org/tutorials/beginner/blitz/autograd_tutorial.html) under the hood. autograd is great, but it sees everything! (Like Sauron from Lord of the Rings, but without the scary eye vibe...) To quote the [autograd manual](https://pytorch.org/tutorials/beginner/introyt/autogradyt_tutorial.html) : "[...] This is where autograd comes in: It tracks the history of every computation. Every computed tensor in your PyTorch model carries a history of its input tensors and the function used to create it [...]" This says it all... 

## Parameter Gradients
Once `torch.autograd.backward()` is run, each trainable model parameter has a gradient attached to it. To be more clear:
```
# Model freshly initialized:
for p in model.parameters():
 print(p.grad) #--> Will return either None or 0

# Run backpropagation:
loss.backward()

for p in model.parameters():
  print(p.grad) #--> Returns the actual gradient value
```
Now if one would repeat the above code snippet without using `optimizer.zero_grad()`, the gradients of each parameter would become larger, because they are accumulated. Thus, if you want to be sure that your model receives the proper gradients, you have to use `optimizer.zero_grad()`

## Order does not matter
We learned that the canonical code to run one optimization step is:
```
# Reset
optimizer.zero_grad()

# Loss computation...
loss.backward()

# Update parameters:
optimizer.step()
```
But, following the logic we explored so far, the following code yields the same results:
```
# Loss computation...
loss.backward()

# Update parameters:
optimizer.step()
# Reset
optimizer.zero_grad()
```
Because the gradients are reset after the optimization step and the model starts the next training iteration without any gradient history. This is why one can run gradient accumulation efficiently in PyTorch.

## Gradient Accumulation
The following code snippets highlights how gradient accumulation is done in PyTorch:
```
# Run the gradient accumulation:
n_accumulation_steps = 5
for _ in range(n_accumulation_steps):
   # Draw random samples x from your data:
   x = ...
   # Get model response:
   y_pred = model(x)
   # Compute the loss...
   loss = torch.nn.losses.MSE()(y_pred,y_true)
   loss = loss / n_accumulation_steps #--> This ensures that the gradients are properly normalized

# And now run the optimizer step to use all accumulated gradients:
optimizer.step()
optimizer.zero_grad()
```
Now why is the loss in the above code snippet normalized ? The reason for this is the simply the fact that one wishes to average over all accumulated gradients. There are situations where this normalization is not required / necessary. In these cases, one may leave out this normalization step. An alternative implementation to the above code snipped could be:
```
# Run the gradient accumulation:
n_accumulation_steps = 5
for _ in range(n_accumulation_steps):
   # Draw random samples x from your data:
   x = ...
   # Get model response:
   y_pred = model(x)
   # Compute the loss...
   loss = torch.nn.losses.MSE()(y_pred,y_true)

# The loss was has not been normalized, but one prefers to average the gradients nevertheless:
for p in model.parameters():
  current_grad = p.grad
  p.grad = current_grad / n_accumulation_steps #--> Overwrite each gradient with its normalized version

# And now run the optimizer step to use all accumulated (and normalized) gradients:
optimizer.step()
optimizer.zero_grad()
```
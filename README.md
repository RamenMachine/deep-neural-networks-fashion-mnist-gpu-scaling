# Deep Neural Networks — Fashion-MNIST & GPU Scaling

Progression from a single neuron to a 5-layer deep network on Fashion-MNIST, with GPU performance analysis comparing training time across architectures.

## What I Built
A systematic depth-scaling experiment: implemented and compared single-neuron, 3-layer, and 5-layer networks on the Fashion-MNIST benchmark using Keras. Measured training time and test accuracy as depth increases.

## What I Learned
- How adding depth (not just width) dramatically improves feature hierarchy and accuracy
- The role of activation functions (ReLU, softmax) in enabling depth without saturation
- Batch normalization: why it stabilises training and allows higher learning rates
- GPU vs CPU training time analysis: batch size tuning for memory efficiency

## Skills & Tools Used
`Python` `TensorFlow` `Keras` `NumPy` `deep-learning` `fashion-mnist` `gpu`

## Results
- Single neuron: ~75% accuracy
- 3-layer: ~87% accuracy
- 5-layer with batch norm: ~91% accuracy
- GPU training 4-8x faster than CPU for batch sizes ≥ 128

## Real-World Applicability
Fashion-MNIST is a direct proxy for product image classification used in e-commerce recommendation systems. The depth-scaling insights apply to any vision task.

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook HW5.ipynb
```

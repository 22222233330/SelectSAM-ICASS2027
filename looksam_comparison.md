# Comparison with LookSAM on CIFAR-10 and CIFAR-100

To provide a comprehensive comparison against periodic sharpness-aware optimization baselines, we compare **SelectSAM** with **LookSAM** across four representative network architectures (**ResNet-50**, **WideResNet-28-10**, **PyramidNet-110**, and **Vision Transformer**) on both **CIFAR-10** and **CIFAR-100** under identical training budgets.

## 1. Results on CIFAR-10

| ResNet-50 (CIFAR-10) | WideResNet-28-10 (CIFAR-10) |
| :---: | :---: |
| <img src="./figure/rs50_cifar10.png" width="100%" alt="ResNet-50 CIFAR-10" /> | <img src="./figure/wrn_cifar10.png" width="100%" alt="WideResNet-28-10 CIFAR-10" /> |

| PyramidNet-110 (CIFAR-10) | Vision Transformer (CIFAR-10) |
| :---: | :---: |
| <img src="./figure/pyramid_cifar10.png" width="100%" alt="PyramidNet-110 CIFAR-10" /> | <img src="./figure/vit_cifar10.png" width="100%" alt="Vision Transformer CIFAR-10" /> |

## 2. Results on CIFAR-100

| ResNet-50 (CIFAR-100) | WideResNet-28-10 (CIFAR-100) |
| :---: | :---: |
| <img src="./figure/rs50_cifar100.png" width="100%" alt="ResNet-50 CIFAR-100" /> | <img src="./figure/wrn_cifar100.png" width="100%" alt="WideResNet-28-10 CIFAR-100" /> |

| PyramidNet-110 (CIFAR-100) | Vision Transformer (CIFAR-100) |
| :---: | :---: |
| <img src="./figure/pyramid_cifar100.png" width="100%" alt="PyramidNet-110 CIFAR-100" /> | <img src="./figure/vit_cifar100.png" width="100%" alt="Vision Transformer CIFAR-100" /> |

## 3. Analysis

Unlike LookSAM, which applies sharpness-aware perturbations at fixed intervals regardless of local loss geometry, SelectSAM dynamically triggers SAM updates only when the stochastic gradient aligns poorly with the momentum direction, allocating perturbation budgets to high-curvature optimization steps. Across both convolutional networks (ResNet-50, WideResNet-28-10, PyramidNet-110) and Vision Transformers on CIFAR-10 and CIFAR-100, SelectSAM achieves comparable or higher test accuracy than LookSAM—outperforming it on all settings except ResNet-50 on CIFAR-100—while consistently requiring less training time, demonstrating a more favorable trade-off between generalization and efficiency than LookSAM.

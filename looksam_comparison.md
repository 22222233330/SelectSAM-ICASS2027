# Comparison with LookSAM on CIFAR-10 and CIFAR-100

To provide a comprehensive comparison against periodic sharpness-aware optimization baselines, we compare **SelectSAM** with **LookSAM** across four representative network architectures (**ResNet-18**, **ResNet-34**, **WideResNet-28-10**, and **PyramidNet-110**) on both **CIFAR-10** and **CIFAR-100** under identical training budgets.

## 1. Training & Generalization Curves on CIFAR-10

| ResNet-18 (CIFAR-10) | ResNet-34 (CIFAR-10) |
| :---: | :---: |
| <img src="./figure/resnet18_cifar10.png" width="100%" alt="ResNet-18 CIFAR-10" /> | <img src="./figure/resnet34_cifar10.png" width="100%" alt="ResNet-34 CIFAR-10" /> |

| WideResNet-28-10 (CIFAR-10) | PyramidNet-110 (CIFAR-10) |
| :---: | :---: |
| <img src="./figure/wrn28_10_cifar10.png" width="100%" alt="WideResNet-28-10 CIFAR-10" /> | <img src="./figure/pyramid_cifar10.png" width="100%" alt="PyramidNet-110 CIFAR-10" /> |

## 2. Training & Generalization Curves on CIFAR-100

| ResNet-18 (CIFAR-100) | ResNet-34 (CIFAR-100) |
| :---: | :---: |
| <img src="./figure/resnet18_cifar100.png" width="100%" alt="ResNet-18 CIFAR-100" /> | <img src="./figure/resnet34_cifar100.png" width="100%" alt="ResNet-34 CIFAR-100" /> |

| WideResNet-28-10 (CIFAR-100) | PyramidNet-110 (CIFAR-100) |
| :---: | :---: |
| <img src="./figure/wrn28_10_cifar100.png" width="100%" alt="WideResNet-28-10 CIFAR-100" /> | <img src="./figure/pyramid_cifar100.png" width="100%" alt="PyramidNet-110 CIFAR-100" /> |

## 3. Key Takeaways

* **Adaptive Selection vs. Fixed Periodicity:** Unlike LookSAM, which applies sharpness-aware perturbations at fixed intervals regardless of local loss geometry, SelectSAM dynamically triggers SAM updates only when the stochastic gradient aligns poorly with the momentum direction, allocating perturbation budgets to high-curvature optimization steps.
* **Consistent Convergence & Accuracy Advantage:** Across all four architectures on both CIFAR-10 and CIFAR-100, SelectSAM achieves faster convergence and higher final test accuracy than LookSAM under comparable computational overhead.

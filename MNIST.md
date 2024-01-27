## Links

[Official website](http://yann.lecun.com/exdb/mnist/) | [Papers with Code](https://paperswithcode.com/dataset/mnist)

## Brief introduction

> Copied from paperswithcode.

The MNIST database (Modified National Institute of Standards and Technology database) is a large collection of handwritten digits. It has a training set of 60,000 examples, and a test set of 10,000 examples. It is a subset of a larger NIST Special Database 3 (digits written by employees of the United States Census Bureau) and Special Database 1 (digits written by high school students) which contain monochrome images of handwritten digits. The digits have been size-normalized and centered in a fixed-size image. The original black and white (bilevel) images from NIST were size normalized to fit in a 20x20 pixel box while preserving their aspect ratio. The resulting images contain grey levels as a result of the anti-aliasing technique used by the normalization algorithm. the images were centered in a 28x28 image by computing the center of mass of the pixels, and translating the image so as to position this point at the center of the 28x28 field.

## Statistics

**Numbers**: 70,000

**Splits (train / test)**: 60,000 / 10,000

**Resolution**: 28×28

**Labels**：10 classes

## Usage

### File structure

Please organize the dataset in the following file structure:

```
root
└── MNIST
    └── raw
        ├── t10k-images-idx3-ubyte
        ├── t10k-images-idx3-ubyte.gz
        ├── t10k-labels-idx1-ubyte
        ├── t10k-labels-idx1-ubyte.gz
        ├── train-images-idx3-ubyte
        ├── train-images-idx3-ubyte.gz
        ├── train-labels-idx1-ubyte
        └── train-labels-idx1-ubyte.gz
```

### API Reference

```python
MNIST(root: str, img_size: int, split: str = 'train', transform_type: str = 'default', transform: Optional[Callable] = None, target_transform: Optional[Callable] = None, download: bool = False)
```

- `root`: Root directory of dataset.
- `img_size`: Target image size.
- `split`: One of {'train', 'test'}.
- `transform_type`: One of {'default', 'resize', 'none'}.
  - 'default': Same as 'resize'.
  - 'resize': Resize → ToTensor → Normalize to [-1,1].
  - 'none': Do nothing.
- `transform`: A function/transform that takes in an PIL image and returns a transformed version. If provided, transform_type will be ignored.
- `target_transform`: A function/transform that takes in the target and transforms it.
- `download`: If true, downloads the dataset from the internet and puts it in root directory. If dataset is already downloaded, it is not downloaded again.

### Example

```python
from image_datasets import MNIST

root = '~/data/MNIST/'  # path to the dataset
train_set = MNIST(root=root, img_size=28, split='train', transform_type='none')
test_set = MNIST(root=root, img_size=28, split='test', transform_type='none')
print(len(train_set))  # 60000
print(len(test_set))   # 10000
print(train_set[0])    # (<PIL.Image.Image image mode=L size=28x28 at 0x7FC9A7FB7F10>, 5)
```
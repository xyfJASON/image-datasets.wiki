## Links

[Official website](https://github.com/NVlabs/ffhq-dataset) | [Papers with Code](https://paperswithcode.com/dataset/ffhq) | [Google drive](https://drive.google.com/drive/folders/1u2xu7bSrWxrbUxk-dT-UvEJq8IjdmNTP)

## Brief introduction

> Copied from paperswithcode.

Flickr-Faces-HQ (FFHQ) consists of 70,000 high-quality PNG images at 1024×1024 resolution and contains considerable variation in terms of age, ethnicity and image background. It also has good coverage of accessories such as eyeglasses, sunglasses, hats, etc. The images were crawled from Flickr, thus inheriting all the biases of that website, and automatically aligned and cropped using dlib. Only images under permissive licenses were collected. Various automatic filters were used to prune the set, and finally Amazon Mechanical Turk was used to remove the occasional statues, paintings, or photos of photos.

## Statistics

**Numbers**: 70,000

**Splits**: 60,000 / 10,000 (train / test)

**Resolution**: 1024×1024

## Usage

### File structure

**Notes**: The authors provide several versions of dataset (see the table [here](https://github.com/NVlabs/ffhq-dataset#overview)), among which `images1024x1024` is the most commonly used one. This package only supports `images1024x1024` for now.

Please organize the downloaded dataset in the following file structure:

```
root
├── ffhq-dataset-v2.json
├── images1024x1024
│   ├── 00000
│   │   ├── 00000.png
│   │   ├── ...
│   │   └── 00999.png
│   ├── ...
│   └── 69000
│       ├── 69000.png
│       ├── ...
│       └── 69999.png
├── LICENSE.txt
└── README.txt
```

### Example

```python
from image_datasets import FFHQ

root = '~/data/FFHQ/'  # path to the dataset
train_set = FFHQ(root=root, img_size=1024, split='train', transform_type='none')
test_set = FFHQ(root=root, img_size=1024, split='test', transform_type='none')
all_set = FFHQ(root=root, img_size=1024, split='all', transform_type='none')
print(len(train_set))  # 60000
print(len(test_set))   # 10000
print(len(all_set))    # 70000
```
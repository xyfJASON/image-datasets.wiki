## Links

[Official website](http://mmlab.ie.cuhk.edu.hk/projects/CelebA.html) | [Papers with Code](https://paperswithcode.com/dataset/celeba) | [Google drive](https://drive.google.com/drive/folders/0B7EVK8r0v71pWEZsZE9oNnFzTm8?resourcekey=0-5BR16BdXnb8hVj6CNHKzLg) | [Baidu drive](https://pan.baidu.com/share/init?surl=CRxxhoQ97A5qbsKO7iaAJg) (password: rp0s)

## Brief introduction

> Copied from official website.

CelebFaces Attributes Dataset (CelebA) is a large-scale face attributes dataset with more than 200K celebrity images, each with 40 attribute annotations. The images in this dataset cover large pose variations and background clutter. CelebA has large diversities, large quantities, and rich annotations, including

- 10,177 number of identities,
- 202,599 number of face images, and
- 5 landmark locations, 40 binary attributes annotations per image.

The dataset can be employed as the training and test sets for the following computer vision tasks: face attribute recognition, face recognition, face detection, landmark (or facial part) localization, and face editing & synthesis.

## Statistics

**Numbers**: 202,599

**Splits**: 162,770 / 19,867 / 19,962 (train / valid / test)

**Resolution**:

- Aligned: 178×218
- In-the-wild: varies from 200+ to 2000+

**Annotations**:

- 10,177 number of identities
- 5 landmark locations per image
- 40 binary attributes annotations

## Files

- Anno
  - identity_CelebA.txt
  - list_attr_celeba.txt
  - list_bbox_celeba.txt
  - list_landmarks_align_celeba.txt
  - list_landmarks_celeba.txt
- Eval
  - list_eval_partition.txt
- Img
  - img_celeba.7z            (In-The-Wild Images)
  - img_align_celeba_png.7z  (Align&Cropped Images, PNG Format)
  - img_align_celeba.zip     (Align&Cropped Images, JPG Format)
- README.txt

## Usage

**Notes**: The authors provide two versions of dataset: aligned and in-the-wild. Following torchvision, this package only supports loading aligned images for now.

### File structure

Please organize the downloaded dataset in the following file structure:

```
root
└── celeba
    ├── identity_CelebA.txt
    ├── list_attr_celeba.txt
    ├── list_bbox_celeba.txt
    ├── list_eval_partition.txt
    ├── list_landmarks_align_celeba.txt
    ├── list_landmarks_celeba.txt
    └── img_align_celeba
        ├── 000001.jpg
        ├── ...
        └── 202599.jpg
```

### API Reference

```python
CelebA(root: str, img_size: int, split: str = 'train', target_type: Union[List[str], str] = 'attr', transform_type: str = 'stylegan-like', transform: Optional[Callable] = None, target_transform: Optional[Callable] = None, download: bool = False)
```

- `root`: Root directory of dataset.
- `img_size`: Target image size.
- `split`: One of {'train', 'valid', 'test', 'all'}.
- `target_type`: One or more of {'attr', 'identity', 'bbox', 'landmarks'}.
- `transform_type`: One of {'stylegan-like', 'resize', 'crop140'}.
  - 'stylegan-like': Crop(121-64,89-64,128,128) → Resize → RandomHorizontalFlip → ToTensor → Normalize to [-1,1]
  - 'resize': Resize → RandomHorizontalFlip → ToTensor → Normalize to [-1,1].
  - 'crop140': CenterCrop((140, 140)) → Resize → RandomHorizontalFlip → ToTensor → Normalize to [-1,1].
  - 'none': Do nothing.
- `transform`: A function/transform that takes in an PIL image and returns a transformed version. If provided, transform_type will be ignored.
- `target_transform`: A function/transform that takes in the target and transforms it.
- `download`: If true, downloads the dataset from the internet and puts it in root directory. If dataset is already downloaded, it is not downloaded again.

### Example

```python
from image_datasets import CelebA

root = '~/data/CelebA/'  # path to the dataset
train_set = CelebA(root=root, img_size=64, split='train', transform_type='none')
valid_set = CelebA(root=root, img_size=64, split='valid', transform_type='none')
test_set = CelebA(root=root, img_size=64, split='test', transform_type='none')
all_set = CelebA(root=root, img_size=64, split='all', transform_type='none')
print(len(train_set))   # 162770
print(len(valid_set))   # 19867
print(len(test_set))    # 19962
print(len(all_set))     # 202599
print(train_set[0][0])  # <PIL.JpegImagePlugin.JpegImageFile image mode=RGB size=178x218 at 0x7F1ACD139610>
```
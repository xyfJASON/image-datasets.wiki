## Links

[Official website](https://image-net.org/challenges/LSVRC/2012/2012-downloads.php)

## Brief introduction

The most commonly used ImageNet subset.

## Statistics

**Numbers**: 1,431,167

**Splits**: 1,281,167 / 50,000 / 100,000 (train / valid / test)

**Resolution**: inconsistent, with an average of ~469×387

**Annotations**: 1000 classes. The mapping from class id to label name can be found [here](https://gist.github.com/yrevar/942d3a0ac09ec9e5eb3a).

## Files

<table>
<tr><th colspan="2">Content</th><th>Filename</th><th>Size</th></tr>
<tr><td rowspan="2">Development Kit</td><td>Development Kit (Task 1 & 2)</td><td>ILSVRC2012_devkit_t12.tar.gz</td><td>2.5MB</td></tr>
<tr><td>Development Kit (Task 3)</td><td>ILSVRC2012_devkit_t3.tar.gz</td><td>22MB</td></tr>
<tr><td rowspan="4">Images</td><td>Training images (Task 1 & 2)</td><td>ILSVRC2012_img_train.tar</td><td>138GB</td></tr>
<tr><td>Training images (Task 3)</td><td>ILSVRC2012_img_train_t3.tar</td><td>728MB</td></tr>
<tr><td>Validation images (all tasks)</td><td>ILSVRC2012_img_val.tar</td><td>6.3GB</td></tr>
<tr><td>Test images (all tasks)</td><td>ILSVRC2012_img_test_v10102019.tar</td><td>13GB</td></tr>
<tr><td rowspan="4">Bounding Boxes</td><td>Training bounding box annotations (Task 1 & 2 only)</td><td>ILSVRC2012_bbox_train_v2.tar.gz</td><td>20MB</td></tr>
<tr><td>Training bounding box annotations (Task 3 only)</td><td>ILSVRC2012_bbox_train_dogs.tar.gz</td><td>1MB</td></tr>
<tr><td>Validation bounding box annotations (all tasks)</td><td>ILSVRC2012_bbox_val_v3.tgz</td><td>2.2MB</td></tr>
<tr><td>Test bounding box annotations (Task 3 only)</td><td>ILSVRC2012_bbox_test_dogs.zip</td><td>33MB</td></tr>
</table>

## Usage

**Notes**: This package only supports loading images without any annotations for now.

### File structure

Please organize the downloaded dataset in the following file structure:

```
root
├── train
│   ├── n01440764
│   ├── ...
│   └── n15075141
├── val (or valid)
│   ├── ILSVRC2012_val_00000001.JPEG
│   ├── ...
│   └── ILSVRC2012_val_00050000.JPEG
└── test
    ├── ILSVRC2012_test_00000001.JPEG
    ├── ...
    └── ILSVRC2012_test_00100000.JPEG
```

You can use the following commands to extract the files:

```shell
mkdir train val test
tar -xvf ILSVRC2012_img_train.tar -C ./train
tar -xvf ILSVRC2012_img_val.tar -C ./val
tar -xvf ILSVRC2012_img_test_v10102019.tar -C ./test
```

After executing these commands, the validation and test images are extracted to `./val` and `./test`. The training images are still compressed into 1000 tar files in `./train`. To further extract the training images, create and run the following shell script:

```shell
dir=./train
for x in $dir/*tar; do
  filename=$(basename $x .tar)
  mkdir $dir/$filename
  tar -xvf $x -C $dir/$filename
done
rm $dir/*.tar
```

### API Reference

```python
ImageNet(root: str, img_size: int, split: str = 'train', transform_type: Optional[str] = 'resize-crop', transform: Optional[Callable] = None)
```

- `root`: Root directory of dataset.
- `img_size`: Target image size.
- `split`: One of {'train', 'valid', 'test'}.
- `transform_type`: One of {'resize-crop', 'resize', 'none', None}.
  - 'resize-crop': Resize by short side → Crop → RandomHorizontalFlip → ToTensor → Normalize to [-1,1].
  - 'resize': Resize → RandomHorizontalFlip → ToTensor → Normalize to [-1,1].
  - 'none' or None: Do nothing.
- `transform`: A function/transform that takes in an PIL image and returns a transformed version. If provided, `transform_type` will be ignored.

### Example

```python
from image_datasets import ImageNet

root = '~/data/ImageNet/'  # path to downloaded dataset
train_set = ImageNet(root=root, img_size=256, split='train', transform_type=None)
valid_set = ImageNet(root=root, img_size=256, split='valid', transform_type=None)
test_set = ImageNet(root=root, img_size=256, split='test', transform_type=None)
print(len(train_set))  # 1281167
print(len(valid_set))  # 50000
print(len(test_set))   # 100000
print(train_set[0])    # <PIL.Image.Image image mode=RGB size=250x250 at 0x7F6263A32050>
print(valid_set[100])  # <PIL.Image.Image image mode=RGB size=750x550 at 0x7F638B0E3CD0>
print(test_set[1000])  # <PIL.Image.Image image mode=RGB size=500x391 at 0x7F6263A32050>
```
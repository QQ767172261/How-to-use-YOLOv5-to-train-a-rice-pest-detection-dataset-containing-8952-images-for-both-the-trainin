![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4d4e16fb9f8c41119b46d1a1c58fb97c.png)
水稻虫害检测数据集共【8952】张，按照8比2划分为训练集和验证集，其中训练集【7161】张，验证集【1791】张，模型分为【5】类，
分类为：
【'green-leafhopper', 'rice-bug', 'leaf-folder', 'stem-borer', 'whorl-maggot'】
每个类别的图片数量和标注框数量如下：![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/079542bd081f40b49ddcd9a03e789629.png)


green-leafhopper: 图片数【1759】，标注框数【1838】
rice-bug: 图片数【1790】，标注框数【2302】
leaf-folder: 图片数【1815】，标注框数【2602】
stem-borer: 图片数【1773】，标注框数【1916】
whorl-maggot: 图片数【1815】，标注框数【4528】

包含8952张图片的水稻虫害检测YOLO数据集，并且这些图片被划分为训练集和验证集，分别包含7161张和1791张图片。
数据集中有5类不同的虫害：`green-leafhopper`, `rice-bug`, `leaf-folder`, `stem-borer`, 和 `whorl-maggot`。

我们将使用YOLOv5来训练这个模型。以下是详细的步骤和代码示例：

### 项目介绍

#### 数据准备
- **数据集**: 包含8952张图片及其对应的YOLO格式标注文件。
- **标注格式**: YOLO格式，每行表示一个边界框，格式为 `class_id x_center y_center width height`，其中坐标和尺寸都是相对于图像宽度和高度的归一化值。
- **类别**:
  - `green-leafhopper`: 类别ID 0
  - `rice-bug`: 类别ID 1
  - `leaf-folder`: 类别ID 2
  - `stem-borer`: 类别ID 3
  - `whorl-maggot`: 类别ID 4
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/b07871ac290d413c9e1b83a5f04b1391.png)

#### 模型选择
- **YOLOv5**: 使用YOLOv5进行目标检测。YOLOv5是一个广泛使用的实时对象检测系统，具有良好的性能和速度。

#### 功能
- **数据加载**: 自动从指定目录加载图像和标注文件。
- **模型训练**: 使用YOLOv5进行训练。
- **模型评估**: 在验证集上评估模型性能。
- **结果保存**: 保存训练日志和最佳模型权重。

### 代码实现![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/8f2eaae2526845bd8587b330de2c1283.png)



首先，确保你已经安装了YOLOv5库和其他必要的依赖项。你可以通过以下命令安装YOLOv5：

```bash
git clone https://github.com/ultralytics/yolov5
cd yolov5
pip install -r requirements.txt
```

接下来，我们编写代码来组织数据集并训练YOLOv5模型。



### 如何使用这些代码

1. **准备数据**：
   - 确保你的数据集格式正确，包含图像文件夹和对应的标注文件夹。
   - 示例数据结构如下：
     ```
     path/to/dataset/
     ├── images/
     │   ├── image1.jpg
     │   ├── image2.jpg
     │   └── ...
     ├── labels/
     │   ├── image1.txt
     │   ├── image2.txt
     │   └── ...
     ```

2. **替换数据路径**：
   - 在代码中，将 `'path/to/dataset'` 替换为你的数据集路径。
   ```python
   dataset_dir = 'your_dataset_directory'
   ```

3. **运行代码**：
   - 将上述代码复制到你的Python脚本中，并运行该脚本。
   - 确保你已经安装了所需的库：
     ```bash
     git clone https://github.com/ultralytics/yolov5
     cd yolov5
     pip install -r requirements.txt
     ```

### 示例：使用自定义数据集

假设你有一个新的数据集 `my_rice_pest_dataset`，其内容如下：

```
my_rice_pest_dataset/
├── images/
│   ├── image1.jpg
│   ├── image2.jpg
│   └── ...
├── labels/
│   ├── image1.txt
│   ├── image2.txt
│   └── ...
```

你可以按照以下步骤进行替换：

1. **修改数据路径**：
   ```python
   dataset_dir = 'my_rice_pest_dataset'
   ```

2. **运行完整的代码**：
   - 将所有代码整合到一个Python脚本中，并运行该脚本。

### 注释说明

代码中包含了详细的注释，帮助你理解每个部分的功能。以下是关键部分的注释：

- **数据准备**：
  - `split_dataset`: 划分训练集和验证集。
  
- **模型训练**：
  - `train.py`: 使用YOLOv5进行训练。
  
- **模型评估**：
  - `val.py`: 在验证集上评估模型性能。
  
- **可视化预测结果**：
  - `detect.py`: 进行推理并显示预测结果。

### 结果

运行代码后，你将得到以下结果：

1. **控制台输出**：
   - 训练过程中每个epoch的日志信息。
   - 验证集上的评价指标（如mAP）。
   
2. **文件输出**：
   - `runs/train/rice_pest_detection/weights/best.pt`: 最佳模型权重。
   - `runs/val/exp/results.txt`: 验证结果。
   
3. **图像输出**：
   - `runs/detect/exp/sample.jpg`: 带有预测边界的图像。

希望这些详细的信息和代码能够帮助你顺利实施和优化你的项目。如果你有任何进一步的问题或需要更多帮助，请随时提问！

### 运行步骤总结

1. **克隆YOLOv5仓库**：
   ```bash
   git clone https://github.com/ultralytics/yolov5
   cd yolov5
   pip install -r requirements.txt
   ```

2. **准备数据集**：
   - 确保数据集路径正确，并且包含图像和标注文件。

3. **运行训练脚本**：
   ```bash
   python train.py --img 640 --batch 16 --epochs 50 --data ../path/to/dataset/data.yaml --cfg yolov5s.yaml --weights yolov5s.pt --name rice_pest_detection
   ```

4. **评估模型**：
   ```bash
   python val.py --data ../path/to/dataset/data.yaml --weights runs/train/rice_pest_detection/weights/best.pt --conf 0.25 --iou 0.45
   ```

5. **可视化预测结果**：
   ```bash
   source_image = '../path/to/dataset/images/sample.jpg'  # 替换为你要测试的图片路径
   !python detect.py --source {source_image} --weights runs/train/rice_pest_detection/weights/best.pt --conf 0.25 --iou 0.45 --save-txt
   Image(filename='runs/detect/exp/sample.jpg')
   ```

希望这些详细的指导和代码示例能帮助你成功实现和优化你的水稻虫害检测项目。如果有任何问题或需要进一步的帮助，请随时告诉我！


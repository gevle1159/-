# Python OpenCV 图像读写实验

## 实验内容
1. 使用 OpenCV 读取测试图片并输出图像基本信息（宽度、高度、通道数、数据类型）。
2. 显示原始图片，并将彩色图转换为灰度图后显示。
3. 保存灰度图为新文件，并使用 NumPy 对图像进行裁剪、获取指定位置像素值。

## 运行环境
- 系统：WSL Ubuntu 22.04
- Python 版本：3.8+
- 依赖库：opencv-python、numpy、matplotlib

## 运行方法
```bash
# 激活虚拟环境
source .venv/bin/activate

# 安装依赖
pip install opencv-python numpy matplotlib -i https://pypi.tuna.tsinghua.edu.cn/simple

# 运行代码
python main.py

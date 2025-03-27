## 安装 Patpat
感谢你关注Patpat，你的使用就是对我们最大的支持！
### 支持的 Python 版本
Patpat 可运行于 Python3.8 或更高版本。

### 包依赖
Patpat安装时，以下包会自动安装：
* [Requests](https://requests.readthedocs.io/en/latest/) 用于访问公开数据库API
* [Pyteomics](https://pyteomics.readthedocs.io/en/latest/index.html) 用于处理生物数据，例如对FASTA文件的模拟酶切
* [tqdm](https://tqdm.github.io/) 提供进度条支持
* [pandas](https://pandas.pydata.org/docs/)

### 通过 pip 安装 Patpat
**注意：这个方式不会获得最新的更新**
```cmd
pip install patpat
```

### 通过GitHub拉取，并通过UV安装依赖（推荐）
安装前请确保有合适的 Python 环境（>=3.8）
```cmd
git clone https://github.com/PRIDE-Archive/pridepy.git

pip install uv
uv pip install -e .
```


如果你想了解Patpat的使用方法，欢迎继续阅读[快速上手](https://github.com/henry-leo/Patpat/wiki/Patpat-Runtime-Environment_zh)
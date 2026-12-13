# Installation

## 从源码安装

1. 克隆仓库：

    ```bash
    git clone https://github.com/guohuiyuan/comic_downloader.git
    ```

2. 进入项目目录：

    ```bash
    cd comic_downloader
    ```

3. 使用 uv 安装依赖：

    ```bash
    uv sync
    ```

4. （可选）安装文档构建依赖：

    ```bash
    uv sync --group docs
    ```

## 下载二进制文件

请在 [Releases 页面](https://github.com/guohuiyuan/comic_downloader/releases) 查看可用版本。若尚未发布，请按上方步骤从源码安装。

## 运行

```bash
uv run main.py <下载路径>
```

不传路径时默认保存到当前工作目录。

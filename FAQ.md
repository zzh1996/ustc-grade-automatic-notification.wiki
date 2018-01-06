Q: Error: 'module' object has no attribute 'KNearest'

A: 你的 opencv 版本高于所需的 opencv 版本。可能是 pip 安装的高版本覆盖了 apt 安装的版本，可以使用 `sudo apt install --reinstall python-opencv` 回到旧版本。如果还不行，可以尝试使用 Docker 运行，或者使用 Pull requests 中 volltin 提供的修改方案。



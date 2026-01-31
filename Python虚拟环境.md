### Python虚拟环境

+ Ubuntu 20.04.6 LTS

有时候编译老的代码需要用到python2,使用虚拟环境是推荐的方法
```
sudo apt install  python2 python3 python-is-python3 python3-virtualenv
virtualenv --python=python2 ~/.lineage_venv
. ~/.lineage_venv/bin/activate
python --version
deactivate

```
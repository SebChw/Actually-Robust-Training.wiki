To get started, first clone the repo and install our package in editable mode with extra dev options:

```sh
git clone https://github.com/SebChw/art.git && cd art
pip install -e .[dev]
```

If you are to push your code please use

```sh
tox
```
to make sure every check passes

To build documentation use our docs' makefile:
 ```sh
$ cd docs
$ sphinx-apidoc -o .\source\apidocs ..\art\
$ make clean
$ make html
 ```

Notes:
* Import lightning consistent as `lightning`
* [Survey](https://forms.gle/di8NguugL7y5jhkZA) that aims to gather insights and information about the current practices, challenges, and advancements in training deep neural networks.
# install

pip3 install --upgrade pip

pip3 uninstall antlr4-tools
pip3 install antlr4-tools

pip3 uninstall antlr4-python3-runtime
pip3 install antlr4-python3-runtime

# convert gramma
antlr4 -Dlanguage=Python3 -o out Hello.g4
chmod 777 out/*.py

# test gramma
./test.py test.txt

# links

https://www.antlr.org
https://alanhohn.com/posts/2016/antlr-python
https://faun.pub/introduction-to-antlr-python-af8a3c603d23
https://cucurbit.dev/posts/code-formatting-with-antlr-python

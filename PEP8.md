```
pip install --upgrade pip
pip install autopep8 pycodestyle
# use autopep8 to auto style the code.
autopep8 --in-place --aggressive --aggressive <file>.py
# still need to run pycodestyle to check if all pep8
# issues are fixed. If not, fix it manually
pycodestyle <file>.py
```
## Start Unittest
All unittest must pass. If a unittest is broken, change your code to make it pass. It means you have introduced a regression

**Test the whole project**
```bash
pytest freqtrade
```

**Test only one file**
```bash
pytest freqtrade/tests/test_<file_name>.py
```

**Test only one method from one file**
```bash
pytest freqtrade/tests/test_<file_name>.py:test_<method_name>
```
## Test if your code is PEP8 compliant

**Install packages** (If not already installed)
```bash
pip3.6 install flake8 coveralls
``` 
**Run Flake8**
```bash
flake8 freqtrade
```
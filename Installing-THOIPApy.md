## I installed with pip
* pip should already have installed THOIPApy
* test that THOIPApy is installed
  * open a python interpreter (e.g. run `python` from the command line)
  * run `import thoipapy`
  * if there's no error, thoipapy was installed correctly
  * exit back to the command line by typing `exit()`
* troubleshooting
  * ModuleNotFoundError: No module named thoipapy
    * pip might have installed thoipapy into a different version of python. 
    * troubleshoot [pip with multiple python versions](https://stackoverflow.com/questions/2812520/pip-dealing-with-multiple-python-versions)

## I didn't use pip!

If you downloaded THOIPApy from GitHub directly:
  * find the "setup.py" in the thoipapy directory
  * navigate to that directory from the command line
  * run `python setup.py develop` or  `python setup.py install`
* pip should already have installed THOIPApy
* you can test this by going into a python interpreter (e.g. run `python` from the command line), and then from inside the python interpreter, try to import the thoipapy package `import thoipapy`
  * if there's no error, thoipapy was installed correctly
  * if you get an error, pip might have installed thoipapy into a different version of python. This might require a bit of troubleshooting to fix.
  * if you downloaded THOIPApy from GitHub rather than installing via pip, find the "setup.py" in the thoipapy directory, navigate to that directory from the command line, and run `python setup.py develop` to register.
## Command-line method

* Create your input files as described in [[THOIPA input]]
* Find the location of the predict.py file (e.g. C:\programdata\anaconda3\lib\site-packages\thoipapy\predict.py)
  * from the command line, run `pip show thoipapy`
  * navigate to the directory shown in "Location", e.g. C:\programdata\anaconda3\lib\site-packages
  * navigate to subfolder thoipapy\thoipapy, which should contain the "predict.py" file
* from command line, run:
> python predict.py -d C:\path\to\your\files\input

If you have trouble, try finding and using the full python and predict.py path, e.g.

> C:\ProgramData\Anaconda3\python.exe C:\programdata\anaconda3\lib\site-packages\thoipapy\predict.py -d C:\path\to\your\files\input

* by default, output files will be saved in a neighbouring output folder C:\path\to\your\files\output

## Direct python method
* see the notes under [[Direct python method]]

## Make your own method
* If you have suggested improvements, please fork the repository and make a pull request.
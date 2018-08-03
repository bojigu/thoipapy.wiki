## Command-line method

* Create your input files as described in [[THOIPA input]]
* Find the location of the thoipa.py file (e.g. C:\programdata\anaconda3\lib\site-packages\thoipapy\thoipa.py)
  * from the command line, run `pip show thoipapy`
  * navigate to the directory shown in "Location", e.g. C:\programdata\anaconda3\lib\site-packages
  * navigate to subfolder thoipapy\thoipapy, which should contain the "thoipa.py" file
* from command line, run:
> python thoipa.py -d C:\path\to\your\files\input

If you have trouble, try finding and using the full python and thoipa.py path, e.g.

> C:\ProgramData\Anaconda3\python.exe C:\programdata\anaconda3\lib\site-packages\thoipapy\thoipa.py -d C:\path\to\your\files\input

* by default, output files will be saved in a neighbouring output folder C:\path\to\your\files\output

## Direct python method
* see the notes under [[Direct python method]]

## Make your own method
* If you have suggested improvements, please fork the repository and make a pull request.
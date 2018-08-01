* Create your input files as described in [[Creating input file]]
* Find the location of the thoipa.py file (e.g. C:\programdata\anaconda3\lib\site-packages\thoipapy\thoipa.py)
  * from the command line, run `pip show thoipapy`
  * navigate to the directory shown in "Location", e.g. C:\programdata\anaconda3\lib\site-packages
  * navigate to subfolder thoipapy\thoipapy, which should contain the "thoipa.py" file
* from command line, run:
> python thoipa.py -d C:\path\to\your\files\input

You can use the full thoipa.py path, e.g.

> python C:\programdata\anaconda3\lib\site-packages\thoipapy\thoipa.py -d C:\path\to\your\files\input

* by default, output files will be saved in a neigbouring output folder C:\path\to\your\files\output

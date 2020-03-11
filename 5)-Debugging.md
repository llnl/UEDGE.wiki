With GDB:

If haven't done so, recompile with the debug flag -g in Makefile.Forthon. Next, go to the directory where the studied case is, start gdb with python, and run your upper level script there:

* cd _your_path_
* gdb python
* (gdb) run _your_script_.py


With TotalView:

* start TotalView
* start a new Program Session
* In File Name put your Python executable, e.g., /usr/local/anaconda/bin/python
* In Arguments put your upper level script, e.g., runcase.py
* Press LOAD SESSION button
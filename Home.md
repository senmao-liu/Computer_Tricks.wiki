1. How to install python packages to local/server from github:
    * `pip install git+https://github.com/jkbr/httpie.git` (the web address is the github package home page)
1. How to run Jupyter notebook via unix commands
    * Just run `runipy ./XXX/xxx.ipynb`
    * Use `runipy -o ./XXX/xxx.ipynb` to save the output back to the notebook file
    * Use `runipy MyNotebook.ipynb OutputNotebook.ipynb` to save the output as a new notebook
    * Use `runipy MyNotebook.ipynb --html report.html` to generate an HTML report for the output
1. Unix backend screen commands (`ls` is list, `S` is start, `r` is resume)
    * `screen -ls`: show list of screens
    * `screen -S SessionName`: start a new screen
    * `screen -r SessionName`: resume an existing session
1. Disk space/usage
    * `du`: disk usage, check sizes of a folder and all sub-folders (`-h` option to make it human readable)
    * `df`: disk free space for whole computer (`-h` option available as well)
1. Memory usage
    * `top`: show top programs for memory usage (`htop` is better for human readable)
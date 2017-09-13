1. How to install python packages to local/server from github:
    * `pip install git+https://github.com/jkbr/httpie.git`
2. How to run the command
    * Just run `runipy ./XXX/xxx.ipynb`
    * Use `runipy -o ./XXX/xxx.ipynb` to save the output back to the notebook file
    * Use `runipy MyNotebook.ipynb OutputNotebook.ipynb` to save the output as a new notebook
    * Use `runipy MyNotebook.ipynb --html report.html` to generate an HTML report for the output
3. Screen commands
    * `screen -ls`: show list of screens
    * `screen -S SessionName`: start a new screen
    * `screen -r SessionName`: resume an existing session

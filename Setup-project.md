# Notes on setting up a new flask project

_Written for windows vscode_

- Setup dev environment
  - Create virtual environment
    - `python -m venv .venv`
  - Add path to python interpreter from new virtual environment to IDE
    - in vscode this is done with a prompt or by 
      - doing `CTRL-SHIFT-P` 
      - Pressing `Python: Select Intepreter` option
      - Selecting `python.exe` in the `venv` folder
  - Activate venv
    - In vscode, this is automatically enabled when relaunching powershell after python venv intepreter is selected

- Setup flask & run
  - `python -m pip install flask`
- create requirements.txt
  - `pip freeze > requirements.txt`
- Run flask app (after creating flask code)
  - Tell flask where the python file is by setting env variable
    - unix; `export FLASK_APP=flashcards.py`
    - windows: `set FLASK_APP=flashcards.py` then `$env:FLASK_APP = "flashcards.py"`
  - Set environment type
    - windows `set FLASK_ENV=development` then `$env:FLASK_ENV = "development"`
    - this enables some features like debugger for development
  - Run app
    - `flask run`
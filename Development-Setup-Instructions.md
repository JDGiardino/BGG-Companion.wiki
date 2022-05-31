This walkthrough is a how-to for setting up your system to develop and run locally the BGG-Companion app.

## Poetry 

This project uses Python in the backend using Flask as a Python web framework.  We use Poetry as the dependency management and packaging tool for Python.  There's documentation to follow [here](https://python-poetry.org/docs/) or you could install these dotfiles [here](https://github.com/JDGiardino/dotfiles).  

Once Poetry is on your machine and you've cloned this repository you can simply preform a `poetry install` in the root directory of the repo to install all project dependencies.

## Development Server 

To run the application locally you can run `poetry run flask run` and boot-up a local dev server.
<img width="591" alt="Screen Shot 2022-05-31 at 11 16 15 AM" src="https://user-images.githubusercontent.com/14614633/171208738-e3176dcf-831d-469d-b5fa-8e6cdcf11920.png">

Then open the local server IP in your browser plus the endpoint you want to hit.  At the time of writing this doc, /home is the primary endpoint.  You can also see [app.py](https://github.com/JDGiardino/BGG-Companion/blob/main/app.py) for all Flask endpoints.

<img width="795" alt="Screen Shot 2022-05-31 at 11 17 02 AM" src="https://user-images.githubusercontent.com/14614633/171209170-ec8b4408-5f01-4a9b-be9e-a60be5fffe01.png">


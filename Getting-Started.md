1. Clone Repository
   `https://github.com/keeradfun/todo-api-flask.git`
2. Create virtual environment and activate

   - Linux :

   ```
   python -m venv env
   source env/bin/activate
   ```

   - Windows :

   ```
   python -m venv env
   env\Script\activate.bat
   ```

3. Go to project root and install all the requirements from requirements.txt
   ```
   cd todo-api-flask
   python -m pip install -r requirements.txt
   ```
4. Rename/Copy Sample Environment File:

   ```
   cp sample-env .env
   ```

5. Edit the Environment File:
   Open the .env file in a text editor and update it with the appropriate settings for your environment, such as database connection details or API configurations.

6. Run the Development Server:
   ```
    flask --app app --debug run
   ```
   This command will start the development server for the Todo API Flask application.


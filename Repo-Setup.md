# Clone the Repository
Navigate to a directory you want to keep your repository in. Run `git clone --recursive git@github.com:CWRUbotixROV/rov-vision-22.git`.

# Install Virtualenvwrapper
### Windows:
Run `pip install virtualenvwrapper-win`

### Linux/Mac:
Run `pip install virtualenvwrapper`. Then follow the instructions under the section "Shell Startup File" found here: https://virtualenvwrapper.readthedocs.io/en/latest/install.html#shell-startup-file

# Create a new environment
Run `mkvirtualenv rov`
This creates a new environment named rov.

If you already have this virtual environment from last year, first delete it using `rmvirtualenv rov`.

# Activating the environment
To activate, run `workon rov`

To deactivate, run `deactivate`

# Install Libraries
Make sure the rov environment is activated first. Then run `pip install -r requirements.txt`.

We also need to add the path to our vision code: `add2virtualenv <path to git repo>/rov-vision-22`



# EULA Wiki
A simple web application that tells you if your end-user license agreement is ethical and summarizes your document for easy understanding.

## Virtual Environment
There are several required packages to run the model, so consider setting up a virtual environment. This is, however, optional.

[Install, Create, and Activate a Virtual Environment](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/)

## Setup

To clone and run this application, you will need [Git](https://git-scm.com), [Python 3.8.5](https://www.python.org/downloads/release/python-385/), and [Node.js](https://nodejs.org/en/download/) (which comes with [npm](http://npmjs.com)) installed on your computer. Begin by cloning repository:

```bash
# Clone this repository
$ git clone https://github.com/cs130-w21/22.git

# Go into the repository
$ cd 22
```

Download the [machine learning model](https://drive.google.com/file/d/1zrMjfwqDHHSCeRlho4C0-iOQ90r5XvwK/view) and place the tarball into the `backend/` folder, set up, and run Flask server:

```bash
# Go into backend/ folder
$ cd backend

# Run script to set up folder for model
$ ./fetch_model.sh

# Install Python dependencies
$ pip3 install -r requirements.txt

# Set environment variable
$ export FLASK_APP=flaskApi.py

# Run Flask app
$ flask run
```

In a new terminal, install dependencies and run the frontend with npm:

```bash
# Install dependencies
$ npm install

# Run the app
$ npm start
```

Or, use [yarn](https://yarnpkg.com/):

```bash
# Install dependencies
$ yarn install

# Run the app
$ yarn start
```

## Instructions
The EULA.AI operates with two types of input: a EULA as a pdf and a EULA as text. 

### EULA as text
1. Select the 'Text Input' tab on the left.
2. Copy your text into the input window.
3. Click 'Calculate'. Your results should automatically display on the right when ready.

### EULA as a PDF
1. Select the 'Upload PDF' tab on the left.
2. Either drag your file into the window or browse your computer for the file. The application will only work properly when given a PDF document.
3. Wait for the file to finish uploading and click 'Calculate'. Your results should automatically display on the right when ready.
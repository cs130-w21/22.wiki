# EULA Wiki
EULA.AI takes an EULA and provides a summary and ethical review.

## Running EULA.AI Locally
Pull this Github repository. There are several required packages to run the model, so consider setting up a virtual environment. This is, however, optional.

[Install, Create, and Activate a Virtual Environment](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/)

Here is a list of dependencies required to run the model:

[python==3.8.5](https://www.python.org/downloads/)

[numpy==1.19.5](https://numpy.org/install/)

[pandas==1.2.1](https://pandas.pydata.org/pandas-docs/stable/getting_started/install.html)

[torch==1.7.1](https://pytorch.org/get-started/locally/)

[transformers==4.2.2](https://huggingface.co/transformers/installation.html)

[flask==1.1.2](https://flask.palletsprojects.com/en/1.1.x/installation/)

[pdfminer.six==20201018](https://pypi.org/project/pdfminer.six/)

[npm==6.14.4](https://www.npmjs.com/get-npm) + dependencies

```
python==3.8.8
torch==1.7.1
transformers==4.2.2
numpy==1.19.5
pandas==1.2.1
pdfminer.six
flask
```
After installing the packages, navigate to 22/backend/ and run flaskApi.py.
```
python3 flaskApi.py
```
Then navigate to 22/frontend/ and run these commands:
```
npm install
npm start
```
A web page should open.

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
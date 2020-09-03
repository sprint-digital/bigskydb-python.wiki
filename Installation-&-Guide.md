## Requirements:
- Python 3.6 or above
- PIP 
- virtualenv (optional but better to have this). Installation instruction: https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/

## Installation:
- if using virtualenv, activate the virtualenv
- `pip install -r requirements.txt`


Run `python upload_zip.py -i <inputfilename.zip> -d <device_id>`. 

Another option is `python upload_zip.py --input="<inputfilename.zip>" --device_id="<device_id>"`
- `device_id` is the system_device_id from the backend
- all zips that are going to be uploaded need to be placed into zips folder inside this project. The filename format will be `zipfile.zip`




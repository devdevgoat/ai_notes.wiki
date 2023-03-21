Trying to get the webui working on Ubuntu 20.04. Trying to run the webui.sh script from scratch files with error:

```Torch is not able to use GPU; add --skip-torch-cuda-test to COMMANDLINE_ARGS variable to disable this check'```

Tried the following so far:
* Install python 3.10, have to update ppa to deadsnake
* install python3.10-venv
* replace venv folder with new python3 version using command

```python3.10 -m venv venv```

* Get same error. Can't even import torch
* Activate the venv

```source venv/bin/activate```

* Install requirements file

```python3.10 -m pip install -r requirements.txt ```

* Can import torch now, but is_available() still returns false:

<img width="526" alt="image" src="https://user-images.githubusercontent.com/1544448/226658398-17dc0749-0c13-4345-9458-c2efbcde87cc.png">

* 
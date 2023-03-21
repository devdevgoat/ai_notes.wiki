Trying to get the webui working on Ubuntu 20.04. Trying to run the webui.sh script from scratch files with error:

```Torch is not able to use GPU; add --skip-torch-cuda-test to COMMANDLINE_ARGS variable to disable this check'```

Tried the following so far:
* Install python 3.10, have to update ppa to deadsnake
* install python3.10-venv
* replace venv folder with new python3 version using command

```python3.10 -m venv venv```

* Get same error

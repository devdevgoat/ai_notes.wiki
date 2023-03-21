# [Web UI](https://github.com/AUTOMATIC1111/stable-diffusion-webui#installation-and-running)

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

* List torch details:

```python3.10 -m torch.utils.collect_env```

<img width="638" alt="image" src="https://user-images.githubusercontent.com/1544448/226663901-17923909-dc65-4cf6-baff-5a26c71f439b.png">


* check cuda toolkit version shows no cuda installed

```nvcc --version```

<img width="539" alt="image" src="https://user-images.githubusercontent.com/1544448/226663742-15c9a128-5df5-4216-8a3e-00a2ab3011a0.png">

* Should probably install the Nvidia drivers and cuda toolkit, but want to be able to install multiple versions... maybe a container would be better for this part? Let's just install the default toolkit first and see what happens: 

```sudo apt install nvidia-cuda-toolkit```


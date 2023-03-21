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

<img width="628" alt="image" src="https://user-images.githubusercontent.com/1544448/226665130-cb16dfc9-bdae-4a2e-89a7-809b38014738.png">

* Ok that didn't work, it auto installed 10.1.243
<img width="323" alt="image" src="https://user-images.githubusercontent.com/1544448/226667061-c75ed4be-cf9c-49ae-aefa-6e16e2f41a70.png">

* I need 11.7 for sd webui I think... [cuda toolkit archive](https://developer.nvidia.com/cuda-toolkit-archive)

```sh
wget https://developer.download.nvidia.com/compute/cuda/11.7.0/local_installers/cuda_11.7.0_515.43.04_linux.run
sudo sh cuda_11.7.0_515.43.04_linux.run
```

<img width="571" alt="image" src="https://user-images.githubusercontent.com/1544448/226670744-bf166edf-f8b1-4cae-a68a-eda4ff24267e.png">
<img width="644" alt="image" src="https://user-images.githubusercontent.com/1544448/226671166-3ae50022-7905-4c33-b274-32634f2425ee.png">

* Looks better: 
<img width="643" alt="image" src="https://user-images.githubusercontent.com/1544448/226672029-e05b13b8-a7b3-4adc-98c6-7666ded8c1f3.png">

* Success! Pass the first hurdle:
<img width="534" alt="image" src="https://user-images.githubusercontent.com/1544448/226672317-67492d00-7ef5-4af1-b9a5-a92ed2bb59a2.png">

* Webui.sh auto downloads the 1.5 model though... I wanted to use the one on my m.2 drive.... need to fix that:
<img width="639" alt="image" src="https://user-images.githubusercontent.com/1544448/226673019-6f856b23-41dc-4398-9c35-280f918fc542.png">

* Want to access this from external, so change line 255 in webui.py to 
```py
share=True,
```

* Works!
<img width="1234" alt="image" src="https://user-images.githubusercontent.com/1544448/226713382-69f78a29-51e5-4737-a4c2-c107531fc548.png">

* Let's use the model on the m.2 drive:
```
ln -s /mnt/nvme1n1/Models/stable-diffusion-v1-5/v1-5-pruned-emaonly.safetensors ~/code/sd/stable-diffusion-webui/models/Stable-diffusion/v1-5-pruned-emaonly.safetensors
```

* Def runs faster! Let's try sd 2.1

```sh
cd /mnt/nvme1n1/Models
git clone https://huggingface.co/webui/stable-diffusion-2-1
ln -s /mnt/nvme1n1/Models/stable-diffusion-2-1/v2-1_768-ema-pruned.safetensors ~/code/sd/stable-diffusion-webui/models/Stable-diffusion/
```

* Bombs with console error:
<img width="641" alt="image" src="https://user-images.githubusercontent.com/1544448/226721300-0ab8e026-e25a-451a-9201-3023e2091e92.png">


* Trying with no half
```$ ./webui.sh --no-half```

* works!!
<img width="1247" alt="image" src="https://user-images.githubusercontent.com/1544448/226721523-dedfbdf3-1ad2-40c4-9fb5-b9511dccb1d7.png">

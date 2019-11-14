
# Compiling and Running a Tensorflow Models using tvm in CPU.

First install TVM and LLVM as above wiki.

### Creating  an anaconda environment

Then you should create an anaconda environment using bellow commands. For this task you should create the anaconda environmet using python version 3. Following commands are for create an anaconda environment with name **my_env** with python version 3.

`$ conda create --name my_env python=3`

**Note:** If you haven't install anaconda you must install anaconda on you PC before creating anaconda environment. Follow this Tutorial to install anaconda.

[How To Install Anaconda on Ubuntu 18.04 ](https://www.digitalocean.com/community/tutorials/how-to-install-anaconda-on-ubuntu-18-04-quickstart) 

After creating the environment you can activate the environment as follow.

`$ conda activate my_env`

Then it should be activated the anaconda environment which created by you. It can be noticed by seen  as follows in the terminal.

_(my_env) udith@udith-X5p55LAB:~/tem$_

If you want to deactivate the conda environment you can do it as follows.

`$ conda deactivate`

### Installing Tensorflow on anaconda environment.

Then on your anaconda environment which you were built you should install packages which needed to run tensorflow models. Therefore activate your anaconda environment if you haven't activated and install packages which you needed. On **activated conda environment**,

First install **antlr-4** package using bellow command.

`$ conda install -c conda-forge antlr`

Then install **python-runtime** package using commands bellow.

`$ conda install -c carta antlr4-python3-runtime`

Then install **tensorflow version 1.12** in that environment. Tensorflow 1.12 is the most compatble version with TVM time which this article is written.

`$ conda install -c anaconda tensorflow==1.12`

### Installing missing packages and run tensorflow model on CPU.

Then we should install some other packages which needed. Those can be install by using bellow commands. (To do this task it must be your conda environment is activated.)

`$ conda install -c anaconda decorator`

`$ conda install -c conda-forge requests`

`$ conda install -c conda-forge pillow`

Now you can run your tensorflow model by using TVM. You should download or write your tensorflow python script and try bellow commands. You can download example tensorflow model from the link given bellow.

[Tensorfolw example](https://docs.tvm.ai/tutorials/frontend/from_tensorflow.html#sphx-glr-tutorials-frontend-from-tensorflow-py)

First source **.bashrc** script in home directory using bellow command.

`$ source ~/.bashrc`

Then activate the anaconda environment which have been created if you haven't activate your conda environment as above.

`$ conda activate environment_name`

Then finally you can run **tensorflow script** as bellow. Change the directory to the directory which contains the python script and run the script.

`$ python from_tensorflow.py`

If it says any package is missing you should install those packages and try to run the python script again.


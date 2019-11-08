Welcome to the tvm_tensorflow wiki!
# Compile and Run a Tensorflow Models using tvm in CPU

first install TVM and LLVM as above wiki.

$ conda create --name my_env python=3
$ conda activate my_env
$ conda deactivate

Then on anaconda environment which you were built,

first install antlr-4 using bellow command.

$ conda install -c conda-forge antlr

Proceed ([y]/n)? y

then install python-runtime using commands bellow.

$ conda install -c carta antlr4-python3-runtime

Proceed ([y]/n)? y
then install tensorflow version 1.12 in that environment. Tensorflow 1.12
$ conda install -c anaconda tensorflow==1.12

$ source ~/.bashrc

$ conda activate my_env

$ conda install -c anaconda decorator

$ conda install -c conda-forge requests

$ conda install -c conda-forge pillow

(my_env) udith@udith-X5p55LAB:~/tem$ python from_tensorflow.py




## Download
Type the following in your terminal:  
```
git clone https://github.com/tyiannak/pyAudioAnalysis.git
```

In order to be able to call the pyAudioAnalysis library from any path you need to add the folder that contains it in the ```~/.bashrc``` file. In particular, add a line as the follow in ```~/.bashrc```:

```
export PYTHONPATH=$PYTHONPATH:"/home/bla/bla"
```

(use the exact path where the ```pyAudioAnalysis``` folder is contained - without the ```pyAudioAnalysis``` name, e.g. if the library is contained in ```/home/tyiannak/Research/libraries/pyAudioAnalysis```, then use ```/home/tyiannak/Research/libraries``` in the ```bashrc``` file)

Then, you need to update the path details:

```
 source ~/.bashrc
```


## Dependencies
Below you can find a list of library dependencies, along with the Linux commands to install them. 
 * MLPY
```
wget http://sourceforge.net/projects/mlpy/files/mlpy%203.5.0/mlpy-3.5.0.tar.gz
tar xvf mlpy-3.5.0.tar.gz
cd mlpy-3.5.0
sudo python setup.py install
```
 * NUMPY
 ```
sudo apt-get install python-numpy
```
 * MATPLOTLIB
 ```
sudo apt-get install python-matplotlib
```
 * SCIPY 
 ```
sudo apt-get install python-scipy
```
 * GSL
 ```
sudo apt-get install libgsl0-dev
```
 * SKLEARN
```
sudo apt-get install python-sklearn
 ```
 * Simplejson
```
sudo easy_install simplejson
 ```
 * eyeD3
```
sudo apt-get install python-eyed3
 ```

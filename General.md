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

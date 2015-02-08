## Fixed-segment Segmentation & Classification
TODO COMMENTS HERE. Function `mtFileClassification` from `audioSegmentation.py`.

Example:
```
from pyAudioAnalysis import audioSegmentation as aS
[segs, classes] = aS.mtFileClassification("data/speech_music_sample.wav", "data/svmSM", "svm", True)
```
Command-line use:
```
python audioAnalysis.py -segmentClassifyFile <method(svm or knn)> <modelName> <fileName>
```
Example:
```
python audioAnalysis.py -segmentClassifyFile svm data/svmSM data/speech_music_sample.wav 
```
## Speaker Diarization
TODO 


## Audio thumbnailing

[Audio thumbnailing] is an important application of music information retrieval that focuses on detecting instances of the most representative part of a music recording. In `pyAudioAnalysisLibrary` this has been implemented in the `musicThumbnailing(x, Fs, shortTermSize=1.0, shortTermStep=0.5, thumbnailSize=10.0)` function from the `audioSegmentation.py`. The function uses the given wav file as an input music track and generates two thumbnails of `<thumbnailDuration>` length. It results are written in two wav files `<wavFileName>_thumb1.wav` and `<wavFileName>_thumb2.wav`

It uses `selfSimilarityMatrix()` that calculates the self-similarity matrix of an audio signal (also located in `audioSegmentation.py`)

Command-line use:
```
python audioAnalysis.py -thumbnail <wavFileName> <thumbnailDuration>
```
[Audio thumbnailing]: https://www.google.gr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&sqi=2&ved=0CB4QFjAA&url=http%3A%2F%2Fmusic.ucsd.edu%2F~sdubnov%2FCATbox%2FReader%2FThumbnailingMM05.pdf&ei=pTX_U-i_K8S7ObiegMAP&usg=AFQjCNGT172T0VNB81IizPOyIYi3f58HJg&sig2=WAKASz6pvddafIMQlajXiA&bvm=bv.74035653,d.bGQ

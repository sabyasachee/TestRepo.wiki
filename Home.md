# **Knowledge Transfer and Boosting Approach to Affect Prediction in Movies**

## Table of Contents
1. [Abstract](#abstract)
2. [Dataset](#dataset)
3. [Features](#features)
***

### Abstract <a name="abstract"/>
We intend to predict continuous valence and arousal affect values for movies in the LIRIS-ACCEDE dataset, as part of MediaEval 2016. Due to the constraint of limited availability of in-domain data, we first learn models for a larger dataset of short video clips and adapt those to make predictions on the data of interest (Knowledge Transfer or KT). GB (Gradient Boosting) farther updates these predictions based in models learnt on in domain data. We achieve a Concordance Correlation Coefficient (CCC) values of 0.13 and 0.27 for valence and affect prediction against a baseline of 0.12 and 0.11 respectively. 

### Dataset <a name="dataset"/>
The LIRIS-ACCEDE dataset consists of 30 movies of length varying from 3 to 28 minutes. A set of ten annotators rate each movie for the affective dimensions of arousal and valence at a frame rate of 1 sample per second, within a range of -1 to 1. The final ratings are obtained as frame-wise mean of annotations from each annotator.

### Features <a name="features"/>
We use an assembly of audio-visual features as shown in the table below. Due to different frame rates, we synchronise the features with the annotations by computing statistics on the features along a temporal window with a shift of 1 second, thereby obtaining a feature vector for each second. The statistics computed are - mean, median, standard deviation, kurtosis, lower quartile, upper quartile, minimum, maximum and range. We choose the length of the temporal windows by maximising the mutual information between the computed features and affective dimension labels of the training set.

| Source | Features                           | FPS | Toolbox |
|--------|------------------------------------|-----|---------|
| Visual | Luminance, Intensity, Optical Flow | 30  | OpenCV  |
| Audio  | MFCC, Voicing Probability, Harmonic to Noise Ratio, Zero Crossing Rate, Crossing Rate, Fundamental Frequency, Log Energy, Chroma features (12 Semitones) | 100 | OpenSmile | 

### Methodology <a name="methodology">


### Results <a name="results">
| Model | Valence | Arousal |
|-------|---------|---------|
|Linear Regression|0.06|0.06|
|Linear Regression + FS|0.07|**0.11**|
|Ridge Regression|0.04|0.03|
|Ridge Regression + FS|0.04|0.10|
|Neural Networks|**0.12**|0.02|
|**Knowledge Transfer**|**0.13**|**0.22**|
|**Gradient Boosting**|**0.13**|**0.27**|
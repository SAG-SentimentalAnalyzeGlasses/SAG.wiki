
## Required Technology for implementation
### Prerequisite
> -	JAVA
> -	import numpy as np
> -	import pandas as pd
> -	from tensorflow import keras
> -	from tensorflow.keras.models import load_model
 
### Models
> -	**Model.h5**

>      Can do preprocessing of text data and analyze emotions
> -	**model300.tflite**

>      Can crop the face and analyze emotions

### Server
> Server to store Model

> Receive text data from app and send the result

### Api
> Google STT

### Files
> -	CameraActivity.java

>      Get image from camera in real time & record speech
> -	FacialExpressionRecognition.java

>      Load model & analyze emotions
> -	MainActivity.java

>      Main
> -	Activity_camera.xml

>      Show line chart of model results
> -	Activity_main.xml

>      Main xml file

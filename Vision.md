# Vision

***

## Tensorflow

***

### loadModelFromAsset()
* tfod.loadModelFromAsset(_TFOD Model file name_, _string array of labels_);

**1. Information**
* Date Created: 10/11/2022
* Last Date Edited: 10/11/2022
* Author: Gregory Lui
* Contributor(s): Gregory Lui

**2. Description**
> Calls TensorFlow Object Detection Model from file stored locally on control hub/android studio.

**3. Parameters**
> "_TFOD Model file name_"
* data type: String
* description: File name of TensorFlow Object Detection Model file.
> "_string array of labels_"
* data type: 1D String Array
* description: String Array of Labels TensorFlow Object Detection Model calls and checks for.

**4. Additional Notes**
* Use when file is an asset within Android Studio.

**5. Images**

**6. References/Links**

***

### loadModelFromFile()
* tfod.loadModelFromFile(_TFOD Model file path_, _string array of labels_);

**1. Information**
* Date Created: 10/11/2022
* Last Date Edited: 10/11/2022
* Author: Gregory Lui
* Contributor(s): Gregory Lui

**2. Description**
> Calls TensorFlow Object Detection Model from file stored on driver hub.

**3. Parameters**
> "_TFOD Model file path_"
* data type: String
* description: File path including file name of TensorFlow Object Detection Model file. File type: .tflite
* example: "content://com.android.externalstorage.documents/document/primary%3AFIRST%2Ftflitemodels%2FTFODmodel.tflite";
> "_string array of labels_"
* data type: 1D String Array
* description: String Array of Labels TensorFlow Object Detection Model calls and checks for.

**4. Additional Notes**
* Use when file is located within driver hub

**5. Images**

**6. References/Links**
[Origin]("content://com.android.externalstorage.documents/document/primary%3AFIRST%2Ftflitemodels%2FTFODmodel.tflite")


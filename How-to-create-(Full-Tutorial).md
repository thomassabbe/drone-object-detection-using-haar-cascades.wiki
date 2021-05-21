_Any tutorial that is explained below uses the file/map structure as cloned. No changes were made._

Make sure to have installed OpenCV for Python!
&nbsp;
## 1. Object detection: example (tutorial)
1. Open 'object_detection.py' under ../scripts in any Python IDE
1. Tweak the parameters as shown in 'object_detection.py'
1. If you wish to detect other objects (than a cross), please use another cascade.xml file under '../data/cascade/cascade.xml'
1. If you want to detect just one time, use 'radialdistance, theta = visual_algorithm(...)' and disable debugging.
1. You're all set up!

Result: '175.6012946450045 130.38404810405297', radial distance and theta angle for only one detection! _(visual_algorithm(0.1, 0, "red", False, ''))_
&nbsp;
## 2. Color detection: example (tutorial)
1. Open 'color_detection.py' under ../scripts in any Python IDE
1. Place your image in a folder to your desire, under the root project folder.
1. Tweak the parameters as shown in 'color_detection.py'
1. If you wish to see your results plotted in a 3D plot, please set the bools to True.
1. You're all set up!

Result: 

![example-image_](https://user-images.githubusercontent.com/39916843/119110911-d9c2aa80-ba22-11eb-81f8-07c0f0d92ac2.png) _Observed image_

![example-image_](https://user-images.githubusercontent.com/39916843/119110411-6ae55180-ba22-11eb-8af1-4855b286ceed.png) _For HSV_

![example-image_](https://user-images.githubusercontent.com/39916843/119110596-9ff1a400-ba22-11eb-80ad-ca55d993ffc8.png) _For RGB_
&nbsp;
## 3. Accuracy test: example (tutorial)
1. Open 'accuracy_test.py' under ../scripts in any Python IDE
1. Tweak the parameters as shown in 'accuracy_test.py'
1. Paste your sample images (images you want to test your cascade.xml file on) in the sample images folder path. Same for export.
_If you wish to detect other objects (than a cross), please use another cascade.xml file under '../data/cascade/cascade.xml'_
1. You're all set up!

Result: 

![example-image_](https://user-images.githubusercontent.com/39916843/119108193-3cff0d80-ba20-11eb-912f-50715646fff1.png)

_(This is console output when running the script.)_

![example-image_](https://user-images.githubusercontent.com/39916843/119108324-5e5ff980-ba20-11eb-8239-9415b80e0162.png)

_(This is text output from 'accuracy_results.txt')_

&nbsp;
## 4. Data augmentation: example (tutorial)
1. Open 'data_augmentation.py' under ../scripts in any Python IDE
1. Tweak the parameters as shown in 'data_augmentation.py'
*Attention! This method uses other syntaxis than the definitions above. Please be careful when chosing directories.
*Also, very important (see FAQ): Your sample images have to be in the subfolder of the folder you've chosen for import_images.
1. You're all set up!

Result: 

_One sample image:_

![SamplePlot](https://user-images.githubusercontent.com/39916843/119113346-4d65b700-ba25-11eb-8dee-402521f1499f.png)

_Created 8 augmented images from 1 sample image:_

![image](https://user-images.githubusercontent.com/39916843/119113194-23ac9000-ba25-11eb-9b83-60d23c839a79.png)

&nbsp;
## 5. Color plotting: example (tutorial)
1. Open 'plotcolor.py' under ../scripts in any Python IDE
1. Tweak the parameters as shown in 'plotcolor.py'
1. You're all set up!

Result: 

_Color of one image its pixels (remark: Red and Green values are 0, which is normal!):_

![image](https://user-images.githubusercontent.com/39916843/119114537-8b170f80-ba26-11eb-9251-6503db21fd70.png)


## If you'd still have any questions, please watch the video below to see a practical demo on how to use the repository correctly.
_This video was made after first creation of the repository. Some things already may have changed. Please read the information above if you have further questions, but not about the video. If you'd have problems, post an issue or contact me through my email._

[![Explanation of repository 'drone object detection using haar cascades' (Practical Tutorial)](http://img.youtube.com/vi/_pKXK4r-oxs/0.jpg)](https://www.youtube.com/watch?v=_pKXK4r-oxs "Explanation of repository 'drone object detection using haar cascades' (Practical Tutorial)")

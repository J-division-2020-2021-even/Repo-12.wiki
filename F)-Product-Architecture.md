### Clustering of Subsystems:


![Product](https://user-images.githubusercontent.com/83585198/123086599-3ad60780-d441-11eb-942d-817f8b4c2a2f.png)

![PRODUCT](https://user-images.githubusercontent.com/83585198/123086245-cd29db80-d440-11eb-8ca8-849e958d1268.png)

### Subsystems involved:
1. Power supplying unit
2. Input unit
3. Arm movement unit


### Interactions between the subsystems:
  TABLE 1
  |Subfunction|Interaction|Yes/No|Justification|
  |-----------|-----------|------|-------------|
  ||Data|Yes|If paper is sensed, signal is sent to S2|
  |S1->S2|Material|No| No materials are transfered|
  ||Energy|Yes|Motor activation id done|
  ||Spatial|Yes|Paper with its clip in contact with S2|
  |-|-|-|-|
  ||Data|No|The data is not sent directly|
  |S1->S3|Material|No|No material is transfered directly or indirectly|
  ||Energy|Yes|The energy of the activated motor moves the arm|
  ||Spatial|Yes|Paper and the writing object will be held with clip|
  |-|-|-|-|
  


  TABLE 2
   |Subfunction|Interaction|Yes/No|Justification|
   |-----------|-----------|------|-------------|
   ||Data|Yes|The data sent from the S1 is received as paper is held|
   |S2->S1|Material|No|No material is transfered from S2 to S1|
   ||Energy|Yes|The energy of motor activation is received|
   ||Spatial|Yes|Paper sensing unit and input unit are connected|
   |-|-|-|-|
   ||Data|Yes|The programmed data is received from S2|
   |S3->S2|Material|No|From S3 t S2 there is no material transfer|
   ||Energy|Yes|The energy of motor activation is is received from S2 |
   ||Spatial|Yes|S3 and S2 are connected with mechanical support|
   |-|-|-|-|
  
   
TABLE 3
   |Subfunction|Interaction|Yes/No|Justification|
   |-----------|-----------|------|-------------|
   ||Data|Yes|The data sent from  S3 for process completion|
   |S3->S1|Material|No|No material is transferred from S3 to S1|
   ||Energy|No|No energy from S3 is transferred to S1|
   ||Spatial|Yes|Pen holder and paper clip are connected|
   |-|-|-|-| 
   ||Data|Yes|The arm movement system is activated|
   |S3->S2|Material|No|No material is transferred from S3 to S2|
   ||Energy|Yes|The energy of motor activation is given to S3 indirectly|
   ||Spatial|Yes|S2 and S3 are connected with mechanical support|
   |-|-|-|-| 
  
  
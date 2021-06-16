### Clustering of Subsystems:


### Subsystems involved:
1. Input unit
2. Arm movement unit
3. Paper holding unit


### Interactions between the subsystems:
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
  
   |Subfunction|Interaction|Yes/No|Justification|
   |-----------|-----------|------|-------------|
   ||Data|Yes|The data sent from the S1 is received as paper is held|
   |S2->S1|Material|No|No material is transfered from S2 to S1|
   ||Energy|Yes|The energy of motor activation is received|
   ||Spatial|Yes|Paper sensing unit and input unit are connected|
   |-|-|-|-|
   ||Data|Yes|The arm mvement system is activated|
   |S2->S3|Material|No|No material is transfered from S2 to S3|
   ||Energy|Yes|The energy of motor activation is received indirectly from S2 by S3|
   ||Spatial|Yes|S2 and S3 are connected with mechanical support|
   

  
   
  
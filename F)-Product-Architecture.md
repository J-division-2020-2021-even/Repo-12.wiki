### Clustering of Subsystems:

![product](https://user-images.githubusercontent.com/83585198/122540656-7722f580-d046-11eb-890b-d5d73b34d704.png)


![product_arch](https://user-images.githubusercontent.com/83585198/122540954-c36e3580-d046-11eb-9ddf-a20b43316b9f.png)



### Subsystems involved:
1. Power supplying unit
2. Input unit
3. Arm movement unit
4. Casing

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
  ||Data|No|The data is not sent directly|
  |S1->S4|Material|No|No material is transfered directly or indirectly|
  ||Energy|No|The energy is not transferred to casing||
  ||Spatial|Yes|Paper and casing are interactive|
  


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
   ||Data|No|No data transferred to the casing|
   |S2->S4|Material|No|No material is transferred from S2 to S4|
   ||Energy|No|The energy is not at all transferred to casing|
   ||Spatial|Yes|S2 and S4 are connected|

   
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
   ||Data|No|The data is not at all transferred|
   |S3->S4|Material|No|No material is transferred from S3 to S4|
   ||Energy|No|No energy transmission found|
   ||Spatial|Yes|S3 and S4 are connected|
   
   TABLE 4
   |Subfunction|Interaction|Yes/No|Justification|
   |-----------|-----------|------|-------------|
   ||Data|No|The data is not transferred|
   |S4->S1|Material|No|No material is transferred from S4 to S1|
   ||Energy|No|No energy from S4 is transferred to S1|
   ||Spatial|Yes|Paper and casing are connected|
   |-|-|-|-| 
   ||Data|No|There is no data transfer|
   |S4->S2|Material|No|No material is transferred from S4 to S2|
   ||Energy|No|The energy is not transferred to S2 from casing|
   ||Spatial|Yes|S4 and S2 are connected with support|
   |-|-|-|-| 
   ||Data|No|The data is not at all transferred|
   |S4->S3|Material|No|No material is transferred from S4 to S3|
   ||Energy|No|No energy transmission found from casing|
   ||Spatial|Yes|S4 and S3 are connected|
   
   
   
   
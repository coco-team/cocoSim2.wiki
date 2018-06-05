# CoCoSim Documentation

# Verification
![](https://github.com/coco-team/cocoSim2/blob/master/doc/images/generalArchitecture.png)
## FrontEnd

All front end code is located inside src/frontEnd directory. It consists of 2 main steps preprocessing and generating the internal representation. 

### Preprocessing  (PP)

+ Preprocessing: Complex Simulink blocks are simplified and replaced with basic blocks that are handled by the translator to Lustre. 

### Internal representation (IR)

This step reads the contents of the preprocessed model and output them in json format. 

## MiddleEnd 

## BackEnd

# CoCoSim Specification Library

# CoCoSim menu
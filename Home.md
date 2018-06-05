# CoCoSim Documentation

# Verification
![](https://github.com/coco-team/cocoSim2/blob/master/doc/images/generalArchitecture.png)
## FrontEnd

All front end code is located inside src/frontEnd directory. It consists of 2 main steps preprocessing and generating the internal representation. 

### Preprocessing  (PP)

In this step complex Simulink blocks are simplified and replaced with basic blocks that can be handled by the translator to Lustre. 

### Internal representation (IR)

This step reads the contents of the preprocessed model and outputs them in json format. The IR consists of 

+ ```src/frondEnd/IR/IR_Config.m```: (to be completed)
+ ```src/frondEnd/IR/cocosim_IR.m```: This function create a json file of the internal representation of the model, and return the json representation ```json_model = COCOSIM_IR(model_path)```
+ ```src/frondEnd/IR/blocks/subsystems_struct.m```: This function  recursively constructs the internal representation of subsystems or block_diagrams. ```S = subsystems_struct(file_name)``` for the IR of a simulink block.

+  ```src/frondEnd/IR/blocks/chart_struct.m: This function handles stateflow blocks. It receives the path to a stateflow block and returns a MATLAB structure with the contents of the stateflow block. This function depends on ```src/frondEnd/IR/utils/ChartParser.jar``` to parse the labels of states and transitions inside the stateflow block 

## MiddleEnd 

## BackEnd

# CoCoSim Specification Library

# CoCoSim menu
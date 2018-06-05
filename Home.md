# CoCoSim Documentation

# Verification
![](https://github.com/coco-team/cocoSim2/blob/master/doc/images/generalArchitecture.png)
## FrontEnd

All front end code is located inside src/frontEnd directory. It consists of 2 main steps preprocessing and generating the internal representation. 

### Preprocessing  (PP)

In this step complex Simulink blocks are simplified and replaced with basic blocks that can be handled by the translator to Lustre. The PP consists of:

+ ```src/frondEnd/pp/cocosim_pp.m```: processes a Simulink model in order to make it simpler for the translator. It changes complex blocks into simple blocks that are supported by the translator. The function receives three arguments:
   + file_name : the path of the mdl or slx file
   + constant_file : the path of the .m file which gives the values of constants used in the model
   + Options: (to be completed)

### Internal representation (IR)

This step reads the contents of the preprocessed model and outputs them in json format. The IR consists of 

+ ```src/frondEnd/IR/IR_Config.m```: (to be completed)
+ ```src/frondEnd/IR/cocosim_IR.m```: This function creates a json file of the internal representation of the model, and returns the json representation ```json_model = COCOSIM_IR(model_path)```
+ ```src/frondEnd/IR/blocks/subsystems_struct.m```: This function recursively constructs the internal representation of subsystems or block_diagrams. ```S = subsystems_struct(file_name)``` for the IR of a simulink block.

+  ```src/frondEnd/IR/blocks/chart_struct.m```: This function handles stateflow blocks. It receives the path to a stateflow block and returns a MATLAB structure with the contents of the stateflow block. This function depends on ```src/frondEnd/IR/utils/ChartParser.jar``` to parse the labels of states and transitions inside the stateflow block using the following 2 functions: 
   + edu.uiowa.chart.state.StateParser.parse: This function receives the label string of state and returns an object containing state actions.
   + edu.uiowa.chart.transition.TransitionParser.parse: This function receives the label string of a transition and returns an object that contains its event, condition, condition action and transition action.  

The source code for ```src/frondEnd/IR/utils/ChartParser.jar``` is written in Java and is located [here](https://github.com/coco-team/cocoSim2/tree/master/src/frontEnd/IR/utils/ChartParser)

## MiddleEnd 

All front end code is located inside src/middleEnd directory. Currently there are 2 implementations:

### CoCoSpec Compiler

This implementation uses the [ir2lustre](https://github.com/coco-team/ir2lustre) which is written in Java. This translator supports contracts blocks in [CoCoSim Specification Library](https://github.com/coco-team/cocoSim2/blob/master/doc/specificationLibrary.md). However the translator doesn't fully support stateflow blocks. 

 + cocoSpecCompiler: This function receives a path to the original model to be verified and does the following:
      + Preprocess the model by calling ```src/frondEnd/pp/cocosim_pp.m```
      + Generate the json format of the internal representation (IR) of the preprocessed model by calling ```src/frondEnd/IR/cocosim_IR.m```
      + Translate the json (IR) into Lustre by calling the function edu.uiowa.json2lus.J2LTranslator which is located in the jar file ```src/backEnd/verification/cocoSpecVerify/utils/CocoSim_IR_Compiler-0.1-jar-with-dependencies.jar```
      + Generate the mapping between between block names and Lustre names by calling the function j2l_trans.dumpMappingInfoToJsonFile which is located in the jar file ```src/backEnd/verification/cocoSpecVerify/utils/CocoSim_IR_Compiler-0.1-jar-with-dependencies.jar```

### Lustre Compiler
(to be completed)

## BackEnd

# CoCoSim Specification Library

# CoCoSim menu

# 'libs/contract/contract_callback.m'

This function controls the mask of the [validator block](https://github.com/coco-team/cocoSim2/blob/master/doc/specificationLibrary.md#the-validator-block). It does the following:

+ Reads the parameters inserted by the user (assume ports, guarantee ports, mode ports, and the checkbox for creating inports automatically). 
+ Compares the number of ports with previous values and increases/decreases the number of ports accordingly.
+ Generates new assume, guarantee, require, ensure, and mode blocks if necessary and connects them. 
+ Create inports if the create Inports Checkbox is enabled. 
+ Call `saveValidatorParameters` to save the current parameters. 

# 'libs/contract/saveValidatorParameters.m'
This function is used by `contract_callback` to detect the changes made by the user for the mask parameters of the validator. It stores the number of assume ports, guarantee ports, mode Ports. It also stores the ports connectivity and port handles. 
# 'libs/contract/contract.m'

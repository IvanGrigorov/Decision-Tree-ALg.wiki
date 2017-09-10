# Welcome to the Decision-Tree-ALg wiki!

Hello all readers and thank you for sparing some time to see, learn or just to meet the Decision-Tree-Algorithm Project. Before everything else I must say that this is an open project and free for use. It is still not finished and there may be always be something to improve or add. That is why all help will be appreciated (suggestions, pull requests, new issues). 

## How to use the the algorithm 

The framework is designed to be easy for use. 

### Data 

The Data should be stored in a file and every example should be on separate line. The values should be separated by ',' and the last one should be the correct classification of the example. See the [DataExamples](https://github.com/IvanGrigorov/Decision-Tree-ALg/blob/master/Decision%20Tree%20ALg/TrainingData/DataExamples.txt) file in the Training Data Folder for further details and a real example.

For Adding Data to build the tree there are two ways: 

1. Use external resource - Best option replace DataExamples file in the Training Data Folder of the project, then  replace the method in InitialConfig class with the correct method to load the initial examples -> ReturnAllExamlesFromFile

2. By default the configuration uses the embedded resources, so you should change the data in the resources of the project.

## Modification 

To adjust your configuration to the data, you should name your features, that describe the example values in the configuration. Then set the number of the features that you use ****(the class value is not included)**** . Then create a class with properties which have the same names  as the names of the features in the configuration. This class should implement IDataEntity Interface and inherit ADataEntity. Last go back to the config file and the Type of the class in the TypeOfObject property. 

Example: 
`public class ExampleClass : ADataEntity, IDataEntity { }`

**Thats it you are ready to go** :) 


## Result 

In the end the tree is export as JSON in the results folder of the project, according to the current Time. :)

**Currently only JSON Format is supported.**

## Experimental console interface is being developed !

[Video](https://drive.google.com/file/d/0B-hO0k4MaF_La2pqWTdlSkRzR0k/view)
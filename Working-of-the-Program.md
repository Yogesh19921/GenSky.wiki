# Individuals/Programs
Individual is represented as a virtual machine consisting of certain number of instructions.The individual/Program consists of following components:
1. **General Purpose Registers** : It has certain number of general purpose registers which are equivalent to number of objectives which is 2 in this case. The default value of these registers is 0.
2. **Multifitness Array**: This array keeps track of fitness score or detection rate for each class. It is expressed in terms of percentage.
3. **Detection Rate** : Detection rate is defined as
D.R. = (No of correct predictions/ No to total exemplars in the data subset) x 10 
4.  **Instructions** : Every individual contains certain number of instructions ranging from 4,  to 24 which is decided randomly. Instructions have been discussed further. 


The instruction consists of 4 components which are as follows:
1. **Mode** : Its value can be 0 or 1. 0 represents getting input from general purpose register, and 1 represents getting input from feature.
2. **Target** : Its value is in the range (0, number of registers - 1), which in this case is (0,1). Here 0 represents R0 and 1 represents R1.   
3. **Operator** : It consists of basic arithmetic operators (+, - , / , X ). Now since the GP only accepts numerical values, they have been mapped   

    '+' : 0  
    '-' : 1  
    '/' : 2  
    'X': 3  
4. **Source/IP** : This depicts where the instruction is coming from. The range for this variable has been set between 0 and 255. This number is usually used after being operated on by mod operator. 
For eg:
If Instructions are


| Mode          | Target        | Operator      | Source/ip    |
| ------------- | ------------- | ------------- | -------------|
| 0             | 1             |1              | 24            |
| 1             | 0             |2              | 36            |
 

And, if the dataset is	  

| X0            | X1            |Y            |
| ------------- | ------------- |------------- |
| 12            | 10            |           0  |

|X0   | X1  | Y  |
|12   | 10  | 0  |

For first instruction,  
R[1] = R[1] + R[(24%2)]  
R[1]= R[1]  + 0 …(Since default value of all registers is 0)  

For Second instruction  
R[0] = R[0] - input[36%2]  
R[0] =R[0] - 12  

Every instruction generated is random- mode, target, opcode, source/ip all are randomly generated within their specified range.

### Working
After executing all the instructions, the register having highest value is considered to be the prediction of the individual. For eg. if R0 is maximum, the individual is predicting that the exemplar being executed belongs to class 1, if R1 is maximum it belongs to class 2.

### Data Subset
Data subsets are the chunks for training the GP. These are short units containing 200 exemplars from each class ( normal and attack) making a total of 400 exemplars in a shuffled random order. If there are not enough exemplars in any class in the original dataset, they are repeated just as shown in the figure below. Data subsets are created until all the exemplars in the train dataset are covered. The main aim here is to keep equal proportions of each class even if one of them is minor. Below is a demonstration of data subset and dataset.

![picture alt](http://i.imgur.com/4tttPNX.png)


### Working of the Genetic Program in 3 stages


![picture alt](http://i.imgur.com/mgjQpl8.png)

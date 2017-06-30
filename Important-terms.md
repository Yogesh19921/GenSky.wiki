# Individuals/Programs
Individual is represented as a virtual machine consisting of certain number of instructions.The individual/Program consists of following components:
1. ### General Purpose Registers ### : It has certain number of general purpose registers which are equivalent to number of objectives which is 2 in this case. The default value of these registers is 0.
2. ### Multifitness Array ###: This array keeps track of fitness score or detection rate for each class. It is expressed in terms of percentage.
3. ### Detection Rate ###: Detection rate is defined as
D.R. = (No of correct predictions/ No to total exemplars in the data subset) x 100
4. ### Instructions ###: Every individual contains certain number of instructions ranging from 4,  to 24 which is decided randomly. Instructions have been discussed further. 

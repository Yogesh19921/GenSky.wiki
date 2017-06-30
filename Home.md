**Welcome to the GenSky wiki!**

Gensky is based on Linear Multi Objective Genetic Programming. Genetic programming is a field of Computer Science which involves developing self evolving programs. Multi Objective Genetic Programming, hence, is a field to develop self evolving programs which are suited to achieve multiple objectives. Here, we have two objectives i) detecting attacks and ii) detecting normal traffic. Both the objectives are equally important and Multi Objective GP considers them both equally important.

It works in the following steps:
1.  Preprocess the dataset (using Argus, Tranalyzer).
2. Create a population of individuals(programs), 100 in this case. 
3. Divide the dataset in test and train with 70/30 ratio maintaining the class proportion.
4. Make the data subsets from the train dataset.
5. Train and evolve the GP with the current data subset for 5 generations.
6. Change the data subset.
7. Repeat 4 and 5 until done with train dataset.
8. Chose the best individual from GP after training.
9. Get the score of best individual on train dataset.

### Working of the Genetic Program in 3 stages


![picture alt](http://i.imgur.com/mgjQpl8.png)

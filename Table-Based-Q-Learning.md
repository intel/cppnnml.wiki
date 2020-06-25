# Q-Learning
Tinymind features a table-based Q-Learner to realize [Q-Learning](https://en.wikipedia.org/wiki/Q-learning), which is a model-free [Reinforcement learning](https://en.wikipedia.org/wiki/Reinforcement_learning) (RL). The RL is an area of machine learning which aims at solving a particular kind of problem where decision making is sequential, and its objective is long-term. Given an Environment(E), all possible combinations of State(S) available in E and Action(A) available in S creates a table which contains a Reward(R) value at each pair of S and A. 

Note that "**Q**" of Q-Learner denotes "**Q**uality" of action taken on a state. 

# Tinymind Q-Learner Class Diagram
The QLearner class is defined in qlearn.hpp, which contains all components (e.g. environment, Q-table, reward policy) necessary for Q-learning process. The following diagram displays the relation of the defined classes to form a Q-Learner. 

![Q-learner](https://github.com/intel/cppnnml/blob/master/uml/qlearn/qlearn_class.png)

# Q-Learner System Sequence Diagram
The following diagram shows how Q-Learner works with an example decision making program called _BandSelectionProgram_, which is a program to make a decision to arbitrate multiple types of bands (= system resources). 

![Sequence](https://github.com/intel/cppnnml/blob/master/uml/qlearn/qlearn_seq.png)
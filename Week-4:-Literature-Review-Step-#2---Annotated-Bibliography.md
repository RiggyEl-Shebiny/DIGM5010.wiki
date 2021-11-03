//IN PROGRESS
***
Research Topic: Education and AI (very broadly right now will become more specific later)

Project Idea: model an information network using AI theories and study the outcomes. A Large system of Agents whose behaviour, social and spatial awareness are defined by their neural network which is described in their genetic code. When each Agent senses another Agent's presence in its "field of view" they Connect and give them a random part of their DNA (which alters the recipient Agent's DNA and thus its behaviour) and so on. 

Project idea continuance: 
1) can be used as a network model to analyze for EECS 5414 - Information Networks course project
2) Master's MRP: what if this can be modeled as physical robots and apply it to a project framework for a course assignment or even a capstone project and find a way to turn these little robots into an educational tool (Master's thesis is about finding new ways to apply existing technology, or creating entirely new technology, for teaching in higher education)


link to Zotero library: https://www.zotero.org/groups/4442052/digm5010_eecs5414_projectresearch/library

// link to better way of searching for neighbours --> https://gameprogrammingpatterns.com/spatial-partition.html

***
1) A Multiagent Approach to Obtain Open and Flexible User Models in Adaptive Learning Communities by Felix Hernandez, Elena Gaudioso, and Jesus G. Boticario
excerpt from User Modeling, 2003 (book)
// link: https://link-springer-com.ezproxy.library.yorku.ca/chapter/10.1007%2F3-540-44963-9_27

Abstract:
>Nowadays, many user-modeling systems are applied to webbased adaptive systems. The large number of very different users using
these systems make user model construction difficult. The solution is to
use machine learning techniques that dynamically update the models by
monitoring user behavior. However, the design of machine learning tasks
for user modeling is static. This poses a problem in adaptive learning environments based on virtual communities. Each virtual community has
its own administrators, and each administrator may prefer to include
some more information on the user model. Another problem in the application of machine learning techniques for user model construction is
the need to retrain the machine learning algorithms when new user interaction data become available. To face these problems, in this paper
we present a multiagent adaptive module set in an adaptive learning
collaborative environment. Our goal is two fold: (i) we want each administrator to be able to define new machine learning attributes in the user
model (ii) we want to provide a mechanism to dynamically retrain the
algorithms.

- Introduction
>...we apply user modeling techniques which exploits a combination of predefined rules with machine learning techniques [5].

[First explanation in the article for what user modeling is... from what I understand it is another name for user-centered design] <-- to check later

>>In this paper we present a combination of a multiagent approach [8] and machine learning techniques [9] in order to achieve two main goals: (i) let administrators add new machine learning attributes dynamically in the user model, and (ii), an autonomous retrain of the algorithms.

- A Multiagent Adaptive Module in a Web-Based Collaborative Environment

[using aLF (a web-based collab environment) to support LCs]

>It dynamically constructs pages from the data stored in the database [which consists of contents to be presented, user personal data and user interaction data]

[multiagent architecture --> where an "an agent called User Model Agent is in charge of the user model" --> " a subset of agents called _User Modeling Subsystem_ are in charge of the machine learning part of the user model"]

>... a blackboard. This blackboard is implemented as a set of tables in the system database.

[blackboard as in something like eClass?]

- User Modeling Subsystem: An Efficient Response for Any Learning Task from the Dynamic Combination of Several Classifiers

User Modeling Subsystem consists of: (extracted and summarized from text)

--> Learning Agents: count: several; function: inherent machine learning algorithm. takes each classifier from every agent and responds to the classification tasks;

--> Advisor Agent: count 1; function: responding out User Modeling Subsystem, combing all responses from learning agents, propose a combination of responses from a reinforcement algorithm based on the number of current responses given by the learning agents

--> Trainer Agent: count:1; function: creates training examples, asks learning agents to construct new classifiers, decides with advisor agents the best moment to retrain the learning agent from new UI data

>The stages that correspond to the steps after a request to the user modeling
subsystem are:
>>(1) the advisor agent receives an external request that consists of solving the value of one of the learning attributes, 

>>(2) the advisor agent processes the external request to obtain the value of the predictive attributes corresponding to the learning task in question (which depends on the learning attribute being queried) and it transmits the processing result to all the learning agents, 

>>(3) the learning agents respond to the advisor agent using their pre-learnt classifiers, 

>>(4) the advisor agent considers all the responses using its reinforcement table and finally responds to the external request.

- User Modeling Subsystem: Extension of the Model and Autonomous Retraining of the User Modeling Subsystem

>The information that the administrator has to communicate to the modeling subsystem for each new learning attribute is as follows:
>>1. The observable, inferred or learnt attributes that will be used as predictive attributes (see section 1) in this new learning task. For example, on adding the new learning attribute chatActivityLevel the administrator must communicate to the subsystem the predictive attributes num-mesgs-chat (number of messages sent to the chat), Num-conx-day (the number of chat connections per day), etc.
>>2. The labels used afterwards by the trainer agent to create the training examples. For example, in the case of a new attribute chatActivityLevel, we would have to add for some users the labels Low, Medium or High depending on the level of activity in the chat of the corresponding user.

>After this information has been brought to the blackboard, the trainer agent will be able to create the training examples necessary for training the learning agents. Thanks to the autonomy of the training agent, the administrator does not have to deal with this task.

- Future Work
1. improve system response, better algorithms for advisor agents
2. evaluate usability aspects 

//Article Relevance Rank: low (for current project, but has potential of becoming more relevant if the system needs agents that learn new things on their own 

***
2) A new evolutionary system for evolving artificial neural networks 
// link: https://ieeexplore.ieee.org/abstract/document/572107/authors

Abstract: 
> This paper presents a new evolutionary system, i.e., EPNet, for evolving artificial neural networks (ANN’s). The evolutionary algorithm used in EPNet is based on Fogel’s evolutionary programming (EP). Unlike most previous studies on evolving ANN’s, this paper puts its emphasis on evolving ANN’s behaviors. This is one of the primary reasons why EP is adopted. Five mutation operators proposed in EPNet reflect such an emphasis
on evolving behaviors. Close behavioral links between parents and their offspring are maintained by various mutations, such as partial training and node splitting. EPNet evolves ANN’s architectures and connection weights (including biases) simultaneously in order to reduce the noise in fitness evaluation. The parsimony of evolved ANN’s is encouraged by preferring node/connection deletion to addition. EPNet has been tested on a number of
benchmark problems in machine learning and ANN’s, such as the parity problem, the medical diagnosis problems (breast cancer, diabetes, heart disease, and thyroid), the Australian credit card assessment problem, and the Mackey–Glass time series prediction problem. The experimental results show that EPNet can produce very compact ANN’s with good generalization ability in comparison with other algorithms.

//annotations done on the downloaded pdf. 
the article talks about the EPNet structure, how it was built, and evaluating the results. EPNet is basically an adoption of the EP algorithm, with an emphasis on evolving the feedforward ANN's with sigmoid transfer functions.

//Article Relevance Rank: High (EPNET is a great algorithm to adopt into project work in theory or the actual code)

***
3) A Survey on Deep Learning for Localization and Mapping: Towards the Age of Spatial Machine Intelligence
// link: https://arxiv.org/abs/2006.12567

Abstract:
>Deep learning based localization and mapping has recently attracted significant attention. Instead of creating hand-algorithms through exploitation of physical models or geometric theories, deep learning based solutions provide an alternative to solve the problem in a data-driven way. Benefiting from ever-increasing volumes of data and computational power, these methods are fast evolving into a new area that offers accurate and robust systems to track motion and estimate scenes and their structure for real-world applications. In this work, we provide a comprehensive survey, and propose a new taxonomy for localization and mapping using deep learning. We also discuss the limitations of current models, and indicate possible future directions. A wide range of topics are covered, from learning odometry estimation, mapping, to global localization and simultaneous localization and mapping (SLAM). We revisit the problem of perceiving self-motion and scene understanding with on-board sensors, and show how to solve it by integrating these modules into a prospective spatial machine intelligence system (SMIS). It
is our hope that this work can connect emerging works from robotics, computer vision and machine learning communities, and serve as a guide for future researchers to apply deep learning to tackle localization and mapping problems.

//Article Relevance Rank:

***
4) Artificial Neural Networks
// link: https://ieeexplore.ieee.org/abstract/document/8118/authors

Abstract: 
>Examines the following questions associated with artificial neural networks: why people are interested in artificial neural networks; what artificial neural networks are, from the point of view of electronic circuits, and how they work; how they can be programmed and made to solve particular problems; and whether interesting problems can actually be put on such networks. The author then describes the current state of artificial neural network technology and the resulting challenges to people working on electronic devices.

//Article Relevance Rank:

***
5) Artificial Neural Networks: A Tutorial
// link: https://ieeexplore.ieee.org/abstract/document/485891

Abstract: 
>Artificial neural nets (ANNs) are massively parallel systems with large numbers of interconnected simple processors. The article discusses the motivations behind the development of ANNs and describes the basic biological neuron and the artificial computational model. It outlines network architectures and learning processes, and presents some of the most commonly used ANN models. It concludes with character recognition, a successful ANN application.

//Article Relevance Rank:

***
.

.

.

21) Telepresence Robots: the Future of Work and Education by Aronin Ponnappan 
article on linkedIn
// link: https://www.linkedin.com/pulse/telepresence-robots-future-work-education-aronin-p/

- talks about working remotely through Telepresence Robots that will replace humans in workplaces

- What are Telepresence Robots? 
> ... a segway with an iPad on top.
>> Users can maneuver the robot remotely, video chatting with people via the inbuilt app.

Comments:
> ... this solution is popular?

[Is this solution actually popular? Where are the stats to back this up? How are they planning on managing or mitigating connectivity equity and any issues that arise?]

- Will Telepresence Robots Go to Work for Us?
> Even though there are plenty of ways to stay connected online, you're likely to quickly find yourself missing that basic interaction with colleagues. 
>> The solution? Telepresence robots. These robots provide us with the best of both worlds.

[what I still fail to see is how this is different than the regular remote working environment. the only real difference is that each person has a robot moving around the office for them... but I still see all the same issues arising: people refusing to turn on their cameras or turn on their microphones or even showing up and doing the work. There's also the issue with any kind of project that has a physical component to it, how does that get done remotely??]


- How Telepresence Robots Will Change the Way We Work

>>One of the concerns is that telepresence solutions will further decrease how much we’re communicating in person. Sure, there’s no replacement for true, face-to-face communication. But this technology can help us establish better relationships with co-workers, employees, clients, and partners.

[Glad they addressed that, I guess this can be considered a solution if we're looking at it compared to the kind of remote working that we've been doing since the pandemic started... this article is from 2017! so, no pandemic in the books to influence this thought]


>>Businesses can also expect to save a lot of money through the use of this technology. As the cost of business travel continues to eat into profits, businesses could save hundreds of thousands of dollars on flights, car rentals, taxis, and hotel fees every year.

[this assumes that travel is a requirement of the job, but it isn't necessarily]

- Telepresence Robots and Education
>>Peyton is using a telepresence robot named “PAVS” or “Peyton’s Awesome Virtual Self. It allows her to attend class, participate in discussions, and hang out with her friends, all while undergoing chemotherapy

[this is a great use of this technology but doesn't apply to every student.]

//Article Relevance Rank: Medium
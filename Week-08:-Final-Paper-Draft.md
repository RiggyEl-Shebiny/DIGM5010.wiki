# Evolving Artificial Neural Networks in Agent Communities - Artificial Information Networks

**In Progress

## Abstract
A lot of papers talk about artificial neural networks (ANNs) learning and evolving by having evaluations run on each individual ANN and then choosing the fittest, based on the evaluation (survival of the fittest methodology) similar to this article titled: A new evolutionary system for evolving artificial neural networks from 1997 [9]. But no articles talk about the ANN's being connected to agents that exchange a piece of their genotype (DNA) and having it alter the agent's phenotype (behaviours) through altering the neural network (decided by the genotype). This paper talks about just that; in other words, Evolving Artificial Neural Networks in Agent Communities (Artificial Information Networks). We plan to do this by modelling an information network using AI theories and studying the outcomes. A Large system of Agents whose behaviour (motion patterns) and awareness, social (ability to see, recognize, and interact with other agents) and spatial (ability to recognize its own position, world boundaries, and positions of other agents), are defined by their neural network which is described in their genetic code. When each Agent senses another Agent's presence in its "field of view" they connect and give them a random part of their DNA (which alters the recipient Agent's DNA and thus its behaviour) and so on. The last step will be to run an analysis on the whole network to evaluate the agents' behaviours and evolution. There are no specified expectations for results. But the significance of this project is fairly high in terms of where this can go next. Project Continuance: can be used as a network model to analyze for EECS 5414 - Information Networks course project; Master's MRP: what if this can be modelled as physical robots and apply it to a project framework for a course assignment or even a capstone project and find a way to turn these little robots into an educational tool.

#### Keywords: 

Machine Learning and AI, Synthetic Information Networks, AI communities, Machine Learning, Artificial Neural Networks, Agent Simulations, Artificial Life.

#### venues/conferences/festivals: 

ALIFE Conference, ICALRAI - International Conference on Artificial Life, Robotics and Artificial Intelligence, ICANN - International Conference for Artificial Neural Networks, ISACA Conference - Information Systems Audit and Control Association Conference, Generative Art International Conference

## Introduction

Graphs and networks are a great way to represent agent networks, artificial neural networks (ANN's), and their relationships as they show the connections, weights and interdependencies between the Agents (nodes). What this project is aiming to create is a way to show how ANN's work and how they could evolve by "learning" from the other agents in their social network, essentially modeling real-life communication and how humans learn and spread information between them (for better or for worse). In this paper, we will be looking at how we can create these agents, how they evolve over time, and how this evolution differs in different iterations after running the simulation multiple times. In doing this we learn a bit more about AI, AI integrated learning (how it can be beneficial, or how it can be diminishing to the student experience), as well as how this can be implemented in courses (in the form of assignments, frameworks, or learning tools). 

## Problem Definition 

	[insert Problem statement]

## Related Works

- Braitenberg’s book Vehicles is about machines that show emotion and react to outside stimuli [4]
- Papert’s Mindstorms talks about "turtle talk" and the beginnings of "turtle graphics" and teaching programming to children [8]
- The Infranet installation is "a generative artwork realized through a population of artificial lifeforms with evolutionary neural networks, thriving upon open geospatial data of the infrastructure of the city as their sustenance and canvas" [2]
- The Evolving Soft Robots article [5] and video talk about and walk through agent evolution by learning from the previous generation of agents while trying to reach the same goal [3]
- A New Evolutionary System for Evolving ArtificialNeural Networks paper talks about building evolving artificial neural networks that learn through an analysis software that gives each network a rating based on the network’s behaviour then compares it with the other networks and chooses the one with the highest rating. [9]
- Artificial Neural Networks paper talks about the possibility of having ANNs solve problems that they are given, the current state of artificial neural network technology and the future of ANNs given how societies use technology now. [6]

## Methodology

Originally the plan was to work with NodeJS but upon further analysis, NodeJS was found to be incompatible with the project being created for 2 main reasons. The first is that NodeJS doesn't support "window" functions that are typically associated with web javascript programming and are the basis of a lot of the code created for this project. The second main reason is that the library used (AliceLab 2019 library) was created to work with webJS and didn't seem to be supported by NodeJS. 

Steps Overview:

- Creating agents with a simple genetic code and simple neural network that controls an agents behaviour and spatial awareness (of other agents and the world)
- Building a community of 300-500 agents
- keeping track of all the agents and their properties (position, current connections, the total number of connections made, current spacial awareness range) in the network

Single Agent Creation Steps:

- put together an agent that has a genetic code (genotype) that creates a neural network that decided the agent’s behaviour (phenotype)
- agents move around randomly. Based on their phenotype, the agents can detect other agents around them
- when an agent detects others who are near enough to be within range (decided based on phenotype), they stop for 3 seconds to "meet" and build a tether that decays over time.
- when agents meet they exchange a random piece of their genetic code (represents an information exchange) 

Network Creation Steps:

- Once agent 1 is functional and is moving around as intended, scale the network up to 5, then 10, agents to make sure all inter-agent interaction is also fully functional when scaling up and debug as needed along the way. 
- Keep scaling up to 100, then 500, then 1000 agents testing the boundary of how many agents can be supported by the online platform (codepen.io). 

Borrowed Code Fragments:
come from code built in Professor Graham Wakefield’s course DATT4950/DIGM5950 using the AliceLab library.

- Agents 1: chemotaxis with 2 nostrils - taking environment code fragments.
- Agents 2: random walk, avoidance and cohesion - taking movement fragments
- Agents 3: continuation of flocking - taking neighbour detection, tether creation, and advanced movement code fragments.
- Evolution 2: Breeding Biomorphs - taking genotype, phenotype, and gene exchange (genetic evolution) code fragments.
- Neuro-Evolution: First Neural Network – and reusable library - taking basic evolving neural network code fragments
- Neuro-Evolution: Tag Game - taking neighbour inter-action, node deletion, neuro-evolution code fragments


## Evaluation

	[insert Success criteria]

## References 

[1][n. d.].Introduction and Role of Artificial Neural Networks. Chapter  Chapter  1,  1–3.https://doi.org/10.1142/9789811201233_0001arXiv:https://www.worldscientific.com/doi/pdf/10.1142/97898112012330001
[2]  2007.https://artificialnature.net/
[3] 2013.Evolving Soft Robots with Multiple Materials (muscle, bone, etc.).Evolving AI Lab.https://www.youtube.com/watch?v=z9ptOeByLA4&ab_channel=EvolvingAILab5
[4]Valentino Braitenberg. 1986.Vehicles: experiments in synthetic psychology. MIT Press.
[5]N. Cheney, R. MacCurdy, J. Clune, and H. Lipson. 2013.UnshacklingEvolution: Evolving Soft Robots with Multiple Materials and a Powerful Generative Encoding.http://jeffclune.com/publications/2013_Softbots_GECCO.pdf
[6]J.J. Hopfield. 1988. Artificial neural networks. IEEE Circuits and DevicesMagazine4, 5 (1988), 3–10.https://doi.org/10.1109/101.8118
[7]A.K. Jain, Jianchang Mao, and K.M. Mohiuddin. 1996. Artificial neural networks: a tutorial.Computer29, 3 (1996), 31–44.https://doi.org/10.1109/2.485891
[8]Seymour Papert. 1980.Mindstorms: Children, Computers, and Powerful Ideas. Basic Books, Inc.
[9]X. Yao and Y. Liu. 1997.   A new evolutionary system for evolving artificial neural networks. IEEE Transactions on Neural Networks8, 3(1997), 694–713.https://doi.org/10.1109/72.5721076

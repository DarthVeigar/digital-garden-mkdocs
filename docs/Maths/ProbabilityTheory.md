# Probability Theory
The fundamental ingredient of probability theory is an **experiment**. This experiment can be repeated, at least hypothetically, under essentially identical conditions and may lead to different outcomes on different runs.

## Sample Space
The [Set](SetTheory.md) of all possible **outcomes**x of an experiment is called the **sample space**(also called **possibility space**). The sample space is denoted using $\Omega$.

??? ad-example "Coin flip sample space"
	
	For example the experiment of flipping a coin has two possible outcomes, “heads” and “tails”, therefore $\Omega = \{heads,tails\}$
		
--- admonition

??? ad-example "Throwing 2 dice sample space"
	
	Throwing 2 dice has a sample space with 36 possible outcomes, each of which can be identified with an [ordered pair](SetTheory.md#ordered-pair) $(i,j)$, where $i,j \in \{1,2,3,4,5,6\}$, which correspong to the  faces showing on the individual dice.
		
--- admonition

## Event
An **event** is a defined [subset](SetTheory.md#sub-and-superset) of the sample space, denoted by $E$. For example, the event “the sum of the faces showing on the two dice equals six” consists of the five possible outcomes $E = \{(1,5),(2,4),(3,3),(4,2),(5,1)\}$.

## Probability distribution
The **probability distribution** is a mathematical function that gives the probabilities of occurrence of different possible **outcomes** for an experiment.

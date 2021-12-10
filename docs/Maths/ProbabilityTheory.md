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
The **probability distribution** is a mathematical function that gives the probabilities of occurrence of different possible **outcomes** for an experiment. The mathematical function whose **input space** $A$ is the power set of the sample space $2^\Omega$and gives a real number $R \in [0,1]$, the **probability** as its output. 1 meaning the probability of occurrence is 100% and 0 being 0%.
$$P: A \mapsto R$$

$P(\Omega)=1$



### Discrete probability distributions
In German this is "Gleichverteilung" and is used for "Laplace-Experimente".
The probability of an event to occur is defined as the number of outcomes where $E$ happens, over the number of total outcomes possible in the sample space. So if experiment has $n$ possible outcomes and each outcome has the possibility of $1 \over n$ to happen.

$$P(E)= {|E| \over |\Omega|}= {\text{number of outcomes where E happens} \over \text{number of total outcomes possible}}$$

??? ad-example "Probability with 1 dice"
	
	$\Omega=\{1,2,3,4,5,6\}$ What is the probability of the face value being higher then 4? $E=\{5,6\}$
	Therefore $P(E)={|E| \over |\Omega|}= 2\over 6 = 1\over 3 \approx 33.33%$
		
--- admonition

## Counting principles
In combinatorics there are multiple principles and rules that help us easily count things.
These principles are very important in Probability Theory as we often need to count possible outcomes and other things.

### Rule of product
The **rule of product** or **multiplication principle** is the idea that if there are $a$ ways of picking an object something and $b$ ways of picking another object, then there are $a \cdot b$ ways of picking 2 objects.

More formally, the rule of product is a fact about set theory. It states that sum of the sizes of pairwise disjoint sets is the size of the union of these sets. That is, if $A_1, A_2, ... A_n$ are sets, then we have:
$${|A_1|} \cdot {|A_2|} \cdot {...} \cdot {|A_n|}=|A_1 \times A_2 \times ... \times A_n|$$

??? ad-example "Rule of product set example"
	
	The sets $A_1=\{A,B,C\}$ and $A_2=\{X,Y\} in this example are disjoint sets but that is not necessary. 
	
	The number of ways to choose an element of $A_1$, and then to do so again, is the same as choosing an ordered pair of the [cartesian product](SetTheory.md#basic-set-operations#cartesian-product)$A_1 \times A_1$ so $3\cdot 3=9$ possbilities.
	
	If we want to choose an element of $A_1$ and then $A_2$ we are choosing an ordered pair of $A_1 \times A_2$ which gives us $3 \cdot 3=6$ possbilities.
		
--- admonition

??? ad-example "Rule of product set example"
	
	How many different passwords are there that are consist of 3 capital letters, with the first 2 letters being different? 
	
	There are 26 possibilities for the first letter, 25 for the second and 26 for the third. Therefore $26 \cdot 25 \cdot 26=16900$
		
--- admonition

### Rule of sum
The **rule of sum** or also called **addition principle** is the intuitive idea that if we have $A$ number of objects with property 1 and $B$ number of objects with property 2 and no object can have both properties at the same time(Important!), then there are $A+B$ number of objects that have one of these properties. 

More formally, the rule of sum is a fact about set theory. It states that sum of the sizes of pairwise disjoint sets is the size of the union of these sets. That is, if $A_1, A_2, ... A_n$ are pairwise disjoint sets, then we have:
$$|A_1|+|A_2|+...+|A_n|=|A_1 \cup A_2 \cup ... \cup A_n|$$

??? ad-example "Rule of sum simple example"
	
	How many passwords that are exactly 3 long and consist of either all digits or all capital letters?
	
	According to the rule of product there are $10^3$ passwords that consists of only digits.
	
	According to the rule of product there are $26^3$ passwords that consists of only capital letters.
	
	Since no password can consists of only digits and only capital letters at the same time, the rule of sum says that there are a total of $10^3+26^3=18576$ passwords that match the criteria.
		
--- admonition

??? ad-example "Rule of sum harder example"
	
	How many passwords that are exactly 3 long and consist of exactly 2 capital letters and 1 digit are there?
	
	There are $10 \cdot 26 \cdot 26$ passwords with the digit in the first position.
	
	There are $26 \cdot 10 \cdot 26$ passwords with the digit in the second position.
	
	There are $26 \cdot 26 \cdot 10$ passwords with the digit in the last position.
	
	Since non of the password overlap and are the same from the 3 groups, the rule of sum says that there are a total of $3 \cdot (10+26^2)=20280$ passwords that match the criteria.
		
--- admonition

## Factorial
The **factorial** of a non-negative integer $n$, denoted by $n!$, is the product of all positive integers less than or equal to n.
$$n! = n \cdot (n-1) \cdot (n-2)\cdot ... \cdot 2 \cdot 1$$

For example: $5!=5\cdot 4 \cdot 3 \cdot 2 \cdot 1 = 120$
With the exception of $0! = 1$.

## Binomial coefficient
coefficient of the _x__k_ term in the [polynomial expansion](https://en.wikipedia.org/wiki/Polynomial_expansion "Polynomial expansion")

### Pascals triangle

## Urn problem
all 4 variants
## Birthday problem


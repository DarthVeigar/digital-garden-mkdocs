# State
The intent of the State Pattern is that we can alter a programs behaviour when its internal state changes and outsource the state-dependent behavior. A common example is some sort of Dispenser machine that has multiple different states and depending on actions changes its state. For example an ATM can be in the State "CARD_INSERTED" and when the action "cancel" is executed the ATM dispenses the card and goes into the state "WAITING".

## Structure

``` mermaid

classDiagram

	State <-- Context
	State <|-- ConcreteStateA
	State <|-- ConcreteStateB
	
    class Context{
        request() = currentState.handle()
    }
	class State{
		<<interface>>
        handle()
    }
	class ConcreteStateA{
		handle()
    }
	class ConcreteStateB{
		handle()
    }
	
```

The hardest part of implementing the state Pattern is defining the State interface. The easiest way to do so is to draw a State Diagram of the system. All the actions are then the methods in the interface and all the states are the concreteStates.


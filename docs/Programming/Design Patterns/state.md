# State
The intent of the State Pattern is that we can alter a programs behaviour when its internal state changes and outsource the state-dependent behavior. A common example is some sort of Dispenser machine that has multiple different states and depending on actions changes its state. For example a Ticketmachine can be in the state "INIT" and when the action "enterMoney" is executed the machine changes to the state "MONEY_ENTERED".

## Structure

```mermaid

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

## Example
An Example of the Context class and State interface.
```java
public class TicketMachine{
	private int destination;
	private boolean firstClass, dayTicket, halfPrice;
	private double price, enteredMoney;
	private interface State {
		void setDestination(intdestination);
		void setFirstClass(booleanfirstClass);
		void setDayTicket(booleandayTicket);
		void setHalfPrice(booleanhalfPrice);
		void enterMoney(double amount);
		void cancel();
	}
	private final State INIT = new StateInit();
	private final State DEST_SELECTED = new StateDestSelected();
	private final State MONEY_ENTERED = new StateMoneyEntered();
	private State state = INIT;
	
	public void enterMoney(double amount) {
		state.enterMoney(amount);
	}
	// etc...
	abstract class AbstractState implements State {
		public void setDestination(intdestination) {
			throw new IllegalStateException(); }
		public void setFirstClass(booleanfirstClass) {
			throw new IllegalStateException(); }
		public void setDayTicket(booleandayTicket) {
			throw new IllegalStateException(); }
		public void setHalfPrice(booleanhalfPrice) {
			throw new IllegalStateException(); }
		public void enterMoney(double amount) {
			throw new IllegalStateException(); }
		public void cancel() { state = INIT; }
	}
	class StateDestSelected extends AbstractState{
		public void setFirstClass(booleanfc) {
			firstClass= fc;
			price= calculatePrice(destination, firstClass);
		}
		public void enterMoney(double amount) {
			state= MONEY_ENTERED; state.enterMoney(amount);
		}
	}
	class StateMoneyEntered extends AbstractState{
		public void enterMoney(double amount) {
			enteredMoney+= amount;
			if (enteredMoney>= price) {
				printTicketWithChange(destination, price, firstClass);
				state= INIT;
			}
		}
	}
}
```


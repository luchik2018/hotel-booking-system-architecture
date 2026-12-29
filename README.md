# Room Booking Management System Architecture

## 1. Problem Statement: A payment confirmation may arrive after a temporary room reservation has expired and the room has been allocated to another guest.

## 2. Sequence Diagram: Illustrates the late payment confirmation scenario.

## 3. C4_System Context: Defines the system boundary and external interactions. 

Link: Otus arch - C4 context.png

## 4. C4_Container Diagram: Defines applications, data stores and responsibilities.

Link: Otus arch - C4 context.png

## 5. Finite State Machine: Defines booking states, transitions and late payment handling.

Link: Otus arch - FSM.png

## 6. Architecture Decisions:

- Temporary reservation hold.
- Atomic room availability check and allocation.
- Late payment confirmation handling.
- Booking reinstatement if permitted and available.
- Refund initiation if the room is unavailable.

## 7. Assumptions:

- Booking reinstatement is permitted by the business.
- Refunds can be initiated through the payment provider.

## 8. Additional consideration: Check similar room availability and make an offer to the first guest

Link: 

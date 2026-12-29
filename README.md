# Room Booking Management System Architecture

## 1. Problem Statement: Scenario 2 - Late Payment Confirmation After Reservation Expiry

## 2. Sequence Diagram: Illustrates the late payment confirmation scenario.

Link: [Otus Scenario 2 Sequence Diagram.png](https://github.com/luchik2018/hotel-booking-system-architecture/blob/b2e12b22941777ae3d20efdc3d229b4398d72611/Otus%20Scenario%202%20Sequence%20Diagram.png)

## 3. C4_System Context: Defines the system boundary and external interactions. 

Link: [Otus arch - C4 context.png](https://github.com/luchik2018/hotel-booking-system-architecture/blob/46f413f17222352c328120ca7d1b87aae72a3722/Otus%20arch%20-%20C4%20context.png)

## 4. C4_Container Diagram: Defines applications, data stores and responsibilities.

Link: [Otus arch - C 4 containers.png](https://github.com/luchik2018/hotel-booking-system-architecture/blob/2f55ef0871aec92d87e1cd4e043de92c1d7ddd4b/Otus%20arch%20-%20C%204%20containers.png)

## 5. Finite State Machine: Defines booking states, transitions and late payment handling.

Link: [Otus arch - FSM.png](https://github.com/luchik2018/hotel-booking-system-architecture/blob/73ee071f1f651be7130fed35ca17aea2d31f9c36/Otus%20arch%20-%20FSM.png)

## 6. Architecture Decisions:

- Temporary reservation hold.
- Atomic room availability check and allocation.
- Late payment confirmation handling.
- Booking reinstatement if permitted and available.
- Refund initiation if the room is unavailable.

## 7. Assumptions:

- Booking reinstatement is permitted by the business.
- Refunds can be initiated through the payment provider.

## 8. ADR:
Link: [Otus Домашка 1.txt](https://github.com/luchik2018/hotel-booking-system-architecture/blob/1615c62a782482e6b1cba8a189859b690cb7aaac/Otus%20%D0%94%D0%BE%D0%BC%D0%B0%D1%88%D0%BA%D0%B0%201.txt) 

## 9. Additional consideration: Check similar room availability and make an offer to the first guest

Link: [Otus arch - FSM alt option.png](https://github.com/luchik2018/hotel-booking-system-architecture/blob/7b5b1a8e6f92116ebcdb49f31458c18be6a0a62c/Otus%20arch%20-%20FSM%20alt%20option.png) 

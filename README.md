# Room Booking Management System Architecture

## 1. Problem Statement: A payment confirmation may arrive after a temporary room reservation has expired and the room has been allocated to another guest.

## 2. Sequence Diagram: Illustrates the late payment confirmation scenario.

## 3. C4_System Context: Defines the system boundary and external interactions. 

Link: [Otus arch - C4 context.png](https://github.com/luchik2018/hotel-booking-system-architecture/blob/46f413f17222352c328120ca7d1b87aae72a3722/Otus%20arch%20-%20C4%20context.png)

## 4. C4_Container Diagram: Defines applications, data stores and responsibilities.

Link: [Otus arch - C4 context.png](https://github.com/luchik2018/hotel-booking-system-architecture/blob/bafca81bb7838f2ec14c9bd9a3045f0f0ee74da4/Otus%20arch%20-%20C%204%20containers.png)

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

## 8. Additional consideration: Check similar room availability and make an offer to the first guest

Link: https://github.com/luchik2018/hotel-booking-system-architecture/blob/4ee4a6968e85e6d031ad1da362b95dd4a0c30647/Otus%20arch%20-%20FSM%20alt%20option.png

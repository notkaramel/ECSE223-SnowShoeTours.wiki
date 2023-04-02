Welcome to the ecse223-project-group-7 wiki!

## Group Members
| Name      | McGill ID |
|-----------|-----------|
| Emma Friesen | 260886914 |
| Bilar Mokhtari | 261017786 |
| Sameer Riaz | 260985497 |
| Antoine Phan | 260948633 |
| Angela Zhu | 260982612 |
| Jennifer Tram Su | 260923530 |

# Deliverable 1: Class Diagram
## UML Class Diagram

Our proposed UML class diagram for the SnowShoeTour application is presented below:

![Screenshot_8](https://user-images.githubusercontent.com/59851267/221386762-3103497a-6924-44da-a10d-b7b7721faaef.png)

## Constraints

All participants of a tour that requested a lodge stay at the same lodge.

    for each Tour:
        (select p in tour.participants such that p.registration.lodgeRented).equals(tour.lodge.participants)

All end dates/weeks are after all start dates/weeks.

    for each Participant:
        startWeek.number < endWeek.number

    for each Season:
        startDate.before(endDate)

Account name is equal to email address.

    for each Person:
        accountName = email

All gear in a combo should be unique.

    for each Combo:
        ∀ g1, g2 in gears it is true that (g1 <> g2) implies (g1.GearType <> g2.GearType)

A guide can only be on one tour at a time.

    for each Guide:
        ∀ tours t1, t2 in tours it is true that (t1 <> t2) implies sizeof(set(t1.weeks) ⋂ set (t2.weeks)) == 0)

Participant amount of time between startWeek and endWeek should be longer than numberOfWeeks (given that startWeek and endWeek will be ints)

    for each Participant:
        numOfWeeks <= startWeek.number - endWeek.number

The tour a participant registers for is within their availabilities.

    for each Participant:
        ∀ tour.weeks.number >= startWeek.number
        ∀ tour.weeks.number <= endWeek.number

# Deliverable 3: State Machine Specifications and Implementation
## UML State Machine Diagram
Our propose UML State Machine for the SnowShoeTour application is presented below:

<img width="924" alt="Screenshot 2023-04-01 at 10 06 11 PM" src="https://user-images.githubusercontent.com/125671209/229327145-b9c46200-f295-4887-81eb-20a4253dba79.png">

## State Transitions
### NotAssigned

In the `NotAssigned` State, a participant adds their availability.

**t1**

    assign(Tour aTour)[hasGuide(aTour)] /{setTour(aTour);}
        -> Assigned;

If the tour that is within the participant's availability has a guide, the `hasGuide(aTour)` returns `True`. The participant is then assigned the tour continues to the `Assigned` State.

**t2**

    assign(Tour aTour)[!hasGuide(aTour)]
        -> NotAssigned;

If the tour that is within the participant's availability does not have a guide, the `hasGuide(aTour)` returns `False`. The participant remains at the `NotAssigned` State.

**t3**

    cancel() -> NotAssigned;

If a manager cancels when a participant is at the `NotAssigned` State, the participant remains at the `NotAssigned` State. Although in the project description it states that a participant can cancel at any point, since the participant is not assigned a tour, there is nothing to cancel.

**t4**

    start() -> NotAssigned;

If a manager attempts to starts the tour for a participant in the `NotAssigned` State, the participant remains at the `NotAssigned` State because no tour has been assigned to start.

**t5**

    pay() -> NotAssigned;

If a manager attempts to confirm payment for a participant in the `NotAssigned` State, the participant remains at the `NotAssigned` State because no tour has been assigned to pay for.

### Assigned
In the `Assigned` State, the participant has been assigned a tour with an associated `startWeek`. Payment is required to continue. 

**t6**

    pay() -> Paid;

If a manager confirms payment for a participant in the `Assigned` State, the participant continues to the `Paid` State.

**t7**

    cancel() -> Cancelled;

If a participant cancels their tour or the manager cancels the tour assigned to the participant in the `Assigned` State, the participant continues to the `Cancelled` State. No refund percent was set because, nothing was paid by the participant.

**t8**

    start() / {setRefundedPercentageAmount(0);}
      -> Cancelled;

If a manager starts the tour assigned to a participant in the `Assigned` State, the `refundPercentage` is set to 0 because no payment was made. The participant continues to the `Cancelled` State.

### Paid
In the `Paid` State, the participant's payment authentication code has been validated.

**t9**

    start() -> Started;

If a manager starts the tour assigned to a participant in the `Paid` State, the participant continues to the `Started` State. 

**t10**

    cancel() /{ setRefundedPercentageAmount(50);}
      -> Cancelled;

If a participant cancels their tour or the manager cancels the tour assigned to the participant in the `Paid` State, the refund percent is set to 50%. The participant continues to the `Cancelled` State. 

**t11**

    pay() -> Paid;

If a manager attempts to confirm payment while the participant is at the `Paid` State, the participant remains at the `Paid` state because they have already paid.

### Started
In the `Started` State, the participant's tour has started. 

**t12**

    finish() -> Finished;

When the tour is done, the participant continues to the `Finished` state.

**t13**

    cancel() /{ setRefundedPercentageAmount(10);}
      -> Cancelled;

If a participant cancels their tour or the manager cancels the tour assigned to the participant in the `Started` State, the refund percent is set to 10%. The participant continues to the `Cancelled` State. 

**t14**

    pay() -> Started;

If a manager attempts to confirm payment while the participant is at the `Started` State, the participant remains at the `Started` state because they have already paid.

**t15**

    start() -> Started;

If a manager attempts to start a tour assigned to a participant while the participant is at the `Started` State, the participant remains at the `Started` state because the tour has already started.

### Finished
In the `Finished` State, the participants tour has ended.

**t16**

    start() -> Finished;

If a manager attempts to start a tour assigned to a participant while the participant is at the `Finished` State, the participant remains at the `Finished` state because the tour has already started and ended.

**t17**

    pay() -> Finished;

If a manager attempts to confirm payment while the participant is at the `Finished` state, the participant remains at the `Finished` State because they have already paid, started and finished their tour.

### Cancelled
In the Cancelled State, the participant tour was cancelled either due to them cancelling it themselves or the manager cancelled the participant's tour.

**t18**

    pay() -> Cancelled;

If a manager attempts to confirm payment while the participant is at the `Cancelled` State, the participant remains at the `Cancelled` State because either the participant has already paid and have been reimbursed, or the participant never paid.
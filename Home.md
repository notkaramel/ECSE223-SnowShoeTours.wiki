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

<img width="1467" alt="Screenshot 2023-03-31 at 4 16 56 PM" src="https://user-images.githubusercontent.com/125671209/229221291-d34dc539-b0e0-4d2c-bd9c-d6f81282e0d1.png">

## State Transitions
### NotAssigned

In the `NotAssigned` State, a participant adds their availability and personal information.

**t1**

    assign(Tour aTour)[isGuideAvailable(aTour)] 
        /{doAssign(aTour);
        } -> Assigned;

If a guide is available for a tour within the participant's availability, the `isGuideAvailable` boolean evaluates to `True`. The participant is then assigned the tour that is the earliest in their availability, and the participant continues to the `Assigned` State.

**t2**

    assign(Tour aTour)[!isGuideAvailable(aTour)] 
        /{rejectAssign();
        } -> NotAssigned;

If a guide is not available for a tour within the participant's availability, the `isGuideAvailable` boolean evaluates to `False`. The participant remains at the `NotAssigned` State.

**t3**

    cancel() 
        /{ doRefund(0);
        } -> Cancelled;

If a participant cancels at the `NotAssigned` State, the `refundPercentage` is set to 0 because no payment was made. The participant continues to the `Cancelled` State.

**t4**

    start()[isTime()] 
        /{ doRefund(0);
        } -> Cancelled;

`TODO: ADD COMMENT`

**t5**

    start() -> NotAssigned;

If `start()` is called when the participant is in the `NotAssigned` State, the participant remains at the `NotAssigned` State because no tour has been assigned.

**t6**

    pay() -> NotAssigned;

If `pay()` is called when the participant is in the `NotAssigned` State, the participant remains at the `NotAssigned` State because no tour has been assigned.

### Assigned
**t7**

    pay()[!hasAuthCode()] 
        /{ rejectPayment();
        } -> Assigned;

If a participant's payment authentication code is not valid or null, the `hasAuthCode` boolean evaluates to `False`. The participant remains at the `Assigned` State.

**t8**

    pay()[hasAuthCode()] -> Paid;

`TODO: what is the point of reject payment?`
If a participant's payment authentication code is valid, the `hasAuthCode` boolean evaluates to `True`. The participant continues to the `Paid` State.

**t9**

    start() 
        /{ doRefund(0); 
        } -> Cancelled;

If a participant cancels at the `Assigned` State, the `refundPercentage` is set to 0 because no payment was made. The participant continues to the `Cancelled` State.

### Paid
**t10**

    start()[isTime()] -> Started;

If the current week is equal to the start week of the tour, the `isTime()` boolean evaluates to `True` because it is time for the tour to begin. The participant continues to the `Started` State. 

**t11**

    start()[!isTime()] -> Paid;

If the manager attempts to start the tour when the current week is not the start week of the tour, the `isTime()` boolean evaluates to `False`. The participant remains at the `Paid` State. 

**t12**

    cancel() 
        /{ doRefund(50);
        } -> Cancelled;

If a participant cancels at the `Paid` State, the `refundPercentage` is set to 50 because payment was made but the tour had not started. The participant continues to the `Cancelled` State.

**t13**

    pay() -> Paid;

If a manager calls `pay()` while the participant is at the `Paid` State, the participant remains at the `Paid` state because they have already paid.

### Started
**t14**

    finish() -> Finished;

When the tour is done, the participant continues to the `Finished` state.

**t15**

    cancel() 
        /{doRefund(10);}
        -> Cancelled;

If a participant cancels at the `Started` State, the `refundPercentage` is set to 10 because payment was made and the tour had started. The participant continues to the `Cancelled` State.

**t16**

    pay() -> Started;

If a manager calls `pay()` while the participant is at the `Started` State, the participant remains at the `Started` state because they have already paid.

**t17**

    start() -> Started;

If a manager calls `start()` while the participant is at the `Started` State, the participant remains at the `Started` state because the tour has already started.

### Finished
**t18**

    start() -> Finished;

If a manager calls `start()` while the participant is at the `Finished` State, the participant remains at the `Finished` state because the tour has already started and ended.

**t19**

    pay() -> Finished;

If a manager calls `pay()` while the participant is at the `Finished` State, the participant remains at the `Finished` state because they have already paid.

### Cancelled
**t20**

    pay() -> Cancelled;

If a manager calls `pay()` while the participant is at the `Cancelled` State, the participant remains at the `Cancelled` state because either the participant has already paid and have been reimbursed, or the participant never paid.
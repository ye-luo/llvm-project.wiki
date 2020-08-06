micro steps in omptarget.

1. Enter data region. map handling, allocate memory and increase reference counting. Generate H2D and D2H pair lists (for 'always' modifier), first-private array list.
2. Resolve dependency in. wait for events
3. Transfer H2D
4. Launch kernel
5. Transfer D2H
6. Create dependency out. record events.
7. Exit data region. map handling, decrease reference counting, delete first-private array items.

Rules:
* q_start must be before 2.
* q_stop must be after 6 and before 7. it also includes a sync.

Q1: Do we need to swap 1 and 2 ?

Decompose target constructs:

In nowait case,
* target: 1, q_start, 2-6, q_stop, 7
* target data:. 1, q_start, 2-3, q_stop, host region, q_start, 5, 6, q_stop, 7
* target enter data: 1, q_start, 2-3, 6 q_stop
* target exit data: 1, q_start, 2, 5-6, q_stop, 7
* target update 1, q_start, 2-3, 5-6, q_stop, 7

Without nowait clause and depdency, remove step 2 and 6.
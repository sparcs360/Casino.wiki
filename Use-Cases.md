TODO

# Other Domains We Depend On

## CasinoDomain

Handles the high-level Customer experience (after login to logout)

### Casino (Service)

Comprised on:
- The **Bank**
- A set of **Game Managers**
- A set of **Gaming Rooms**
- A set of visiting **Customers** (who aren't in a **Gaming Room**)

The "owner" is able to:
- Create a **Gaming Manager** for a particular type of **Game**
- Remove a **Gaming Manager**
- Create a **Gaming Room** and assign it to a **Gaming Manager**
- Close a **Gaming Room**
- Get the status of a **Gaming Room**
- Send a message to a **Gaming Room**
- Broadcast a message to a set of **Gaming Rooms**
- Remove a **Customer** from the Casino

### Bank (Service)

Comprised of:
- ?

The "owner" is able to:
- ?

### Game Manager (Service)

The Game Manager is responsible for running a collection of concurrent **Games** of a particular type.

Comprised of:
- A set of **Games** (of a particular type) that have been, or are being, played
- The set of **Game Events** that took place during the lifetime of each **Game**

The "owner" is able to:
- **Reset** to an initial state (all games state is destroyed)
- Retrieve the list of games that have been, or are being, played since the last reset
- Retrieve the list of **Game Events** for a particular **Game**
- Watch a reply of a game

### Gaming Room (Class)

Comprised of:
- A **Game Manager**
- A **Game**
- A set of *Spectators* (**Customers**)

The "owner" is able to:
- ?

### Game (Class)

Currently, the only game in town is *Roulette*.

Comprised of:
- ?

The "owner" is able to:
- ?

## CustomerDomain

## Customer (Service)

Comprised of:
- ?

The "owner" is able to:
- ?

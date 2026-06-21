Conditions or occurrences that we observe in the [[System]] are considered _system outputs_.

Typically, we are only interested in selected outputs occurring in some anticipated sequence which is why we model these as [[Interaction]]s. From the [Elevator Case Study](https://github.com/modelint/elevator), we might be interested in the following output:

    EVMAN >|| UI : XFER<S1> Set destination( Floor=3 )

Here we have an [[Action Type]] `external event` (as indicate by the >|| symbol) with a source [[Actor]] named `EVMAN:XFER<S1>` (an instance of XFER in the EVMAN domain) and an [[Output Target]] `UI` (the UI domain).

The [[Interaction]] name is `Set destination` (the external event name) and there is one [[Supplied Parameter]] `Floor` with the value `3`.

When (and if!) the System issues this external event, in the specified [[Interaction]] sequence [[OR10]], appropriate debugger action will be taken (most likely just recording and or announcing the occurrence and moving on to the next Interaction).


### Identifiers
1. Number

### Attributes

No non-referential attributes.
## init
```
def __init__(self,id,status,age,home,work,exposed_time,infected_time,recovered_time,infection_multiplier):

    global num_schools

    self.id=id
    self.status=status
    self.age=age
    self.home=home
    self.location=home
    self.exposed_time=exposed_time
    self.infected_time=infected_time
    self.recovered_time=recovered_time
    self.infection_multiplier=infection_multiplier

    if self.age>=5 and self.age<18:
        self.work="S"+str(rn.randint(1,num_schools))
    else:
        self.work=work

    self.setStageTime()
```

Called upon object instantiation. Takes the input parameters, and stores them as attributes. If the person is inbetween 5 and 18, they are assigned a random school location, else, they are assigned a school location. `setStageTime` is called to update the current stage time with the relevant one based on their status.

## setStageTime
```
def setStageTime(self):

    if self.status=="S" or self.status=="D":
        self.current_stage_time=0
    elif self.status=="E":
        self.current_stage_time=self.exposed_time
    elif self.status=="I" or self.status=="H":
        self.current_stage_time=self.infected_time
    elif self.status=="R":
        self.current_stage_time=self.recovered_time
```

Used to update `current_stage_time` when the status of the agent changes. Time for all stages, bar susceptible and dead, is a fixed value passed upon instantiation of an object. For those outlier stages, the time is set to 0, so it is always stored as a negative number, because status only changes if certain conditions are true, which are not time related.

## locate
```
    def locate(self,time):

        global lockdown

        self.location=self.home
        if self.status=="H":
            self.location="HOSPITAL"
        elif self.age>18 and self.age<65 and time>=9 and time<=17:
            self.location=self.work
        elif self.age>=5 and self.age>18 and time>=8 and time<=15:
            self.location=self.work
        if lockdown and self.location!="HOSPITAL":
            self.location=self.home
```

Calculates the current position of the agent. If hospitalised, the agent is always at the hospital, otherwise, a child is at school from 08:00 to 15:00 and an adult is at work from 09:00 to 17:00. The exception is if the population is in lockdown, during which all agents are at their home location.


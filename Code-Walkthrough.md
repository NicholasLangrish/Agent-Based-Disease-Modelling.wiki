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

## updateStatus
```
def updateStatus(self,infected_locations,global_infection_chance):

    global total_infected_per_location
    global hospitalisation_edges
    global school_edges
    global hospitalisation_calculator
    global death_calculator

    if self.status=="S" and self.location in infected_locations:
        if self.location[0]=="S" and rn.randint(1,100)<=global_infection_chance*self.infection_multiplier*2:
            self.status="E"
            self.setStageTime()
        elif rn.randint(1,100)<=global_infection_chance*self.infection_multiplier:
            self.status="E"
            self.setStageTime()
            school_edges.append(tuple([self.location,self.id]))
    else:
        self.current_stage_time-=1
        #Updates the infected locations list with infected people
        if self.status=="I" or self.status=="H":
           if [self.location,self.id] not in total_infected_per_location:
               total_infected_per_location.append([self.location,self.id])
        if self.current_stage_time==0:
            if self.status=="E":
                if rn.randint(0,hospitalisation_calculator)<=self.age:
                    self.status="H"
                    hospitalisation_edges.append(tuple([self.location,"HOSPITAL"]))
                    self.location="HOSPITAL"
                else:
                    self.status="I"
            elif self.status=="H":
                if rn.randint(1,death_calculator)<=3:
                    self.status="D"
                else:
                    self.status="R"
            elif self.status=="I":
                self.status="R"
            elif self.status=="R":
                self.status="S"
            self.setStageTime()
```

Called every hour. Standard calling reduces `current_stage_time` by 1. If `status` is "S", meaning susceptible, and the agent is in the same location as an infectious person, a random number is generated. If that number is less than or equal to the number calculated using the global infection chance multiplied by the personal infection chance, then they are exposed. If `current_stage_time` is 0, and `status` is "E", meaning exposed, a random number is calculated. If the generated number is less than or equal to `age`, the `status` goes to "H", else, it is "I". If the agent is hospitalised, they have a 3 in `death_calculator` chance of dying. Else, they recover. All other stages progress to the next natural stage.
## Library imports

`#! /usr/bin/env python
import random as rn

import matplotlib.pyplot as plt
import networkx as nx`

Imports libraries. random for adding randomness to the simualtion. matplotlib to visualise the data. networkx to generate a graph showing the geographical distribution of infection

## __init__

`def __init__(self,id,status,age,home,work,exposed_time,infected_time,recovered_time,infection_multiplier):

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

        self.setStageTime()`

Sets up the necessary variables for an object of class Agent to run correctly. Assigns standard work location unless the person is a child, then self.work represents their school.

## setStageTime

`def setStageTime(self):

        if self.status=="S" or self.status=="D":
            self.current_stage_time=0
        elif self.status=="E":
            self.current_stage_time=self.exposed_time
        elif self.status=="I" or self.status=="H":
            self.current_stage_time=self.infected_time
        elif self.status=="R":
            self.current_stage_time=self.recovered_time`

Changes the current stage time to the relevant one for the agent's current status. If susceptible or dead, status time is 0, so it will never be called until a status change

## locate

`def locate(self,time):

        global lockdown

        self.location=self.home
        if self.status=="H":
            self.location="HOSPITAL"
        elif self.age>18 and self.age<65 and time>=9 and time<=17:
            self.location=self.work
        elif self.age>=5 and self.age>18 and time>=8 and time<=15:
            self.location=self.work
        if lockdown and self.location!="HOSPITAL":
            self.location=self.home`

Finds the current location of the agent and assigns that to self.location. Location can be "HOSPITAL" if hospitalised, a work address (format "W"+int), a school address (format "S"+int) or a home address (format "H"+int)

## updateStatus

`if self.status=="S" and self.location in infected_locations:
            if self.location[0]=="S" and rn.randint(1,100)<=global_infection_chance*self.infection_multiplier*2:
                self.status="E"
                self.setStageTime()
            elif rn.randint(1,100)<=global_infection_chance*self.infection_multiplier:
                self.status="E"
                self.setStageTime()
                school_edges.append(tuple([self.location,self.id]))`

If the agent is susceptible, checks if they are in a location with an infected person. If they are, and the chance of infection (calculated using the global infection chance and person specific multiplier) is greater than or equal to a random number between 1 and 100, then their status changes from susceptible to exposed

`else:
            self.current_stage_time-=1
            if self.status=="I" or self.status=="H":
                if [self.location,self.id] not in total_infected_per_location:
                    total_infected_per_location.append([self.location,self.id])`

Updates the list of infected people per location used for networkx

` if self.current_stage_time==0:
                if self.status=="E":
                    if rn.randint(0,hospitalisation_calculator)<=self.age:
                        self.status="H"
                        hospitalisation_edges.append(tuple([self.location,"HOSPITAL"]))
                        self.location="HOSPITAL"
                    else:
                        self.status="I"
                elif self.status=="H":
                    if rn.randint(1,death_calculator)<=2:
                        self.status="D"
                    else:
                        self.status="R"
                elif self.status=="I":
                    self.status="R"
                elif self.status=="R":
                    self.status="S"
                self.setStageTime()`

Updates the status if the current stage time is at the end. If the random number generated is lesser or equal to the age when exposed, the agent is hospitalised. If the person was hospitalised, a random number is generated and if that is between 1 and the death_calculator, and if that number is less than or equal to 2, the person dies.


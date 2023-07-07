## init ## 
`#Called upon instantiation of Agent, initilaises necessary attributes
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

    #Assigns each person either a workplace as passed originally or a school location
    if self.age>=5 and self.age<18:
        self.work="S"+str(rn.randint(1,num_schools))
    else:
        self.work=work

    self.setStageTime()`

Called upon object instantiation. Takes the input parameters, and stores them as attributes. If the person is inbetween 5 and 18, they are assigned a random school location, else, they are assigned a school location. `setStageTime` is called to update the current stage time with the relevant one based on their status.
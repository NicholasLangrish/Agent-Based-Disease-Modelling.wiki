Welcome to the Python-Agent-Based-Epidiemological-Modelling wiki!

This program allows the simulation of a disease through a population based on a series of pre-defined parameters, then producing a matplotlib data representation.

## Necessary libraries:
* random
* matplotlib
* networkx

## Data output
<img src="https://github.com/NicholasLangrish/Agent-Based-Disease-Modelling/blob/main/media/Both.png" width="600">
<img src="https://github.com/NicholasLangrish/Agent-Based-Disease-Modelling/blob/main/media/Both2.png" width="600">
<img src="https://github.com/NicholasLangrish/Agent-Based-Disease-Modelling/blob/main/media/Both3.png" width="600">

## Configuration:

`num_agents`
The number of people in the simulated environment. 

`num_days`
Simply the number of days the simulation will run for.

`infection_chance`
The percentage chance of infection when susceptible and in the same location as an infectious person.

`start_statuses`
The decimal values representing the starting proportion of people at each stage (susceptible, exposed, infected, recovered).

`num_homes`
The number of homes in the simulation.

`num_workplaces`
The number of workplaces in the simulation.

`num_schools`
The number of schools in the simulation.

`infection_multiplier_range`
Every agent has an integer infection multiplier which increases their chance of becoming infectious. Define the upper and lower bounds here in format [lower, upper].

`hospitalisation_calculator`
Generates a random number every hour inbetween this and 0, and if age is larger than this, the person is hospitalised.

`death_calculator`
1 in this number of people will die when hospitalised.

`time_e`
Specifies the range of time (in hours) people can spend exposed in format [lower, upper].

`time_i`
Specifies the range of time (in hours) people can spend infected in format [lower, upper].

`time_r`
Specifies the range of time (in hours) people can spend recovered in format [lower, upper].

`lockdown_days`
The start and end day of a lockdown (set to -1 if undesired). During this period no-one will go to work or school.

`second_wave_day`
The day at which a second wave of the disease will be released into the situation. Set to -1 if undesired.

`people_infected_at_new_wave`
Specifies the number of people who will be exposed to the disease at the second wave.


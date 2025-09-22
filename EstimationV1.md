# Project Estimation - CURRENT

Date: 05/05/2024

Version: 20240505

# Estimation approach

Consider the EZElectronics project in CURRENT version (as given by the teachers), assume that you are going to develop the project INDEPENDENT of the deadlines of the course, and from scratch

# Estimate by size

###

|                                                                                                         | Estimate    |
| :------------------------------------------------------------------------------------------------------ | :---------- |
| NC = Estimated number of classes to be developed                                                        | 18          |
| A = Estimated average size per class, in LOC                                                            | 300         |
| S = Estimated size of project, in LOC (= NC \* A)                                                       | 5400        |
| E = Estimated effort, in person hours (here use productivity 10 LOC per person hour)                    | 540         |
| C = Estimated cost, in euro (here use 1 person hour cost = 30 euro)                                     | 16200       |
| Estimated calendar time, in calendar weeks (Assume team of 4 people, 8 hours per day, 5 days per week ) | 3.375 weeks |

# Estimate by product decomposition

###

| component name       | Estimated effort (person hours) |
| :------------------- | :------------------------------ |
| requirement document | 120                             |
| GUI prototype        | 50                              |
| design document      | 30                              |
| code                 | 250                             |
| unit tests           | 50                              |
| api tests            | 25                              |
| management documents | 10                              |

# Estimate by activity decomposition

###

| Activity name                                                 | Estimated effort (person hours) |
| :------------------------------------------------------------ | :------------------------------ |
| Reverse engineering & defining purposes                       | 20                              |
| Stakeholders & interfaces                                     | 5                               |
| Functional and NON functional requirements                    | 50                              |
| Use cases                                                     | 50                              |
| GUI                                                           | 60                              |
| Glossary & System design                                      | 5                               |
| Context diagram                                               | 5                               |
| Stories & personas + Deployment diagram                       | 10                              |
| Coding                                                        | 250                             |
| monitoring progress                                           | 10                              |
| Test (plan, acceptance, unit and system, integration testing) | 80                              |

###

![Gantt chart](DiagramsV1/GanttChartV1.png)

# Summary

Le stime dei progetti sono simili in tutti e 3 gli approcci utilizzati.
Abbiamo però notato che la stima nel diagramma di Gantt occupa un maggior numero di ore.
Questo probabilmente perchè abbiamo cercato di separare le fasi del progetto tra di loro, in modo da avere un diagramma più pulito; ciò ha risultato in alcuni giorni con una minore produttività. Abbiamo inoltre notato una maggior difficoltà nell'assegnare le tempistiche di quelle attività che occupano poco tempo nella giornata: come monitorare i processi, le interfacce o il glossario.

|                                    | Estimated effort | Estimated duration |
| :--------------------------------- | :--------------- | :----------------- |
| estimate by size                   | 540              | 3.375 weeks        |
| estimate by product decomposition  | 510              | 3.1875 weeks       |
| estimate by activity decomposition | 545              | 3.41 weeks         |

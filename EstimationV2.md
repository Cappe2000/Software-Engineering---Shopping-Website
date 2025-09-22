# Project Estimation - FUTURE

Date: 04/05/2024

Version:

# Estimation approach

Consider the EZElectronics project in FUTURE version (as proposed by your team in requirements V2), assume that you are going to develop the project INDEPENDENT of the deadlines of the course, and from scratch (not from V1)

# Estimate by size

###

|                                                                                                         | Estimate    |
| :------------------------------------------------------------------------------------------------------ | :---------- |
| NC = Estimated number of classes to be developed                                                        | 25          |
| A = Estimated average size per class, in LOC                                                            | 300         |
| S = Estimated size of project, in LOC (= NC \* A)                                                       | 7500        |
| E = Estimated effort, in person hours (here use productivity 10 LOC per person hour)                    | 750         |
| C = Estimated cost, in euro (here use 1 person hour cost = 30 euro)                                     | 22500       |
| Estimated calendar time, in calendar weeks (Assume team of 4 people, 8 hours per day, 5 days per week ) | 4.688 weeks |

# Estimate by product decomposition

###

| component name       | Estimated effort (person hours) |
| :------------------- | :------------------------------ |
| requirement document | 170                             |
| GUI prototype        | 80                              |
| design document      | 35                              |
| code                 | 320                             |
| unit tests           | 90                              |
| api tests            | 40                              |
| management documents | 10                              |

# Estimate by activity decomposition

###

| Activity name                                                     | Estimated effort (person hours) |
| :---------------------------------------------------------------- | :------------------------------ |
| Reverse engineering & defining purposes                           | 20                              |
| Verifying correctness, solidity and integrity of new requirements | 10                              |
| Stakeholders & interfaces                                         | 5                               |
| Functional and NON functional requirements                        | 70                              |
| Use cases                                                         | 60                              |
| GUI                                                               | 90                              |
| Glossary & System design                                          | 5                               |
| Context diagram                                                   | 5                               |
| Stories & personas + Deployment diagram                           | 10                              |
| Coding                                                            | 320                             |
| monitoring progress                                               | 15                              |
| Test (plan, acceptance, unit and system and integration testing)  | 130                             |
| Final consideration, final revision and summary conclusion        | 15                              |

###

![Gantt chart](DiagramsV2/GanttChartV2.png)

# Summary

Le stime dei progetti sono simili in tutti e 3 gli approcci utilizzati.
Abbiamo però notato che la stima nel diagramma di Gantt occupa un maggior numero di ore.
Questo probabilmente perchè abbiamo cercato di separare le fasi del progetto tra di loro, in modo da avere un diagramma più pulito; ciò ha risultato in alcuni giorni con una minore produttività. Abbiamo inoltre notato una maggior difficoltà nell'assegnare le tempistiche di quelle attività che occupano poco tempo nella giornata: come monitorare i processi, le interfacce o il glossario.

|                                    | Estimated effort | Estimated duration |
| :--------------------------------- | :--------------- | :----------------- |
| estimate by size                   | 750              | 4.688 weeks        |
| estimate by product decomposition  | 745              | 4.656 weeks        |
| estimate by activity decomposition | 755              | 4.719 weeks        |

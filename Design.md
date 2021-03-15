# Design
## Sequence Diagrams

### 1) Login
![Sequence Diagram 1](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram01.png)

### 2) Create Task
![Sequence Diagram 2](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram02.png)

### 3) Sort Tasks
![Sequence Diagram 3](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram03.png)

### 4) Add Subtask
![Sequence Diagram 4](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram04.png)

### 5) Logout
![Sequence Diagram 5](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram05.png)

### 6) Change Task Info
![Sequence Diagram 6](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram06.png)

### 7) Create Task List
![Sequence Diagram 7](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram07.png)

### 8) Change Section Info
![Sequence Diagram 8](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram08.png)

### 9) Change List Info
![Sequence Diagram 9](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram09.png)

### 10) Archive List
![Sequence Diagram 10](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram10.png)

### 11) Search Tasks
![Sequence Diagram 11](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram11.png)

### 12) Filter Tasks
![Sequence Diagram 12](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram12.png)

### 13) Reschedule Overdue List
![Sequence Diagram 13](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram13.png)

### 14) Open App
![Sequence Diagram 14](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram14.png)

### 15) Register New User
![Sequence Diagram 15](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram15.png)

### 16) Reschedule Task
![Sequence Diagram 16](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram16.png)

### 17) Update User Info
![Sequence Diagram 17](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram17.png)

### 18) Create Section
![Sequence Diagram 18](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram18.png)

### 19) Move Task To Different Section
![Sequence Diagram 19](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram19.png)

### 20) Move Task To Different List
![Sequence Diagram 20](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram20.png)

### 21) Close App
![Sequence Diagram 21](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram21.png)

### 22) View List Of All Users
![Sequence Diagram 22](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram22.png)

### 23) Reset Password
![Sequence Diagram 23](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/SequenceDiagram23.png)

## Implementation Class Diagram
![Implementation Class Diagram](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/ImplementationClassDiagram.png)

## Design Patterns
Notes regarding design decisions influenced by design patterns that we wanted/needed to incorporate (how we decided to incorporate the design pattern, and the reasoning for the change).

### 1) Singleton
__Decision:__ <br>
We are using a singleton pattern for our System and UI classes.

__Reasoning:__ <br>
We have decided to implement the singleton pattern in these classes because we do not want there to be more than one instantiation of these classes.

### 2) Command
__Decision:__ <br>
Not incorporated yet, haven't gotten to this lecture yet.

__Reasoning:__ <br>


### 3) State
__Decision:__ <br>
Not incorporated yet, haven't gotten to this lecture yet.

__Reasoning:__ <br>


### 4) Visitor
__Decision:__ <br>
We decided to incorporate the Visitor pattern to handle searching for Tasks, Sections, and/or Lists. Lists and Sections are broken into their sub-parts, until eventually visit(Task) for the individual Tasks is called. So technically all search results utilize visit(Task). The "Element" interface was named Searchable, and is implemented by Task, TaskList, and Section, and is used by the SearchTaskVisitor, which implements SearchVisitor. We also utilized the Object Adapter pattern, see below.

__Reasoning:__ <br>
We weren't originally using any specific pattern to handle searching, and it seemed like we could apply this reasonably well to searches, and that it would make searching significantly less complex than originally planned.

### 5) MVC
__Decision:__ <br>
Not incorporated yet, haven't gotten to this lecture yet.

__Reasoning:__ <br>

### 6) Object Adapter
__Decision:__ <br>
We decided to incorporate the Object Adapter pattern throughout, mainly utilizing Lists as the adaptee, and also, notably, for our search functionality. We decided to make all Tasks being displayed belong to a TaskList (not necessarily their actual TaskList), and so it seemed fitting to add the search(searchTerm) function to the TaskList class. However, search will actually be backed by the SearchTaskVisitor class.

__Reasoning:__ <br>
utilizing the simpler search(searchTerm) allows callers to not need to know what goes on in the background, or that it's a visiter; "search" makes much more sense than "visit".

## UI Design
###
![UI Design 1](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 2](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 3](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 4](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 5](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 6](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 7](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 8](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 9](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 10](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 11](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 12](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 13](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 14](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 15](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 16](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 17](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 18](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 19](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 20](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 21](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 22](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
###
![UI Design 23](https://github.com/FlightlessPenguins/CS2263ClassProject/blob/main/DesignResources/UI01.png)
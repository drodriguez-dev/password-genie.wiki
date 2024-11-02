# Architecture
This is a **n-layer** solution that provides a way to generate passwords using different strategies. The solution is divided into the following layers, from bottom to top.

## Crosscutting Layer
Provides the common classes ([POCO](https://en.wikipedia.org/wiki/Plain_old_CLR_object) & logic) for the solution. Only non-specific classes are included in this layer.
  - *pg-entities*: This project contains the entities for the solution. Only the entities that must traverse all the layers are included here. The entities that are shared with the inmediate lower layer are declared in the namespace "Entities" of the lower layer.
  - *pg-shared*: This project contains the common logic that can be used in any layer. Only the logic that it's expected to be called from any layer goes here.

## Data Access layer
Provides the data access to the dictionary file. Its main purpose is to read the data requested by the logic layer.
  - *pg-data-files*: Data access methods for managing files (dictionaries, word trees, ...). Any other dictionary type can be implemented here.

Only application files are managed in the data access layer. Files **provided** by external actors are managed in the interface layer. As an example, the word tree files are managed in the data access layer to load them and use them in the logic layer. The **extract** command uses a dictionary file provided by the user, so it's managed in the interface layer. It also generates a word tree file that will be send to the interface layer and then saved into a file.

## Logic layer
This layer contains only logic, external data and interactions are handled by the interface layer.
  - *pg-logic*: This project contains the main logic to generate the passwords. It's divided into the following sub-layers:
    - Generators: Contains the classes to generate the passwords using different strategies. New strategies can be implemented here.
    - Loaders: Contains the classes to load the data from the data access layer. The data layer is responsible to provide a list of words, and the logic layer will use them to create the necessary structure to generate the passwords. This structure is loaded only once and kept in memory.
    - Extractors: Contains utility classes to extract the data from the dictionary file and create the word tree file. 

## Interface layer
This layer is responsible for the communication between the external world and the logic layer. It will convert external data and interactions into entities and actions that the logic layer can understand. It will also convert the results from the logic layer into a format that the external world can understand.
  - *pg-interface-cmd*: Provides the command line parsing for the console application and defines the commands and options available. It will also handle the exceptions and pass a human-readable message to the caller.
  - *pg-wasm-pwdgen*: Web application that acts as an interface between the user and the logic layer.

## Deployables
This layer contains the final projects to be build. 
  - *pg-console-genpwd*: Entry point for the `genpwd` command. Provides the console application to generate the passwords and outputs the messages to the user. Any other console commands can be implemented here in the future.

##Tests
Provides the unit tests for all the layers. This project is also divided into the same layers as the main solution.

# Exceptions
Every layer contains its own specific exceptions to handle custom errors. Exceptions are only thrown for exceptional cases, expected cases are handled by the return values. Exceptions are catched in the layer that can handle them and rethrown (or not catched) if necessary. Rethrowning a new exception is allowed to provide more context to the caller, but always including the original exception as the inner exception.
# Eclipse-Plugin for Students with Artemis – Code Review overview
# Install
To install and run the product locally for development simply use eclipse and install all plugins from the Update Site. For further readings follow “Development” from the Eclipse-Plugin for Grading.
# Main Changes
The main architecture is based on the one presented in the grading-product. Only a few changes were made to split the two products. In the following these changes will be explained. For further readings on the architecture please read the Architecture chapter of the grading product. 

To ensure a parallel development of the grading product and the student product, one focus was to split those two products as clean as possible, while using the same core functionalities. This enables bugfixes of the core to be used in both products and existing functionalities and code to be reused.

Following files were changed:
- SystemwideController: [text] (https://github.com/kit-sdq/programming-lecture-eclipse-artemis/blob/dev-artemis-student/bundles/edu.kit.kastel.sdq.eclipse.grading.core/src/edu/kit/kastel/sdq/eclipse/grading/core/SystemwideController.java)
- ArtemisController: [text] (https://github.com/kit-sdq/programming-lecture-eclipse-artemis/blob/dev-artemis-student/bundles/edu.kit.kastel.sdq.eclipse.grading.core/src/edu/kit/kastel/sdq/eclipse/grading/core/ArtemisController.java)
- ArtemisClient is split in multiple clients: [text](https://github.com/kit-sdq/programming-lecture-eclipse-artemis/tree/dev-artemis-student/bundles/edu.kit.kastel.sdq.eclipse.grading.client/src/edu/kit/kastel/sdq/eclipse/grading/client/rest)


This resulted in splitting the existing controllers of the grading product in one for the student product and one for the grading product. This split happened in the SystemwideController as well as in the ArtemisController. Sometimes implemented functionalities were overwritten due to missing rights of a student compared to a tutor.

Both controllers were made abstract and two subclasses which extend the abstract class were introduced. One being for the grading product and one for the student product. Functionalities which are used by both products are set in the abstract class, and product specific in the subclasses. Additionally, the interfaces were adapted and split accordingly. 

The ArtemisController kept a lot of functionalities which are currently not used by the student product, but are planted to be used in a later version. Also, the controller is meant to connect the SystemwideController with the Rest-Client and as a result of that all functionalities which are not concerned with REST-calls were outsourced in separate controllers. 

Furthermore, the ArtemisClient was refactored due to continuously growing interface and number of lines in the class. 
Therefore, the interface was split in multiple interfaces by domain. For instance, an interface only for REST-calls concerned with exams was introduced. This allows a better encapsulation of logic and easier overview of the implemented Rest-calls. 

Functionality which is used by the view of both plugins were moved to a new project called edu.kit.kastel.sdq.eclipse.common.view ([text](https://github.com/kit-sdq/programming-lecture-eclipse-artemis/tree/dev-artemis-student/bundles/edu.kit.kastel.sdq.eclipse.student.view))

# View and new functionalities

## View
The view is split in three tabs. The main tab is similar to the one used by the grading product. Here courses, exams and exercises can be selected. Selected exercises can than be started, submitted or cleaned. Starting an exam clones the git repository in the local workspace. Submitting an exam commits new changes and pushes them to origin git repository. Cleaning reverts all uncommitted changes. 

In the Result tab results of the selected exercise are shown. Here you can see how many automatically executed tests were successful. 

In the exam tab the currently selected exam can be started and additional information is shown.
The student view is located here: [text](https://github.com/kit-sdq/programming-lecture-eclipse-artemis/tree/dev-artemis-student/bundles/edu.kit.kastel.sdq.eclipse.student.view)

## Websocket
One main new functionality is the websocket. It is introduced in the client project and got an own controller interface. The IWebsocketClient is concerned with setting up a websocket using the STOMP and SockJs protocol. Additionally, it is secured with SLL. The ArtemisSockJsSessionHandler handles incoming SockJs events. It subscribes to two topics. One which sends an event when a new submission was pushed to a git repo and one which sends an event when new results are available. 

Jump to implementation: [text] (https://github.com/kit-sdq/programming-lecture-eclipse-artemis/tree/dev-artemis-student/bundles/edu.kit.kastel.sdq.eclipse.grading.client/src/edu/kit/kastel/sdq/eclipse/grading/client/websocket)

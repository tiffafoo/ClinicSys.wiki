Part 0: Tiff (adding a thing)  
Part 1: Hugo  
Part 2.1: Drew & Sevan  
Part 2.2: Tiff & Hugo  
Part 2.3: Sevan  
Part 3: Tiff & Drew  

***

#Part IV: GUI
In this last phase, you will build a text user interface and a GUI for the clinic system. We will use
the Model-View-Controller design pattern, so that the Model (which will be our Clinic class) can
notify various views (text-based and GUI) whenever its state changes.  

NOTE: You do not need to create separate test applications! Yay!

## Part 0 – Changes to PatientVisitManager interface and Clinic concrete class

Oh noes, we forgot an important method! Add the following method definition to your
PatientVisitManager interface:

    /**
    *	Updates the	priority of the	first	visit	in the	triage	queue to
    *	a new priority.
    *
    *	@param newPriority
    *	    The	new priority after triage
    */
        void changeTriageVisitPriority(Priority	newPriority)
             throws NonExistingVisitException;

Implement this method in your Clinic class. This method will update the priority of the next triage
visit (Priority NOTASSIGNED) to the newPriority.

##Part 1 – Make the Clinic an Observable class

Make the Clinic class extend the Observable class: Clinic is our model and as such it will notify
views when there are changes.

Add the setChanged and notifyObservers method invocations in the methods listed below; these
are the only methods which will require the view to be made aware. Note that the Object arg to be
set in the notifyObservers invocation will vary depending on the method:

changeTriageVisitPriority	->	invoke	notifyObservers(newPriority)  
createVisit	->	invoke	notifyObservers(newVisit)  
findPatient	->	invoke	notifyObservers(patient)  
nextForTriage	->	invoke	notifyObservers(optionalVisit)  
nextForExamination	->	invoke	notifyObservers(optionalVisit)  
registerNewPatient	->	invoke	notifyObservers(patient)  

##Part 2 – Simple Text User Interface (TUI) application

We will now code a basic menu driven TUI application that will allow a user to connect and
interact with the clinic database. This application will provide commands that reflect some of the
DawsonClinic system. For simplicity, you DO NOT have to ask the user to input any medication.
Refer to the given sample output run (page 6).

The additional text user interface types required:

1. The groupX.clinic.ui.TextView class:  
  1. Must implement Observer.  
  2. The constructor gets a handle to an Observable model and adds itself to the
model’s observer list  
  3. The update method must look at the type of the Object arg, and based on the
type, display the appropriate information. Use private methods for each of the
different displays. Note that when you are checking if the type of a generic type,
you will need to use the wildcard syntax (i.e., `if (arg instanceof`
`Optional<?>`), and you will get an unchecked warning when you cast)  
  4. Notice that the view to display an Optional<Visit> will be the same, even though
two different actions can cause it (i.e., a Visit is displayed both when you ask for
next visit to triage and when you ask for next visit to examine)  

2. The groupX.clinic.ui.TextController class:
  1. must have the following private member:
`private PatientVisitManager model;`
• The Command enum is used to determine the user’s request:
    ```
    private enum Command
    {
        PATIENT_INFO, NEW_PATIENT, NEW_VISIT, NEXT_TO_TRIAGE, CHANGE_PRIORITY,
        NEXT_TO_EXAMINE, STOP
    }
    ```
  2. it must have the following constructor:
public TextController(PatientVisitManager model)
  3. Notice that the controller will interact with a PatientVisitManager -> this is the
Model (Clinic implements PatientVisitManager), but it is not Observable. In this
case, the Controller is not observing the model, so we can program to the
interface.
  4. code a method `public void run()` which is the main loop of the application.
This method will:
    1. create and display the text menu
    2. get the user input – you may need private methods to get all required user
input beyond the menu choice for some options
    3. catch exceptions in the controller and display error messages
    4. invoke the correct method on the model -> but you don’t have to do anything
with the returned objects from the model, since the view is observing.
    5. when the user chooses Stop, you will have to close the clinic in the model.
3. The groupX.clinic.DawsonClinicTextApp class:
The application class (given below) must instantiate the required objects and invoke the
controller’s run method.

```
package groupX.clinic;  
import dw317.clinic.ClinicFactory;
import dw317.clinic.data.interfaces.PatientDAO; 
import dw317.clinic.data.interfaces.VisitDAO;  
import groupX.clinic.business.Clinic; 
import groupX.clinic.data.PatientListDB; 
import groupX.clinic.data.VisitQueueDB;
import groupX.clinic.data.ObjectSerializedList;  
import groupX.clinic.ui.TextController;
import groupX.clinic.ui.TextView;  
import groupX.dawsonclinic.DawsonClinicFactory;  
 
public class DawsonClinicTextApp {  
    public static void main(String[] args) {  
       ClinicFactory factory =  
        DawsonClinicFactory.DAWSON_CLINIC;  
        PatientDAO patientDb =  
           new PatientListDB(new ObjectSerializedList("datafiles/database/patients.ser" ,  
                                                         "datafiles/database/visits.ser"),  
        factory.getPatientVisitFactory());  
        VisitDAO visitDb = new VisitQueueDB(new ObjectSerializedList ("datafiles/database/patients.ser" ,  
                                                                        "datafiles/database/visits.ser"),  
        factory.getPatientVisitFactory());  
        Clinic model = new Clinic(patientDb, visitDb, factory);  
        TextView view = new TextView(model);  
        TextController controller = new TextController(model);  
        controller.run();  
    }  
}  
```
Execute the application to ensure that it functions as expected. Refer to the given sample output
run (page 6).

##Part 3 – Graphical User Interface

1. In the groupX.clinic.UI package, create a GUIViewController class. First get the look and feel
done. You can use WindowBuilder, or code directly, or a combination of both. If you use
WindowBuilder, create your class by going to File – New – Other – WindowBuilder – Swing
Designer – Jframe.  

  1. Note that you should have a JPanel in the center section which will hold 2 JPanel: one for
the radio buttons and select button, and one for the results (it will hold a textarea). (Hint:
When you see JPanels under each other, it means the parent JPanel has a grid layout with
the correct number of rows). The radio button and results JPanels are either visible or not,
depending on the context -> this will be handled in the code in step 2 below.  

  2. Your GUI should look something like the following. Note that we have simplified the required
functionality to reflect a nurse/doctor’s station, not the registration desk. This view shows the
JPanel that would be visible if the Prioritize Triage button was clicked. Note that Radio
Buttons need to be added to a ButtonGroup to ensure only one is selected.  

Remember to add `this.setVisible(true);` as the last line in the constructor!!

Also refer to the screenshots on page 8.

2. Add View and Controller functionality.  
  1. Delete the main method: we will create a separate application class to launch everything.  
  2. make the GUIViewController implement Observer.  
  3. change the GUIViewController constructor so that it gets a handle to a Clinic model, and
add a private instance field to keep a reference to the model. Within the constructor, also
add yourself to the model’s observer list. Finally, control which JPanels are visible.
  4. you need to listen for each of the events when someone clicks on a button. Double-click
the buttons in the WindowBuilder design, or write your code directly. You can use
anonymous inner classes or create new private inner classes that implement
ActionListener to take care of each button event (your choice).  
  5. Within the Next to Triage and Next to Examine actionPerformed methods, all you will do
is invoke the appropriate model method  
  6. Within the Prioritize Triage actionPerformed method, you will have to make the JPanel
with radio buttons become visible  
  7. Within the Priority Select button actionPerformed button, you need to check which radio
buttons is selected, and use this to invoke the changeTriageVisitPriority method on
the model. Make sure that you hide the radio button JPanel once you are done  
  8. Finally, within the update method, you will need to write results to the result JPanel’s
textarea. This JPanel and the TextArea need to be declared as instance variables so that
they are accessible.  
  9. You do NOT need to provide error messages if exceptions occur, but don’t crash! Catch
potential exceptions, but do nothing.  

Add the following application:
```
package groupX.clinic;
import groupX.clinic.business.Clinic;
import groupX.clinic.data.ObjectSerializedList;
import groupX.clinic.data.PatientListDB;
import groupX.clinic.data.VisitQueueDB;
import groupX.clinic.ui.GUIViewController;
import groupX.dawsonclinic.DawsonClinicFactory;
import dw317.clinic.ClinicFactory;
import dw317.clinic.data.interfaces.PatientDAO;
import dw317.clinic.data.interfaces.VisitDAO;

public class DawsonClinicGUIApp {
    public static void main(String[] args) {
    ClinicFactory factory = DawsonClinicFactory.DAWSON_CLINIC;
    PatientDAO patientDb = new PatientListDB(new ObjectSerializedList("datafiles/database/patients.ser" ,
                                                                        "datafiles/database/visits.ser"),
    factory.getPatientVisitFactory());
    VisitDAO visitDb = new VisitQueueDB(new ObjectSerializedList("datafiles/database/patients.ser" ,
                                                                   "datafiles/database/visits.ser"),
    factory.getPatientVisitFactory());
    Clinic model = new Clinic(patientDb, visitDb, factory);
    GUIViewController app = new GUIViewController(model);
    }
}
```
Bonus:

You will get bonus points if you implement also a window app which will allow you to
enter new patients in the patient file, the registration desk, like you already did in last
week's lab. 
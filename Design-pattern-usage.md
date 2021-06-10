# Singleton
NacinRada; Company; VirtualTime;
Account System

"Company" is used to save all uploads
data, “Work Mode” is used to determine
mode, "VirtualTime" is used for
setting and reading virtual time,
"Accounting System" for tracking company accounts

# Factory Pattern
ActivityFileProduct;
Price listFileProduct;
FileProduct Capacities;
LocationsFileProduct;
PersonFileProduct;
CompanyFileProduct;
VehiclesFileProduct;
ConcreteCreator; FileCreator;
FileProduct

Because it is necessary to create instances of all classes from
file, but in different ways. With help
"Product" defines the interface or function
which returns to us a list of all instances of objects, with
We implement this with the "CononcreteProduct" classes
interface and define how objects will be read from
file. With the "Creator" interface or
a method that returns an object of type "Product" and this
we implement the same interface in "ConcreteCreator"
so that the correct object is returned.

# Bridge 

ArtistImplementatorAbstraction;
PerformerActivities; IActivity;
End of the Program; Vehicle Rental;
Overview of Available Places;
Overview of AvailableVehicles; Transition;
Invoice Printout; Vehicle return;
ZaradaNajam;
Payment of User Debts;
Financial condition; User Accounts;

Because all activities have a common interface
("IActivity"), and this pattern allows us to
we derive any class that implements that
interface. So, the interface with the function "perform ()",
which activities they implement,
"PerformerImplementatorAbstraction" us
defines a function that receives an object that
implements the "IActivity" interface, and the function for
performing the activity itself, a
"PerformerActivity" expands it
implements and initiates activities.


# Iterator 

Iterator; IteratorContainer;
CompositeIterator

For sequential access to the elements of the aggregate
object, that we can move through the Composite.


# Facade 

Inventor; FacadeSystem Find 

To find links between accounts and locations
through the uniform interface they implement

# Builder 

ConcreteBuilder; Builder;
CompanyDirector

To create a company, or its tree, because
it is a complex object so we have to separate its
construction.

# Composite 

Organizational Unit;
OrganizationalUnitComposite

Assembling organizational units into a tree, and
their processing through the implementation of decorators and
aggregation through an iterator.

# Decorator 

CompositeDecorator;
CompositeInterface;
CompositeConcreteDecorator

It expands the composite without changing its
interface, is used to print its attributes, as
what some activities require.

# State 

State; Free; Rented;
Defective; Charging

To monitor the condition of the vehicle, ie the Vehicle class
uses the State object.

# Chain of command

RacunHandler; AccountRecords;
RacunLokacije; RacunOsobe;
RacunRequest; RacunResponse;

To execute account records and invention
the same. It is called via the Facade system
of the invention.

# Model View Controller

Controller; InteractiveView;
ExitView; SharedView; View;

It is used to establish a three-layer structure,
views inherit the View interface appropriately
via the Controller print to the default view.
Introduction to problem, a rough translation.

The company rents different types of electric vehicles (bicycle, scooter, motorcycle, car, etc.). Company for
each type of vehicle has a certain number of copies which makes up the vehicle fleet. Each type of vehicle has its own characteristics:
low battery charging time (0% -100%) in hours, range in km.
The company has several locations where vehicles can be rented and returned. Each location has a limited number
charging points for each type of vehicle as vehicles must be recharged upon return. Every
the location has the initial number of available copies of each type of vehicle. Number of available copies
individual vehicle types cannot have a larger number of charging points for that vehicle type. Every vehicle needs it
is to associate a unique integer identifier.
The company has carried out a reorganization of its business. A new organizational structure has been introduced which
based on organizational units where there is one that is the source (no superior) and she
represents the company. One organizational unit may contain other organizational units as well
locations. One organizational unit can be in only one organizational unit. Every
an organizational unit (other than the source) must be an integral part of an organizational unit. One
the location can only be in one organizational unit. Each location must be an integral part of some
organizational units. All data marked in the files as id (organizational units,
locations, vehicles, etc.) are integers. A sample should be used to record the organizational structure of the company
Composite design. To go through the elements of the organizational structure it is necessary to use your own
Iterator.
The user can rent the selected vehicle type only if there is an available vehicle at the selected location.
From the available vehicles at the selected location, the vehicle that had a smaller number of rents is selected. IN
in the case of the same number of leases for several rental vehicles, the one with a smaller total number of km traveled is selected.
In the case of the same number of kilometers traveled, the final choice is a vehicle with a lower id. The user can only have one
active rental of vehicles of the same type of vehicle. Until one vehicle of a certain type of vehicle is returned by the user it cannot
rent another vehicle of that type of vehicle. The rented vehicle can be returned to the selected location if
there is free space for that type of vehicle on site. A vehicle that has been returned in a defective condition does not
can be further rented. The number of returning the vehicle in a defective condition is recorded to the user. Vehicles need it
implement a sample State design to manage its balances (free, hired, filled,
incorrect). Performing certain activities with the vehicle (available, rental,…) should be transferred
from the vehicle to specific conditions thus eliminating checks on the vehicle itself.

When returning a rental vehicle, its total number of kilometers traveled is taken over and calculated
battery consumption based on the number of km traveled (that rent) and the range of the vehicle type in km. After returning
the vehicle needs to charge its battery. Charging the battery is carried out linearly so that it takes time
vehicle battery charge is calculated based on the current battery status (in%) and charging time
empty batteries. The vehicle cannot be rented if the battery is not full.
The company has introduced a novelty in its business model that concerns persons i.e. users according to whom who
they want to be able to contract with the company so they should not pay the bill immediately after returning the vehicle.
The user can track their unpaid bills as well as paid bills. If the total amount is unpaid
account of the user exceeds the allowed amount of debt (key debt in the configuration file,
described in more detail below) then he can no longer rent the vehicle until he has settled all or part of the debt
debts so that the remaining debt is less than the allowable amount. Initially all users have
balance HRK 0.00, ie they have no debt.
There is a price list for each type of vehicle based on the rental, the number of rental hours and the number traveled
kilometers. When returning the vehicle, the rental cost is calculated (rent, number of started rental hours, number
kilometers traveled). The user is issued an invoice for the rental of the vehicle, and he represents the earnings for the location in
to which the vehicle was rented. Invoices are issued by the central system by assigning an ordinal number to each account.
Invoices are recorded, processed, and searched using a Chain-of-Responsibility design sample. Code
account, the object link to the location (or organizational unit) must not be used, so it is recorded
only the rental and return location id. An object must not be used for a location (or organizational unit)
link to invoices relating to the location of the rental or return of the vehicle.
Each activity (rent, return, check,…) starts from virtual time. Virtual time of one
the activity must necessarily be greater than the virtual time of the previous activity.

The attached file DZ_3_konfiguracija.txt contains data for interactive work or group work
program.
The attached file DZ_3_vozila.txt contains a list of vehicle types and their characteristics.
The attached file DZ_3_lokacije.txt contains a list of locations and their properties.
The attached file DZ_3_lokacije_kapaciteti.txt contains the number of places for individual types of vehicles and the number
available vehicle types by location.
The attached file DZ_3_cjenik.txt contains the rental amount, the amount per hour of rental and per km traveled
by individual type of vehicle.
The attached file DZ_3_osobe.txt contains a list of people with their characteristics.
The attached file DZ_3_aktivnosti.txt contains activities for group mode. Those activities can
can also be used in interactive mode.
The attached file DZ_3_tvrtka.txt contains the organizational structure of the company.
Attached files are just one example with their contents. The teacher will conduct his testing
and on other files and contents. They will be used in homework presentations.
It is suggested that students prepare their own additional files with which to test their programs. It
can be done by adding new records to the attached files, changing the data to the existing ones
records and / or delete individual records.
It is necessary to check the correctness of the data in the files and any record that is not correct is skipped along and
print information about it (more details below).
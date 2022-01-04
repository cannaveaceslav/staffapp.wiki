Backend API has next :
1. email
2. EmployeesService
3. LayoutService
4. ConfirmationTokenService
5. RegistrationService

Backend API has next controllers (endpoints):
1. Home
2. Registration
3. Layout
4. Employees
5. Items
6. Reports

Fronend API has next services:
1. authentication.service
2. auth-guard.service
3. dashboard.service
4. employees.service
5. layout.service

Fronend API has next components:
1. admin
2. employees
3. add-employee
4. footer
5. header
6. home
7. items
8. login
9. logout
10. reports

Integration between BACK and FRONT:
* each controller on backend side returns a custome Reponse entity: 
* Response has inside a generic field 'data' where service put the answer form DB.
 Usually it a singletonMap with key and value;
* Frontend when get a data using HttpClient receive a response which returns and Observable<CustomeResponse>.
* CustomeResponse is an interface which contains field 'data' with different types of arrays of different object:
data:{locations?: Location [], location?: Location,employees?: Employee [], employee?: Employee,items?: Item [], item?: Item}
* Every component.html usnig ngModel or *ngFor can operate with data from that CustomeResponse. 

   
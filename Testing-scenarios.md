### User case 1:
> 1. As a user, I want to have the possibility to register, so then I can have access to the application.
> ### **Acceptance criteria:**
> 1. The user has to fill out all the required fields in the registration form.
> 2. User has to pass validation for first name, last name - minimum 2 symbols. For password minimum 6 symbols.
> 3. The user has to provide a real email address which will be used for receiving email with a confirmation link. 
> 4. The user has to receive an email at an indicated email address with a confirmation link. Link contains a token that expires in 15 minutes after creating (registering). 

***

### User case 2:
> 1. As a user, I want to be able to login and logout using email and password, so then I can use the application.
> ### **Acceptance criteria:**
> 1. The account should be activated (enabled=true).
> 2. After login page user must be redirected to /home page.
> 3. The user has to have an access to all pages from the application.
> 4. The user can logout at any moment from the application.

***


### User case 3:
> 1. As an admin user, I want to be able to drag and drop locations on the layout page, so then I can adjust the layout of the office.
> ### **Acceptance criteria:**
> 1. After navigating to or refreshing the  /layout page all the locations (tables) must be always at the same place.
> 2. Users can click once and drag the location anywhere within the container and then drop it.
> 3. Application has to remember the place where the location was dropped last time.
> 4. Just one click on location should open a popup with location info.
> 5. Only admin users can drag and drop locations. A regular user can only click on the location.

***
### User case 4:
> 1. As an admin user, I want to be able to create new locations or delete old locations, so then I can adjust the office layout.
> ### **Acceptance criteria:**
> 1. Only admin users create or delete locations.
> 2. New location automatically must be available=true and has a green background color.
> 3. It`s not possible to delete a location if there is an attached employee.

***

### User case 5:
> 1. As an admin user, I want to be able to create/delete employees, so that I can reflect the real situation in the company.
> ### **Acceptance criteria:**
> 1. Admin can create new employees only if all required fields are filled out, including location.
> 2. Admin can delete any employee whenever he wanted.
> 3. After deleting the employee, all his items must be attached to the default user "Tamara Adam".
> 4. After deleting the employee his location must become available=true (green).

***


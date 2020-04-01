## Super Administrators
Super Administrators would sit at the top level of a given Action Line installation. They are able to administer any aspect of the system. Think of them as root-level administrators.

* All permissions (*:*)

## Administrators
Administrators would sit at the top level of a given Action Line installation. They are able to administer any aspect of the system but not modify any Super Administrator user.

* Can create/read/update/delete any task (task:*)
* Can assign anyone to any task (assign:*)
* Can create/read/update/delete any user EXCEPT Super Administrators (user:*)
* Can create/read/update/delete any location (location:*)
* Can update their profile

## Coordinators
Co-Ordinators would sit at a location level and would have management capabilities of the location beneath them.

* Can create/read/update/delete any task in their location(s)
* Can assign anyone to any READY task in their location(s)
* Can assign themselves to any READY task in their location(s)
* Can assign anyone as a Coordinator in a child location
* Can create Volunteers within their location
* Can read their location(s)
* Can update their profile

## Volunteers
Volunteers sit at a location level and can perform actions on tasks in their location(s)

* Can read/update any task in their location(s) (task:read, task:update)
* Can assign themselves to any READY task in their location(s) (assign:task)
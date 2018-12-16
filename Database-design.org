Database design

Entities
* Volunteers
* * idVolunteer (PK)
* * [..]

* Volunteers_Interests
* * idVolunteer (FK)
* * idInterest (FK)

 
* Interests (
* * idInteret (PK)
* * [..]

* Activity
* * idActivity (PK)
* * [..]
* * activity_category (FK)
* * activity_subcategory (FK)

* Category
* * idCategory (PK)

* Subcategory
* * idSubcategory (PK)
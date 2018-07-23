* JavaScript modular 

* develop towards abstract not concrete class 

* loosely coupled 

* separation of concerns

* Open for extension, closed for modification

Entity Framework implemented Repository design pattern so **Why we need it ?!** 

entity framework contains 
Dbset represent repository contains add() , remove() ,  where()
DbContext represent as unit of work contains saveChanges()

Repository pattern ::
   * minimize duplicate query logic 
*    provides better separation of concerns
*    decouples from persistence framework 

the entity framework return IQueryable so you need to write query to list it using .toList()

### abstractions::
  Entities , Dtos , ViewModels and interfaces works with it 
persistence ::
   any concert class dependence on any other framework like entity framework 
   applicationDbContext , Migrations  





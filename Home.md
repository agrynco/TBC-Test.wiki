# Person management web application
## System requirement:
Database: Microsoft SQL Server
Technology: ASP.NET MVC
Front end: Bootstrap or Angular materials
DAL: Entity Framework
JS library or frameworks: Jquery or Angular 2-4…
## Functions
Person list (grid) with filter and paging
Create
Edit
Delete with ajax request
Validations
First name required
Last name required
Personal number (digits only, length 11)
Personal number duplicate validation
Birth date (date validation)
Gender (Combobox: Male, Female)
Salary (decimal validation and greater or equals 0)
## Database
Table name: Person.T_Person
Table structure
Id (int identity)
FirstName (nvarchar(25))
LastName (nvarchar(50))
PersonalNumber (nvarchar(11))
Birthdate (date)
Gender (enum)
Salary (money)
## Customization
Primary color to #1a2358;
Danger color to #d91c5c
Page title font size 26px color #d91c5c
Left sidebar width 25%
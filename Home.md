# [Person management web application](http://tbc-test.grynco.com.ua:8085)
# [Web API](http://tbc-test.grynco.com.ua:8085/api/swagger)
_It is possible that the website and web API are not reachable because the host computer is switched off._


## System requirement:
1. Database: Microsoft SQL Server
2. Technology: ASP.NET MVC
3. Front end: Bootstrap or Angular materials
4. DAL: Entity Framework
5. JS library or frameworks: Jquery or Angular 2-4…

## Functions
Person list (grid) with filter and paging
1. Create
2. Edit
3. Delete with ajax request

Validations
1. First name required
2. Last name required
3. Personal number (digits only, length 11)
4. Personal number duplicate validation
5. Birth date (date validation)
6. Gender (Combobox: Male, Female)
7. Salary (decimal validation and greater or equals 0)

## Database
1. Table name: Person.T_Person
2. Table structure
3. Id (int identity)
4. FirstName (nvarchar(25))
5. LastName (nvarchar(50))
6. PersonalNumber (nvarchar(11))
7. Birthdate (date)
8. Gender (enum)
9. Salary (money)

## Customization
1. Primary color to #1a2358;
2. Danger color to #d91c5c
3. Page title font size 26px color #d91c5c
4. Left sidebar width 25%
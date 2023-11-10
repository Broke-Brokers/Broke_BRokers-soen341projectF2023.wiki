[Sprint 4 discussion](https://github.com/Broke-Brokers/Broke_BRokers-soen341projectF2023/wiki/Sprint-4)

## US-1.5 Mortgage Calculator 


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<body link="#0563C1" vlink="#954F72">



Issue #   from your repository. | From top user story | User story/Task title | Story points associated to a   US/task | Due date | Dependencies | Task description | Priority (low, medium, high) | Risk (low, medium, high) | Responsible
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
#254 | US-1 | US- 1.5 Mortgage calculator | 30 | 22/11/2023 |   |   |   |   |  
#263 | US - 1.5 | TASK - 1.5.1 Mockup for Mortgage calculator | 3 | 22/11/2023 |   | As a development team, I want to follow a mockup of the   mortgage calculator so that I can follow the design choices made . | MEDIUM | low | Isabelle
#264 | US - 1.5 | TASK 1.5.2 Property page linked to database | 6 | 22/11/2023 |   | As a development team, I want the property page to be linked   to the database to I can use the information of a specific home in the   mortage calculator | HIGH | medium | Rebecca
#265 | US - 1.5 | TASK - 1.5.3 Add Property tax to property database | 4 | 22/11/2023 |   | As a development team, I want to add a property tax field so   that I can use it in the mortage calculator to calculate monthly payments | HIGH | medium | Isabelle
#266 | US - 1.5 | TASK - 1.5.4 Mortgage calculator fields | 5 | 22/11/2023 |   | As a Homebuyer, I want to fill a form  so that I can see the monthly payments I   would have to make on a property | MEDIUM | medium | Junior
#267 | US - 1.5 | TASK - 1.5.5 Mortgage calculator "Calculate" Button | 5 | 22/11/2023 | 1.5.4 | As a Homebuyer, I want to a button that calculates the monthly   payment base don the information I entenred in the field | HIGH | medium | Dominique
#268 | US - 1.5 | TASK - 1.5.6 Add Mortgage calculator to property page | 3 | 22/11/2023 | 1.5.1,1.5.4,1.5.5 | As a homebuyer, I want to see the mortgage calculator on   properties that are to buy so that I can calculate my monthly payment | MEDIUM | high | Dominique
#269 | US - 1.5 | TASK - 1.5.7  Snapshot   test done for the mortgage calculator component | 4 | 22/11/2023 | 1.5.6 | As a development team I want to make a snapshot of the new   component so that I can perform pre commit unit tests against that snapshot | LOW | low | Dominique



</body>

</html>

## US-1.6 Distance to Interest Calculator

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">



<body link="#0563C1" vlink="#954F72">



#254 | US-1 | US- 1.5 Mortgage calculator | 30 | 22/11/2023 |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
#16 | US-1 | US 1.6 Distance to Interest calculator | 51 |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
#270 | US - 1.6 | TASK - 1.6.1 Mockup for distance to interest calculator | 3 | 22/11/2023 |   | As a development team, I want to follow a mockup of the   distance to interest calculator sectionsso that I can follow the design   choices made . | MEDIUM | low | Isabelle |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
#271 | US - 1.6 | TASK - 1.6.2 Interest database created with   interestName,HomebuyerID, Latitude and Longitude fields | 4 | 22/11/2023 |   | As a development team, I want the five interest fields added   to the interest database so that I can use them in the distance to interest   calculator | HIGH | medium | Isabelle |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
#274 | US - 1.6 | TASK - 1.6.3 My interest section in Homebuyer profile page | 8 | 22/11/2023 | 1.6.2,1.6.1 | As a homebuyer I want to have a "my interest"   section in my profile so that I can add my five location of interest | HIGH | medium | Taylor |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
#293 |   | TASK - 1.6.4 My interest table | 6 | 22/11/2023 | 1.6.3 | As   a homebuyer I want to see a table displaying my 5 interests so that I can   make sure these are the interests I want the distance to interest calculator   to use. | Taylor |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
#294 |   | TASK  - 1.6.5   ChangeAdressToLatLong function | 10 | 22/11/2023 |   | As   a development team I want a function that takes the input address and changes   it to a set of latidude and longitude so that I can store them as such in the   interest database. | Dominique |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
#272 | US - 1.6 | TASK - 1.6.6 FORM to change my interests in profile page | 6 | 22/11/2023 | 1.6.3 | As a homebuyer, I want to be able to change or add my five   location of interest so that they can be used in the distance to interest   calculator on the property page | MEDIUM | high | Rebecca |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
#273 | US - 1.6 | TASK - 1.6.7 Distance to my interest section on property page | 10 | 22/11/2023 | 1.6.1,1.6.2,1.6.4 | As a homebuyer I want to have a Distance to my interest   seciton on the perpety page So that I can see the distance there is between   my interests and the property i'm viewing | HIGH | medium | Taylor & Junior |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
#275 | US - 1.6 | TASK - 1.6.8 Snapshot tests done for profile page interest   section | 2 | 22/11/2023 | 1.6.5 | As a development team I want to make a snapshot of the new   component so that I can perform pre commit unit tests against that snapshot | LOW | low | Dominique |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
#276 | US - 1.6 | TASK - 1.6.9 Snapshot tests done for property page distance to   interest section | 2 | 22/11/2023 | 1.6.6 | As a development team I want to make a snapshot of the new   component so that I can perform pre commit unit tests against that snapshot | LOW | low | Dominique |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  



</body>

</html>


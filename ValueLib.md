# ValueLib
The ValueLib is the part of the module that assigns custom Ids to userdatas and also does assorted value manipulation.
## Index
The Index is a table of Ids, a Id is assigned to every userdata existing and created, it is used as a way to keep track of individual same-name userdatas that would have been impossible to tell apart any other way.
* ### ValueLib:GetUserDataId(obj)
  Returns the number Id of the chosen userdata.
* ### ValueLib:GetIndex(...)
  Returns the Index table.
* ### ValueLib:GetUserDataFromId(Num)
  Returns the userdata from the chosen number Id.
## Value Manipulation
Different assorted value manipulation tools.
* ### ValueLib:CreateFilteredTableClone(table, func)
  Creates and returns a clone of the chosen table, with values chosen by the function, if the function returns 
  something that isn't  nil or false it copies the value over to the table clone.
* ### ValueLib.TableContains(table, func)
  Returns the first position in the array that gets the function to produce something that is not false or nil.

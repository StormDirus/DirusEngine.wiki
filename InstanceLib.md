The InstanceLib is the part of the module that supports instance related functions

# Obj sorting and discovery functions
Functions related with sorting and/or finding a instance.
* ### InstanceLib:GetAncestors(obj)
  Returns the obj's ancestry line in table format.
* ### InstanceLib:GetChildrenWithFunc(obj,func)
  Returns a table with all the children of the obj, that caused the function to return true.
* ### InstanceLib:GetDescendantsWithFunc(obj,func)
  Returns a table with all the descendants of the obj, that caused the function to return true.
* ### InstanceLib:GetAncestorsWithFunc(obj,func)
  Returns a table with all the ancestors of the obj, that caused the function to return true.
* ### InstanceLib:GetPartsInRegion3WithFunc(reg3,func)
  Returns a table with all the parts in the region3, that caused the function to return true.
* ### InstanceLib:GetInstancesWithFunc(func)
  Returns a table with all the instances in the game, that caused the function to return true.
* ### InstanceLib:FindFirstChildWithFunc(obj,func)
  Returns the first obj within all the children of the obj, that caused the function to return true.
* ### InstanceLib:FindFirstDescendantWithFunc(obj,func)
  Returns the first obj within all the descendants of the obj, that caused the function to return true.
* ### InstanceLib:FindFirstAncestorWithFunc(obj,func)
  Returns the first obj within all the ancestors of the obj, that caused the function to return true.
* ### InstanceLib:FindFirstPartInRegion3WithFunc(reg3,func)
  Returns the first obj within all the parts in the region3, that caused the function to return true.
* ### InstanceLib:WaitForChildWithFunc(obj,func,num)
  Yields until a instance that causes the function to return true is found in the obj's children, then returns that very instance. [num] is a optional yield time limit. 
* ### InstanceLib:WaitForDescendantWithFunc(obj,func,num)
  Yields until a instance that causes the function to return true is found in the obj's descendants, then returns that very instance. [num] is a optional yield time limit. 
* ### InstanceLib:WaitForAncestorWithFunc(obj,func,num)
  Yields until a instance that causes the function to return true is found in the obj's ancestors, then returns that very instance. [num] is a optional yield time limit. 
* ### InstanceLib:WaitForPartInRegion3WithFunc(reg3,func,num)
  Yields until a instance that causes the function to return true is found in the region3, then returns that very instance. [num] is a optional yield time limit. 

# Creation Functions
Functions related with creating something.
* ### InstanceLib.Create(objclass,parent,param)
  Creates a new instance with [objclass] and [parent], then it edits values defined by the [param] dictionary. If [param].CanCollide = true then returned obj.CanCollide = true, and so on.
* ### InstanceLib:MakeRegion3FromObj(obj)
  Returns a region3 made from the cframe and size of the obj.
* ### InstanceLib:MakeRegion3(cframe,size)
  Returns a region3 made from the [cframe] and [size].
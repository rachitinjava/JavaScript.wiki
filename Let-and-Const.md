Let and Const are in their temporal dead zone for the time being.

unlike var the let and const are stored in a seperate memory space. it is also hoisted with value undefined but this separate memory space is not accesible this let and const unless it is assigned a value.

temporal dead zone is the time when this let was hoisted and it is assigned a value.

whenever we try to access the variable in the temporal dead zone we get the reference error.

if we try to access using the window object like window.b it will give undefined because it is not the part of global memory space and it is stored in the separate memory space.

we cannot declare let multiple times but we can declare var.

we can assign the value of let later.

we cannot assign the value of const later. we have to assign at the time of declaration.

keep all the declarations at the top.
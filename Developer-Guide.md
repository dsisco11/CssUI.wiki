If you are reading this page; Thank you for any contribution to this project. it is quite ambitious.   
On this page you will find information & standard practices regarding the development of CssUI.  
As with any large or collaborative project it is very important that all contributions are consistent in things like class/variable naming, namespace placement, among other things.   


## Table of Contents
 - Namespaces






## Namespaces   
*Namespaces and what should go in them.*
   
### CssUI   
This is the root namespace of this project and as such it should contain **only** the things that end users will commonly need to interact with.   
   
   
### CssUI.CSS   
Here we place any kind of class or structure defined or derives from the official [CSS specification documents](https://www.w3.org/Style/CSS/specs.en.html).   
Examples:   
`ICSSRule` goes here because it was explicitly defined in the [specifications]().   
`CssRule` goes here because it's the implementation of an object defined in the specifications.   
`CssInput` goes here because it's the implementation of a process describes in the [specifications]().   
   
   
### CssUI.Internal
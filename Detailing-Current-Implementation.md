##Detailing Current Implementation

Here I will discuss how the library is implemented in detail. 

As I might have mentioned before this library depends heavy on .NET's reflection. With reflection you are given the ability to access attributes and values within child classes (for this instance, classes that will extend _DatabaseEntity_), indirectly, of-course. And without the support for Reflection or Run-time Information, this would not have been possible (However I have plans for implementing this on C++ with the help of macros). 

So, getting to the point, in summary, 
TODO give more details and show examples

**toString**
* test if the toString method is implemented
* integrity check to see if all properties which have not be excluded are contained in the toString result
* null check to see if all properties which have not be excluded are handled in a null-safe way
* format check to see if the toString result is matching a given pattern

**equals**
* test if the equals method is implemented
* integrity check to see if all properties which have not be excluded are contained in the equals result
* null check to see if all properties which have not be excluded are handled in a null-safe way
 * this check is symmetric, which means it will check if the null-safety counts for this and the given objects properties
* check if the object of the class under test:
 * is not equal to `null`
 * is equal to it self
 * is symmetric to it self for every changed property
* check if property exclude is necessary (property is excluded, but actually handled in the equals method)

**hashCode**
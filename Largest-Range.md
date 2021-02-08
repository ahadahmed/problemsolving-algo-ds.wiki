### Find the largest range in an array. 

  Write a function that takes in an array of integers and returns an array of
  length 2 representing the largest range of integers contained in that array.

  The first number in the output array should be the first number in the range,
  while the second number should be the last number in the range. 
A range of numbers is defined as a set of numbers that come right after each other in the set of real integers. 
For instance, the output array
`{2, 6}` 
represents the range `{2, 3, 4, 5, 6}` 
which is a range of length `5`. Note that numbers don't need to be sorted or adjacent in the input array in order to form a range.
 
###  Sample Input
`array = {1, 11, 3, 0, 15, 5, 2, 4, 10, 7, 12, 6}`
###  Sample Output
`array = {0, 7}`

### Solution
[LargestRange.java](../../blob/master/src/test/java/com/maico/arrays/LargestRangeTest.java../../blob/master/src/main/java/com/maico/arrays/LargestRange.java)

### Test Cases
[Test File](../../blob/master/src/test/java/com/maico/arrays/LargestRangeTest.java)

### Find the largest range in an array. 
<p>
  Write a function that takes in an array of integers and returns an array of
  length 2 representing the largest range of integers contained in that array.
</p>
<p>
  The first number in the output array should be the first number in the range,
  while the second number should be the last number in the range. 
</p>
<p>
A range of numbers is defined as a set of numbers that come right after each other in the set of real integers. 
</p>
<p>
For instance, the output array
<pre>{2, 6} represents the range {2, 3, 4, 5, 6} </pre>
</p>
<p>
which is a range of length 5. Note that numbers don't need to be sorted or adjacent in the input array in order to form a range.
</p>
 
  <h3>Sample Input</h3>
  <pre>
      array = {1, 11, 3, 0, 15, 5, 2, 4, 10, 7, 12, 6}
  </pre>
  <h3>Sample Output</h3>
  <pre>
      array = {0, 7}
  </pre>
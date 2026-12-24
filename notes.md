# Lab 9 notes

## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array? 
It leaves a gap in the keys (for example 0 and 2 after removing index 1) without renumbering.
2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list? 
array_filter preserves the original array keys of matching items; wrap the result in array_values() to reindex starting at 0.
3. What is the PHP equivalent of JavaScript's map, filter and reduce? 
array_map(), array_filter(), and array_reduce().
4. What does usort need as its second argument, and what does <=> return? 
A comparison callback function; the spaceship operator <=> returns -1 when left < right, 0 when equal, and 1 when left > right.
5. Why is an array of records the same shape as JSON?
 A JSON array of objects maps directly to an indexed PHP array of associative arrays when decoded with json_decode($json, true).

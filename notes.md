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


## Task 2: storage
1. What does LOCK_EX do and why does a web application need it? 
It acquires an exclusive file lock while writing so concurrent requests wait instead of writing at the same time.
2. What does loadEvents return when the file is damaged? Why not let the error show? 
It catches JsonException and returns an empty array [], preventing crashes and avoiding exposing internal file paths or stack traces.
3. Why is the data folder blocked with .htaccess? 
So visitors cannot directly download data/events.json over HTTP while PHP can still read it from disk.
4. What did the test page print for each row? 
Events before: 6, Next id: 7, Saved with a temporary event: yes, Events while the temporary one exists: 7, findEvent(7) found it: yes, Restored the original list: yes, Events after restoring: 6.
5. What would happen to the data if two visitors saved at the same instant without a lock? 
Their writes could interleave or overwrite each other, corrupting the JSON file or losing one visitor's changes.

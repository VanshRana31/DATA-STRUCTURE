create an Abstract Data Type (ADT) called Weather Record that stores temperature data for different cities across different years. The natural choice is a 2D array:
Rows → represent years.
Columns → represent cities.
//defined a WeatherRecord class with attributes like:
years → list or number of years.
cities → list or number of cities.
data → 2D array storing temperatures.
Methods include:
insert(year, city, temp) → add a record.
retrieve(year, city) → fetch a temperature.
delete(year, city) → reset/remove a record.
✅ Explanation: Your code correctly models the ADT as a class with a 2D array for storage. Each (year, city) pair corresponds to a data[row][col] element.

//Develop row-major and column-major access methods and compare their efficiency.
Meaning:
Row-major order: Traverse rows first, then columns.
Column-major order: Traverse columns first, then rows.
Efficiency differs depending on memory locality. In Python (row-major), accessing row-by-row is faster because elements are stored sequentially.
✅ Explanation:
Row-major → efficient in Python (cache-friendly).
Column-major → slower because elements are scattered in memory.

//Implement a mechanism to handle sparse data (e.g., sentinel values or sparse matrix).
Meaning:
Not every (year, city) may have a temperature record. Instead of wasting memory with None, use a sparse representation.
🔹code:
You probably used sentinel values (e.g., -999 or None) to mark missing data.
Alternatively, you may have used a dictionary {(year, city): temp} to save space.
✅ Explanation:
This avoids storing unnecessary 0 or None values in the whole 2D array. It makes the code space-efficient for large but mostly empty datasets.

//Analyze and document the time and space complexity for key operations (insert, delete, retrieve).
🔹 Meaning:
You must analyze how efficient your ADT operations are.
🔹code:
For a 2D array:
insert(year, city, temp) → O(1) (direct index update).
retrieve(year, city) → O(1) (direct index lookup).
delete(year, city) → O(1) (set sentinel value).
For a sparse dictionary:
Insert, retrieve, delete → O(1) average, but may degrade to O(n) in worst case (hash collisions).
✅ Explanation:
Your analysis of time/space is correct:
Array → uses more space but guarantees O(1).
Sparse → saves space but has slight overhead.




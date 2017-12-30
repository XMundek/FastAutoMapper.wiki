FastAutomapper is tool that can be used to transform data structures. Mappings beetween types are created automatically on the fly and cached in memory. Inside I'm using dynamically generated mapping functions (in IL by ILGenerator), that read and write directly to all fields. No call by reflection, no expression trees, no boxing, no unboxing.
Supported mapping types:
-one to one (if source and destination type is the same)
-simple to simple (like int to long, string to double etc)
-all types to string
-class to class (with recurrence)
-class to struct (with recurrence)
-struct to class (with recurrence)
-struct to struct (with recurrence)
-array to array (with recurrence)
-array to list (with recurrence)
-list to array (with recurrence)
-list to list (with recurrence)
-dictionary to dictionary (with recurrence)
-enum to enum
-nullable to simple and enum
-simple and enum to nullable
-custom defined by user (with recurrence)

***


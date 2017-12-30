FastAutomapper is tool that can be used to transform data structures. Mappings beetween types are created automatically on the fly and cached in memory. Inside I'm using dynamically generated mapping functions (in IL by ILGenerator), that read and write directly to all fields. No call by reflection, no expression trees, no boxing, no unboxing.
Supported mapping types:
-one to one (if source and destination type is the same)
-class to class
-class to struct
-struct to class
-struct to struct
-array to array
-array to list
-list to array
-
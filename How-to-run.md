# UAT Automation RulesEngine

How to:

1. Clone git repo (referenced above)
2. Open main.py
    1. Check Configuration
        1. ship_id
        2. feature_name
        3. sample_size
3. open terminal and run the following code to start the script
    
    ```html
    python main.py
    ```
    
4. Script takes just a couple seconds to grab data from features API and pulls local
5. Sample output:
    
    ```html
    -------------------- Features Ruleset Engine--------------------
     
          Configuration: 
           |->Ship ID: 61
           |->Sample Size: 30
           |->Target Feature: SFOC
    
    Beginning Analysis...
    Requesting features data from QA env....
         |-> Importing data from features API...
       |-> Creating App Client...
         |-> SUCCESS!
       |-> Requesting features data...
         |-> SUCCESS!
       |-> Features data capture Successful!
    Data Import Complete!
    
    Identifying straight-line (stl) segments of the data (constant speed for configured time)
         |-> Importing feature data to STL module...
         |-> Import Successful!
         |-> Complete... returning results
    Segments Identified Successfully!
    
    Running Rule 1 over STL segments
         |-> SFOC Rule 1 check
              |-> Analyzing Segment  93  ->  186  
              | Min =  48.523629009336496 , Max =  309.2866410045437 |
         |-> SFOC Rule 1 check COMPLETE
         |-> Returning Results...
    Compiling Results...
    
    Running Rule 2 over STL segments
    Compiling Results...
    
    -----------RESULTS-----------
    [['Segment ID' 'start_pt' 'end_pt' 'Result' 'Reason']
     ['1' '93' '186' 'FAIL' 'Reason, SFOC < Min']]
    
    -------------------- Goodbye --------------------
    ```
    



# Output File
Results file now outputs in folder where script is executed.  
Name format goes as follows:
`<Feature Name>_<Ship ID> <Date>_<Time>.csv`



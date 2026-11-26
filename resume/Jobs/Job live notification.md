job live 
- trigger the task when job made live 
- task 
	- task finds the seekers
	- it send to moegage 


One document per seeker



✅ Role matching (exact + similar)
   - is_primary_job_role
   - is_similar_job_role
   
✅ Location matching (district/state)
   - district filter
   
✅ Education matching
   - is_qualification
   
✅ Experience matching
   - experience_weight in scoring
   
Gender matching
   
Activity filter
	- last active filter


              Build ES Query
                       ↓
                Elasticsearch
                       ↓
             Matching seekers
                       ↓
                   Backend

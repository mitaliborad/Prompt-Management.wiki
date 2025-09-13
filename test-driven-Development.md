**i am working on automation tool, and it has multiple features which   
  are described in @CLAUDE.md , and also i want to improve some
  changes, so i had given first prompt @first_idea_prompt.md to the ai  
  analytics from second chat in the claude code. and after that it      
  has provided me @SIMPLE_IMPLEMENTATION_PLAN.md -
  @ENHANCEMENT_PLAN.md - @REALISTIC_IMPLEMENTATION_PLAN.md  plan files  
  with improvements. so basically you have to read and analyze
  complete prompt and implementation plans and And you have to take     
  whatever you want and create a new file in, now i want to make a new  
  file which one include only following details:

  - current system Analysis
  - Summary for technical - nontechnical person about this plan
  - Diffrent Phases with main bullet points (main steps) with summary   
  of that task.
  - keep it simple, do not write any code or anything about that step,  
  only write bullet points. and also keep it short and in the summary   
  keep the short summary.
  - i have a complete structure system so do not do anything outside    
  my prompt, i want only phases summary with bullet point.
  Got it!!







**great. now we will create a phase 1 file and break down phase in to   
  small steps. so create a md file for first phase:
  - current system analyze for this phase only.
  - break down this phase into small steps.
  - Summary for technical - nontechnical person about this phase plan.  
  - Different steps with main bullet points (main tasks) with summary    
  of this phase.
  - keep it simple, do not write any code or anything about that step,  
  only write bullet points. and also keep it short and in the
  summary   keep the short summary.
  - i have a complete structure system so do not do anything outside    
  my prompt, i want only steps summary with bullet point for this       
  phase.
  - also in the bottom of the file write remaining phases summary       
  only.
  Got it!





**For ### Step 1: Create CSV Database Structure
- so now we will perform test driven Development based implementation, so we will break down this particular step into tasks.
- now we will create a new md file which will specifically break down this step into sub-tasks. so after that in implementation we will easily perform tasks. so break down this step into tasks using following instructions :
  -  current system analyze for this step only.
  - Summary for technical - non technical person about this step .  
  - break down this step into small tasks, and also keep remember following instruction during particular task :
  - most important write every bullet points with code for this task.
  - for this task what we currently have, like what is current code in the project. 
  - what are the changes required, like write the changes required summary with proof of code, like this code will be added.
  - after that check dependencies of current changes , like what are other functions from the complete project dependent on this old function and new changes, after we will change if any function will break or not, so you have to check complete dependencies. and also if there is any functions are dependent on this function/changes, than what is soultion and how you will solve , so describe that soultion also .
  - also we will check break ruisk, after the code will change, any function or code from the project will break after this chnages. and ifg yes than find and describe solution also.
  - you will have to write correct current situation according to the current project and also write a changes required
with proof of code and also make cure that changes will work 100% correct and that the code will 100% correct and
working code according to this task, do not make any hallucination , just be 100% real & confident, and give your 100%
for this task.
  - make it simple, do not make it so complicate and also write complete code with every tasks and also make sure that write the particular reason of adding that code and also write the code when you are 100% confident and also do not make any hallucination.        
  - do not write any extra code or instructuion or information and also do not over engineering this task and also keep remember do only that i have asked to do, no extra word should use in this file.
  - also in the bottom of the file write remaining steps summary only.
  - so, create a detailed information prompt instruction for every tasks in the particular phase files, so i will give one step at a time for changes.
- for your information i can tell you that we will do tdd based implementation like first of all it will make test file and will test according to the first task and after that will make implementation according to test file and after that it will test and when it will complete , than our task will completly working.







now we will take one-by-one Task from the step-1 file and we will     

    perform test driven Development one-by-one as i will give you one   
  by
    one test prompt and also keep remember so not perform anything      
  else
    outside to our prompt, so do only whcih i told you to do. okay!!    


    here is task :

    ### Task 1.1: Design CSV Database Structure

    **Current Situation:**
    ```python
    # No CSV structure exists - all data is hard-coded
    ```

    **Changes Required:**
    Create CSV file with product, keywords, and search terms
  structure.

    **Code to Add:**
    ```python
    # New file: products_database.csv
    product,keywords,search_terms,description,link
    "SEO Tools","seo,tools,optimization,rankings","seo
    tools,optimization tools","Advanced SEO optimization
    tools","https://example.com/seo-tools"
    "Web Design","web design,website,development,ui","web design        
    services,website development","Professional web design
    services","https://example.com/web-design"
    "Content Marketing","content,marketing,writing,articles","content   

    marketing services,article writing","Expert content marketing       
    solutions","https://example.com/content-marketing"
    ```

    **Dependencies Check:**
    - No existing code depends on this structure (new feature)
    - Safe to add without breaking changes

    **Break Risk:**
    - No break risk - this is a new file

  - and here is tdd first step that you will have to perform :

  ### Phase 1: RED - Write Failing Tests

  #### Step 1: Define Requirements
  **Human Action**: Clearly articulate what the code should do
  ```
  "I need a function that validates email addresses according to RFC    
  5322 standards.
  It should return true for valid emails and false for invalid ones."   
  ``` 
  






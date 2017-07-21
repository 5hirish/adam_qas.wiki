# Adam QAS
Welcome to the Adam QAS (Question Answering System) Wiki!

Currently, the project is modelled in a very linear fashion. The QA pipeline has a very sequential mannered execution where the result from each step is being fed to the next phase.

* Project Directory Structure
    
      -> src [Python Source Code]
        |
         -> corpus [All the datasets]

* `qa_init.py` = This is basically the entry point for the QA system. 
The important thing to note here is that the language model is loaded once per execution to reduce the execution time for the project.
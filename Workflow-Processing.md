The workflow processing begins with the /jbapi/workflowsubmit API.  The client passes the region sequence to this API and this immediately launches a galaxy-workflow-watch kue job.

During the entire operation, a Kue job will contain the results of each stage (job type: galaxy-workflow-watch), in addition to the Galaxy JBlast History.

### Operational sequence:

(index.js - the main hook code)

1. the sequence is saved as a fasta file in the /jblastdata directory of volvox.

2. the file is imported to Galaxy into the JBlast History.

3. the client-specified workflow is "launched", given the imported file.  Galaxy begins processing the workflow.  (Get a cup of coffee.  This could take a while.)

4. the server now falls into a workflow monitor `monitorWorkflow()`, where it periodically polls the workflow's history entries.  The sample workflows contains 4-5 steps but there can handle any number of steps.  The workflow monitor watches until all steps have been complete with an "ok" galaxy status, being generally agnostic to what each tool is doing.  However, if any of the steps fail, the workflow job will be considered failed.

I make a presumption, here, that all tool steps must complete successfully, but it's conceivable that in complex workflows, not all steps would necessarily be successful and indeed some steps may follow conditional paths.  I don't have any handling for this.

(postAction.js)

5. Upon completion of the workflow, the postAction.js is called to process completion.  This was broken into a separate code file as a model for potentially differing termination processing.  This could be a configurable action.  However, the follow steps are specific to JBlast.

6. Our JBlast workflow has, designed in it, specific labels in the steps for the two result files.  We now look through the result to identify those files (a GFF3 file and an JSON file) and export those file into the /jblastdata directory.

7. (needs work) Process results files to adjust for sequence offsets.  (the offset is determined from the data received in the workflow submit REST call, which contains that content of the selected region in fasta format)

8. We now insert the resultant track into trackList.json.  The resultant track is built from a template jblastdata/inMemTemplate.json so that the inserted track can be customized.

9. Broadcast new track to listening clients.  The new track will appear under the "JBlast Results" category of the JBrowse clients hierarchical track selector.  Again, the inMemTemplact.json is used for this broadcast message.

### Notes

* Theoretically, with this framework model, we can generally handle concurrent workflow execution.

* I've also implemented a simulation workflow.  This workflow replaces the Blastn tool with a simulation tool that produces a pre-spun blastxml to make testing quicker and much much easier.

### Wishlist

* In the current implementation, the Galaxy instance should be on the same server as JBrowse Server.  I believe this is currently only limited by the file import operation. File import operation should implement upload to completely support remote galaxy sessions.  Needs more research.

* Need to extend framework to support multiple JBrowse datasets.  The clients need to send a dataset token in their server requests, to indicate which dataset the request is intended for. 

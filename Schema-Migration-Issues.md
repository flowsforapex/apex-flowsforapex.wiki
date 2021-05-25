This pages tracks the schema changes made from v5.0.1 (the first version for which we provided upwards migration scripts) to the current release.

##v5.0.2

##v5.1.0

##v5.1.1

##v5.1.2
-no schema changes

##v21.1.0

### feature variable-expressions
- adds table flow_expressions
### feature transaction-security
- Table flow_subflows.  
-- Adds column sbfl_dgrm_id number not null.
-- Adds constraint sbfl_dgrm_id references flow_diagrams.dgrm_id
-- migration - copy dgrm_id from flow_processes.prcs_dgrm_id to all subflows in that process sbfl_dgrm_id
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
-- data migration - copy dgrm_id from flow_processes.prcs_dgrm_id to all flow_subflows rows in that process sbfl_dgrm_id
### feature audit and monitoring
- add table flow_flow_event_log
- add table flow_instance_event_log
- add table flow_subflow_event_log
- add table flow_variable_event_log
- Table flow_subflows
* > Add column sbfl_became_current   TIMESTAMP WITH TIME ZONE 
* > data migration: no need to add / modify data on upgrade
* > Add column sbfl_work_started     TIMESTAMP WITH TIME ZONE
* > data migration: no need to add / modify data on upgrade
* add table flow_configuration
* > add V21.1 Config parameters
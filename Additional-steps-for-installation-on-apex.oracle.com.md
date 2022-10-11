# Authentication
* update the authentication scheme type to "No Authentication"
* set username to APEX_PUBLIC_USER

![image](https://user-images.githubusercontent.com/42840524/195037588-7d0477bc-e1fe-49dc-90c4-0e97e45d75fd.png)

# Authorization schemes
## P2_TUTORIALS_LOCKDOWN
Create an authorization scheme with the following properties
- name: P2_TUTORIALS_LOCKDOWN
- Scheme Type: PL/SQL Function Returning Boolean
- PL/SQL Function Body:
```sql
declare
  l_auth boolean := true;
  l_ids apex_t_varchar2 := apex_string.split(:p2_dgrm_id, ':');
begin
  for i in 1..l_ids.count()
  loop
    if (l_ids(i) < 0) then
      l_auth := false;
      exit;
    end if;
  end loop;
  return l_auth;
end;
```
- Evaluation Point: Once per page View

## P7_TUTORIALS_LOCKDOWN
Create an authorization scheme with the following properties
- name: P7_TUTORIALS_LOCKDOWN
- Scheme Type: PL/SQL Function Returning Boolean
- PL/SQL Function Body:
```sql
return ( :p7_dgrm_id > 0 or :p7_dgrm_id is null );
```
- Evaluation Point: Once per page View

# Application Processes
Update the AJAX_HANDLER process Authorization Scheme to "-No Authorization Required-"

# Application Computations
Update the execution point of APP_NAME_TITLE to "On New Instance (new session)"

# Page 2
Apply the authorization scheme P2_TUTORIAL_LOCKDOWN to the "Add new version" process 

# Page 7

- Apply the authorization scheme P7_TUTORIAL_LOCKDOWN to the following buttons: ARCHIVE, MODIFY_DIAGRAM, SAVE, CREATE, ACTION_MENU, DEPRECATE, NEW_VERSION and RELEASE
- Add a read only condition to the whole page:
   - Type: Expression
   - Language: PL/SQL
   - PL/SQL Expression: not apex_authorization.is_authorized( p_authorization_name => 'P7_TUTORIALS_LOCKDOWN' )

# Restrict PL/SQL execution to only preinstalled diagrams (Package flow_plsql_runner_pkg)
  ```sql
  procedure execute_plsql
  (
    p_plsql_code in clob
  )
  as
    l_dgrm_id flow_diagrams.dgrm_id%type;
  begin
    apex_debug.enter 
    ('execute_plsql'
    , 'p_plsql_code', dbms_lob.substr(p_plsql_code, 2000, 1)
    );
    -- Always wrap code into begin..end
    -- Developers are allowed to omit those if no declaration section needed

    select prcs_dgrm_id
      into l_dgrm_id
      from flow_processes
     where prcs_id = flow_globals.process_id
    ;

    -- Only allow PLSQL runner for our own demo
    -- All other diagrams will have this disabled
    if l_dgrm_id < 0 then
      execute immediate
        'begin' || apex_application.lf ||
        p_plsql_code || apex_application.lf ||
        'end;'
      ;
    else
      null;
    end if;
  end execute_plsql;
```
* remove the mail send 

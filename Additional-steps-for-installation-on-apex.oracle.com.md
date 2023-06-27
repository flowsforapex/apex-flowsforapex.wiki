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
# Delete the instances (demo app)
Run this command: `delete from flow_processes;`

# Lock the models
Run the following script
```sql
declare
  l_new_id flow_diagrams.dgrm_id%type;
begin

  for rec in ( 
      select dgrm_id 
      from flow_diagrams 
      where (
          dgrm_category = 'Tutorials' 
          or dgrm_name in ('Expense Claims', 'Bank Transaction')
      )
      and dgrm_id > 0
      for update 
  ) loop
    l_new_id := rec.dgrm_id * -1;
    delete
      from flow_connections
     where conn_dgrm_id = rec.dgrm_id
    ;
    
    delete
      from flow_objects
     where objt_dgrm_id = rec.dgrm_id
    ;
    
    update flow_diagrams
       set dgrm_id = l_new_id
         , dgrm_status = 'released'
     where dgrm_id = rec.dgrm_id
    ;
    
    flow_bpmn_parser_pkg.parse
    (
      pi_dgrm_id => l_new_id
    );
  end loop;
  commit;

end;
/
```

# Re-create the instances
```sql
declare

  l_expe_id        expe_expenses.expe_id%type;
  l_prcs_id        number;
  l_sbfl_id        number;
  l_sbfl_step_key  varchar2(20 char);
  l_counter        integer;
  l_amount         number;

begin
  for l_counter in 1 .. 10
  loop
    l_amount:= trunc(dbms_random.value(10,200));
    
    insert into expe_expenses
    ( expe_invoice_dd
    , expe_amount
    , expe_purpose
    , expe_justification
    , expe_status
    ) 
    values
    ( sysdate
    , l_amount
    , case round(dbms_random.value(1,4)) 
      when 1 then 'gasoline' 
      when 2 then 'park ticket' 
      when 3 then 'hotel' 
      when 4 then 'lunch' 
      end
    , 'Company ABC'
    , 'submitted'
    )
    returning expe_id into l_expe_id
    ;

    l_prcs_id:=
      flow_api_pkg.flow_create
      ( pi_dgrm_name => 'Expense Claims'
      , pi_prcs_name => 'Expense Claim ' || l_counter
      );

    flow_api_pkg.flow_start
    ( p_process_id => l_prcs_id
    );

    flow_process_vars.set_var
    ( pi_prcs_id   => l_prcs_id
    , pi_var_name  => 'BUSINESS_REF'
    , pi_vc2_value => l_expe_id 
    );
    
    flow_process_vars.set_var
    ( pi_prcs_id   => l_prcs_id
    , pi_var_name  => 'APPLICATION_ID'
    , pi_vc2_value => apex_application.g_flow_id
    );
    

  end loop;
end;
/
```

* remove the mail send 

# Update the JS file

Add this code to disable new version for locked diagrams in row action menu
```
$( "#row_actions_menu" ).on( "menubeforeopen", function ( event, ui ) {
        var menuItems = ui.menu.items;
        var rowBtn = apex.jQuery( "#parsed_drgm td button.is-active" );
        var dgrmId = rowBtn.data( "dgrm" );
        var menuItems = ui.menu.items;
        
        menuItems = menuItems.map( function ( item ) {
          if ( item.action === "new-flow-version" ) {
            item.disabled = (dgrmId > 1) ? false : true;
          }
          return item;
        } );
        
    });
```

Add this code to disable new version for locked diagrams in header row action
```
var dgrmId = this.value;
if (dgrmId < 1) {
  menuItems = menuItems.map( function ( item ) {
  if (
     item.action === "bulk-new-flow-version"
  ) {
     item.disabled = true;
  }
  return item;
  } );
  return false;
}
```
* remove the PL/SQL runner to not allow execution of PL/SQL scripts
* remove the mail send 
* Restrict the models operation access by using specific IDs
* Restrict the instances access by using specific IDs
* Restrict PL/SQL execution to only preinstalled diagrams (Package flow_plsql_runner_pkg)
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

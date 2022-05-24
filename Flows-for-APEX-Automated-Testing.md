## Intro to the Testing Wiki

Better late than never, we are starting to use to use automated testing tools to boost project quality and reliability.  Theses Wiki pages are designed for developers and testers to develop our testing plans, document test requirements, and share best practices as we develop tests and a test environment for Flows for APEX.

## Initial Focus

Our initial focus is to ensure that business models execute correctly.  We want to ensure that as we develop the Flows for APEX runtime engine, our BPMN models execute correctly.  As the engine becomes moe complex and able to process more complex model scenarios, that these scenarios are tested adequately and that they are retested thoroughly so that we don't get regression errors.

## Initial Tools and Environment

Initial focus is to use utPLSQL to develop functional testing of the Flows for APEX engine.

## Volunteers Needed

We would love to develop more and better tests so that the Flows for APEX engine becomes better tested and more enterprise-quality.   The existing development team can't do all of this itself, and we'd love volunteers who want to contribute to the Flows for APEX project to help by developing part of our test environment.   It's a great way to get to learn Flows for APEX in detail, while helping to make Flows for APEX an even better solution.

If you are interested to contribute, please contact Niels, Richard, or Louis.

## Testing Wiki Structure (all under development right now!)

### Overall Test Plan
### Structure of Tests
### How to Write Tests for FLOWS for APEX

As we learn more about how we can use utPLSQL to test the process engine, here are a few thoughts on good practice and how to write test suites for the Flows for APEX engine in utPLSQL.

#### Test Suite Structure

* Create a Test Suite for a group of several related features, e.g., Call activities Basics, Variable Expressions.
* Start by creating a model or group of models that set up your test
* Start your test suite with a `--%beforeall` section and a `set_up_suite` procedure that identifies the diagrams to be used, creates the process, checks that any sub flows required have been created, and tests for pre-test process variables.
* end your test with a `--%afterall` section that calls a `tear_down_test` procedure that deletes any instances that you have created during the test.
* In general, you will need to turn off utPLSQL's transaction management by including a `--%rollaback(manual)` statement.  Flows for APEX does its own transaction control tied to process step boundaries (i.e., we commit an the end of each successful process step, and rollback any partially completed steps).  utPLSQL normally expects to do some tests & then rollback the test data, but that won't work for us.  Instead, turn rollback to manual, and clean api your test process instances at the end of each test suite, or as appropriate.

#### Creating Good Models for Testing and Debugging

* Please name all of the objects in the diagram, with a meaningful name.  
* If you are naming a series of tasks on one level, try calling them A, B, C.  If B is a SubProcess, create its objects as BStart, B1, B2, B3, Bend.  If B2 is a nested subProcess, keep building on the naming structure with B2Start, B2A, B2B, B2C, B2End.   Then it's easier to debug any problems.  Or some other logical breakdown...
* Object names can contain spaces.
* Give the Object a BPMN ID that matches the name. BPMN names normally start with 'Gateway_xxx', 'Activity_yyy', 'Event_zzz'.
* Name Processes, Participations, and Lanes if you have them.
* Unless you are specifically testing sequenceFlows, generally you can leave them with their Modeler-generated BPMN IDs and with no names, except when they follow an Inclusive or Exclusive or Event-Based Gateway that you might want to direct or test.
* Unless you are testing error handling on 'bad models', it's generally good practice to Lint the model before you save it to ensure it has no Errors.  Some warnings can be OK - such as having multiple sequenceFlows going into a task without using a merging exclusive gateway.  But models with errors will normally not run.  (Do try some with errors to make sure we handle them correctly if you are testing errors!).

#### Test Helper Functions

* I've started building a package `test_helper` that provides shortcuts for doing frequent tasks in your tests.  These include tings like:
  * stepping forward on a sub flow (getting the step key and then doing a complete_step)
  * getting the diagram id
  * testing if a step is marked as having completed (by checking in flow_subflow_log), in a top level or called diagram
* feel free to add to these as you see fit.

#### Modeling Tricks



### Test Environment
### FAQ
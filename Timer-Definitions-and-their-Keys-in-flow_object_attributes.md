Just a quick spec to define what ends up in `flow_object_attributes` for each type of Timer Definition, from v21.2

There are 6 types of Timer that can be specified.  Not all Timer Types are allowed on event object that can have an attached timer.

## 1. ISO Date Timer

### XML Format

```XML
      <bpmn:timerEventDefinition id="TimerEventDefinition_1fzhwl6">
        <bpmn:timeDate xsi:type="bpmn:tFormalExpression">20211120T12:30:00</bpmn:timeDate>
      </bpmn:timerEventDefinition>

```

### Flows for APEX Table flow_object_attributes Content.


| obat_objt_id | obat_key | obat_vc_value |
|---|---|---|
| nn | timerType | bpmn:timeDate |
| nn | timerDefinition | 20211120T12:30:00 |



## 2. ISO Duration Timer

### XML Format

```XML
      <bpmn:timerEventDefinition id="TimerEventDefinition_1fzhwl6">
        <bpmn:timeDuration xsi:type="bpmn:tFormalExpression">PT20M</bpmn:timeDate>
      </bpmn:timerEventDefinition>

```

### Flows for APEX Table flow_object_attributes Content.


| obat_objt_id | obat_key | obat_vc_value |
|---|---|---|
| nn | timerType | bpmn:timeDuration |
| nn | timerDefinition | PT20M |

## 3. ISO Cycle Timer

### XML Format

```XML
      <bpmn:timerEventDefinition id="TimerEventDefinition_1fzhwl6">
        <bpmn:timeCycle xsi:type="bpmn:tFormalExpression">20211120T12:30:00</bpmn:timeDate>
      </bpmn:timerEventDefinition>

```

### Flows for APEX Table flow_object_attributes Content.


Not currently supported


## 4. Oracle Date Timer

### XML Format

```XML
  <bpmn:timerEventDefinition id="TimerEventDefinition_0o8bvlc" apex:timerType="oracleDate">
    <bpmn:extensionElements>
      <apex:oracleDate>
        <apex:date>11-11-2021</apex:date>
        <apex:formatMask>DD-MM-YYYY</apex:formatMask>
      </apex:oracleDate>
    </bpmn:extensionElements>
  </bpmn:timerEventDefinition>

```

### Flows for APEX Table flow_object_attributes Content.


| obat_objt_id | obat_key | obat_vc_value |
|---|---|---|
| nn | timerType | apex:oracleDate |
| nn | oracleDate | 11-11-2021 |
| nn | oracleFormatMask | DD-MM-YYYY |


## 5. Oracle Duration Timer

### XML Format

```XML
<bpmn:intermediateCatchEvent id="Event_1r6jzsb">
  <bpmn:timerEventDefinition id="TimerEventDefinition_0chwwyk" apex:timerType="oracleDuration">
    <bpmn:extensionElements>
      <apex:oracleDuration>
        <apex:interval>7 00:00:00</apex:interval>
      </apex:oracleDuration>
    </bpmn:extensionElements>
  </bpmn:timerEventDefinition>
</bpmn:intermediateCatchEvent>

```

### Flows for APEX Table flow_object_attributes Content.


| obat_objt_id | obat_key | obat_vc_value |
|---|---|---|
| nn | timerType | apex:oracleDuration |
| nn | oracleDuration | 7 00:00:00 |


## 6. Oracle Cycle Timer

### XML Format

```XML
<bpmn:boundaryEvent id="Event_0uq6gfi" cancelActivity="false" attachedToRef="Activity_1gk1kmq">
  <bpmn:timerEventDefinition id="TimerEventDefinition_10elkje" apex:timerType="oracleCycle">
    <bpmn:extensionElements>
      <apex:oracleCycle>
        <apex:startInterval>0 01:00:00</apex:startInterval>
        <apex:repeatInterval>2 01:00:00</apex:repeatInterval>
        <apex:maxRepeats>5</apex:maxRepeats>
      </apex:oracleCycle>
    </bpmn:extensionElements>
  </bpmn:timerEventDefinition>
</bpmn:boundaryEvent>

```

### Flows for APEX Table flow_object_attributes Content.


| obat_objt_id | obat_key | obat_vc_value |
|---|---|---|
| nn | timerType | apex:oracleCycle |
| nn | startInterval | 0 01:00:00 |
| nn | repeatInterval | 2 01:00:00 |
| nn | maxRepeats | 5 |

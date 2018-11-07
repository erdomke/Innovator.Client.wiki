Used to perform a workflow vote.

# AML Query 

```xml
<!-- SOAP_ACTION = EvaluateActivity, ApplyAML, or ApplyItem -->
<AML>
  <Item type="Activity" action="EvaluateActivity">
    <Activity>{Activity ID}</Activity>
    <ActivityAssignment>{Assignment ID}</ActivityAssignment>
    <Paths>
      <Path id="{ID of the chosen Path}">{Name of the chosen Path}</Path>
    </Paths>
    <DelegateTo>{Either '0' or the ID of the user to delegate to.}</DelegateTo>
    <Tasks>
      <Task id="{ID of the task}" completed="{'0' or '1' indicating if the task was completed}"></Task>
    </Tasks>
    <Variables>
      <Variable id="{ID of the variable}">{Value of the variable}</Variable>
    </Variables>
    <Authentication mode="{Type of authentication (e.g. e-signature)}">{Password for the type of authentication}</Authentication>
    <Comments>{Comments}</Comments>
    <Complete>{'0' or '1' indicating if the activity is complete}</Complete>
  </Item>
</AML>
```

# Pipeline

The pipeline as of 9.3 is:

<table>
<thead>
  <tr><th>Event</th><th>Context</th><th>Notes</th></tr>
</thead>
<tbody>
  <tr><td>on_vote</td><td><pre>&lt;Item type="Activity"&gt;
  &lt;!-- Activity properties --&gt;
  &lt;WorkflowEvent&gt;on_vote&lt;/WorkflowEvent&gt;
  &lt;AssignmentId&gt;{Assignment ID}&lt;/AssignmentId&gt;
  &lt;Path&gt;{Path Name}&lt;/Path&gt;
&lt;/Item&gt;
</pre></td><td></td></tr>
  <tr><td>Activity promotion</td><td></td><td>The new activity is promoted to the `Active` state</td></tr>
  <tr><td>on_activate</td><td><pre>&lt;Item type="Activity"&gt;
  &lt;!-- Newly activated activity properties --&gt;
  &lt;WorkflowEvent&gt;on_activate&lt;/WorkflowEvent&gt;
&lt;/Item&gt;
</pre></td><td></td></tr>
<tr><td>on_assign</td><td><pre>&lt;Item type="Activity"&gt;
  &lt;!-- Newly activated activity properties --&gt;
  &lt;WorkflowEvent&gt;on_assign&lt;/WorkflowEvent&gt;
&lt;/Item&gt;
</pre></td><td></td></tr>
</tbody>
</table>

## Refuse Vote

<table>
<thead>
  <tr><th>Event</th><th>Context</th><th>Notes</th></tr>
</thead>
<tbody>
  <tr><td>on_vote</td><td><pre>&lt;Item type="Activity"&gt;
  &lt;!-- Activity properties --&gt;
  &lt;WorkflowEvent&gt;on_vote&lt;/WorkflowEvent&gt;
  &lt;AssignmentId&gt;{Assignment ID}&lt;/AssignmentId&gt;
  &lt;Path&gt;Refuse&lt;/Path&gt;
&lt;/Item&gt;
</pre></td><td></td></tr>
  <tr><td>on_refuse</td><td><pre>&lt;Item type="Activity"&gt;
  &lt;!-- Activity properties --&gt;
  &lt;WorkflowEvent&gt;on_refuse&lt;/WorkflowEvent&gt;
  &lt;AssignmentId&gt;{Old Assignment ID}&lt;/AssignmentId&gt;
  &lt;ToAssignmentId&gt;{New Assignment ID}&lt;/ToAssignmentId&gt;
&lt;/Item&gt;
</pre></td><td></td></tr>
</tbody>
</table>

## Delegate Vote

<table>
<thead>
  <tr><th>Event</th><th>Context</th><th>Notes</th></tr>
</thead>
<tbody>
  <tr><td>on_vote</td><td><pre>&lt;Item type="Activity"&gt;
  &lt;!-- Activity properties --&gt;
  &lt;WorkflowEvent&gt;on_vote&lt;/WorkflowEvent&gt;
  &lt;AssignmentId&gt;{Assignment ID}&lt;/AssignmentId&gt;
  &lt;Path&gt;Delegate&lt;/Path&gt;
&lt;/Item&gt;
</pre></td><td></td></tr>
  <tr><td>on_delegate</td><td><pre>&lt;Item type="Activity"&gt;
  &lt;!-- Activity properties --&gt;
  &lt;WorkflowEvent&gt;on_delegate&lt;/WorkflowEvent&gt;
  &lt;AssignmentId&gt;{Old Assignment ID}&lt;/AssignmentId&gt;
  &lt;ToAssignmentId&gt;{New Assignment ID}&lt;/ToAssignmentId&gt;
&lt;/Item&gt;
</pre></td><td></td></tr>
</tbody>
</table>
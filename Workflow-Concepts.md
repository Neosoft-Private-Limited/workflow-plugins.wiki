* [**Workflow Variables**](https://github.com/NeoSOFT-Technologies/workflow-plugins/wiki/Workflow-Concepts#Workflow-Variables)
* [**Send Signal**](https://github.com/NeoSOFT-Technologies/workflow-plugins/wiki/Workflow-Concepts#Send-Signal)
* [**Signal Received**](https://github.com/NeoSOFT-Technologies/workflow-plugins/wiki/Workflow-Concepts#Signal-Received)
* [**Correlate**](https://github.com/NeoSOFT-Technologies/workflow-plugins/wiki/Workflow-Concepts#Correlate)

### Workflow Variables

Every workflow instance can have a set of **workflow variables**.

A workflow variable is a simple _key/value pair_ stored as part of the workflow instance, and is useful to store information that can later be used by other activities.

Workflow variables can be in **JavaScript** or **Liquid** Expression format.

### JavaScript Expression

Any workflow variable can be accessed directly as if they were a global variable.

For example, if the **SetVariable** activity sets a variable called _FirstName_ to '_Luk_e', it can be accessed as follows:

```bash
 `Hello ${FirstName}`
```

Value stored in the variable:

```bash
"Hello Luke"
```

This also works when setting variables using the _setVariable_ function. Because ultimately, both the _SetVariable_ activity and _setVariable_ function use the same API under the cover to set a workflow variable.

### Liquid Expression

Use the following syntax to access a workflow variable:

```bash
{{ Variables.NameOfVariable }}
```
For example, given a workflow variable called **FirstName** with a value of "**Alice**", the expressionHello _{{ Variables.FirstName }}_ will result in **Hello Alice**.

### Send Signal

Elsa comes with simple yet powerful signaling capabilities that allow you to send simple signals from and to workflows as well as from your application code.

You can thing of a signal as an event and consists of the following attributes:

* Signal Name
* Signal Payload

Workflow signals make it easy to publish a signal to multiple workflows or to signal a specific workflows, either via workflow _instance ID_ or _correlation ID_.

**Send Signal activity** sends the specified signal.

### Signal Received

**Signal Received activity** suspends workflow execution until the specified signal is received.

### Correlate

**Correlate activity** sets the CorrelationId of the workflow to a given value.
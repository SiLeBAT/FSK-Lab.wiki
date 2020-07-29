# Default values in JS views
Al the data in a Javascript view (view value) is removed internally by KNIME on reset (AbstractWizardNodeModel#reset). To avoid this we had a separate number of folders keeping this information and custom behaviour was added to persist and load this data to the view. Instead it is preferred to use the default values mechanism of KNIME so no extra folders and custom behaviour are needed.

The default values mechanism is not complicated. The JS view has two buttons for setting default values: closing and applying as default and applying as default. When the view is closed by saving default values, KNIME triggers the method AbstractWizardNodeModel#useCurrentValueAsDefault. This method can be used to store the view value into the node's configuration in the node model class.

```java
@Override
protected void useCurrentValueAsDefault() {
    synchronized (getLock()) {
        copyValueToConfig();
    }
}
```

Now the getViewValue and getViewRepresentation can initialize the view value and representation from the node configuration.

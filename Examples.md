
### Console Logging

The console example is basically the same as the logger presented before, but with some wrapper code to work in the Eclipse console view instead of the standard output.

To start this example, execute the following steps:
* Open the _Console_ view (available in the General category)
* Click on the _Open console_ button in the view, and select 'Xtext-EVM Index Console'
* After the build has finished, the console will display the logged resource and event changes

![Xtext Index Console](./images/xtext-index-console.png)

### JVM Inferred Types Demonstrator

A more complex example is used to update [a JFace Viewer](https://github.com/IncQueryLabs/incquery-evm-xtext/blob/master/com.incquerylabs.evm.xtext.ui/src/com/incquerylabs/evm/xtext/ui/views/XtendClassContentProvider.xtend) in case of the Xtext Index changed. This example uses two more aspects of EVM:

* An event filter is defined that filters notifications where the modified _Object Description_ is not of a selected _EClass_ ([see line 40-41](https://github.com/IncQueryLabs/incquery-evm-xtext/blob/master/com.incquerylabs.evm.xtext.ui/src/com/incquerylabs/evm/xtext/ui/views/XtendClassContentProvider.xtend#L40)).
* To make sure the user interface is updated correctly in the user interface thread, the rules use ```Display#syncExec``` to switch threads ([see line 58](https://github.com/IncQueryLabs/incquery-evm-xtext/blob/master/com.incquerylabs.evm.xtext.ui/src/com/incquerylabs/evm/xtext/ui/views/XtendClassContentProvider.xtend#L58) and [line 62](https://github.com/IncQueryLabs/incquery-evm-xtext/blob/master/com.incquerylabs.evm.xtext.ui/src/com/incquerylabs/evm/xtext/ui/views/XtendClassContentProvider.xtend#L62)).

To start this example, execute the following steps:
* Open the _Display Inferred Classes_ view (available in the Xtext-EVM integration category).
* Have a project with xtend files in the workspace. The most simple way to achieve this is to generate the xtend-examples project using _File_/_New_/_Example..._ and select the _Xtend Introductory Examples_ option.
* After the build finishes, the _Display Inferred Classes_ view should be filled with references to all known inferred java types.

The following screenshot describes how this view looks like:

![JVM Types Demo](./images/xtext-evm-jvm-types-demo.png)

It is important to note that the view contains very limited domain specific information: it only features information that is directly available in the Xtext index (qualified name, type and location); but it does not require opening the files themselves, thus provide quick updates.

### Global Viewer

The final, most complex example describes the globally visible state of a model, but relies on information not available in the Xtext Index. In general, the example works by loading all models that export an EObject with the type TClass (as defined in the Example Language included) into a ResourceSet; and then making sure these resources are updated when the underlying model changes.

It is important to note, that the ResourceSet of the example is not connected directly to any editor at all, but opens a second instance to display; however, after a model file is saved, the result is updated correctly.

There are two specific EVM rules implemented: an [object rule](https://github.com/IncQueryLabs/incquery-evm-xtext/blob/master/com.incquerylabs.evm.xtext.ui/src/com/incquerylabs/evm/xtext/ui/views/TClassViewerView.xtend#L64) that is responsible to ensure a model file exporting a TClass is loaded; and a [resource rule](https://github.com/IncQueryLabs/incquery-evm-xtext/blob/master/com.incquerylabs.evm.xtext.ui/src/com/incquerylabs/evm/xtext/ui/views/TClassViewerView.xtend#L45) to load/unload/reload the resources that were changed.

There are two new ideas presented in this example:
1. The rules are [ordered by priority](https://github.com/IncQueryLabs/incquery-evm-xtext/blob/master/com.incquerylabs.evm.xtext.ui/src/com/incquerylabs/evm/xtext/ui/views/TClassViewerView.xtend#L122): all object rules are evaluated before the resource rules are considered. This allows the object rules to to prepare all resources into the ResourceSet.
2. IncQuery Viewers is used on the managed ResourceSet, that uses an EMF-based EVM instance to display the contents effectively.

The following screenshot shows this example in action:

![Xtext Global Viewer](./images/xtext-global-viewer.png)

To start this example, execute the following steps:
* Open the _TClass Call Graph_ view (available in the Xtext-EVM integration category)
* Have a project with models of the example language (included in the repository)
* Notice that the call graph view updates after the builder has finished execution

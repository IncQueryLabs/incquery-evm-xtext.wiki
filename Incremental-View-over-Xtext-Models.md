# View Model Generation with EMF-IncQuery Viewers

EMF-IncQuery includes a view generation component called [Viewers](https://wiki.eclipse.org/EMFIncQuery/UserDocumentation/IncQuery_Viewers), that is built up as an incremental, one-way synchronization transformation to a notation model, and various UI components (list, table or graph-based) that display this notation model automatically. The transformation itself is driven by a set of IncQuery patterns annotated with some specific annotations. This approach allows efficient updates in the user interface as the view generation transformation has very specific information about the changes in the model.

Generating views from Xtext-based models is different from other EMF-based models (e.g. UML models in Papyrus) for two reasons:

1. When a file is edited, a large part of the corresponding AST is be rebuilt, even on very small changes. This means, having a simple traceability model that tracks the instances of the AST using direct object references (like in case of [EMF-IncQuery Viewers](https://wiki.eclipse.org/EMFIncQuery/UserDocumentation/IncQuery_Viewers)) can be impractical, as the view model needs to be constantly updated for the newly created AST versions.
2. [Xtext best practices](http://www.slideshare.net/szarnekow/xtext-best-practices) suggest to split large models into multiple, smaller files. This modularizes the language, giving a better understanding of the models itself. Furthermore, it also provides performance benefits, as a dedicated index can be used to decide whether a cross-file reference can be resolved without opening and parsing the referenced files. However, from a view generation standpoint this is problematic, as relevant updates can happen in several different editors, thus different resources; in other words, EMF-based notifications can be incomplete.

These differences mean that the strategy used by IncQuery Viewers is not always the best way to provide views. In the following, we identify use cases, and outline possible solutions for the view generation problem. The cases differ on how the view models are constructed, and what events trigger their refresh.

# Building Views from the Currently Open Editor

One approach would be use an open Xtext-based editor as the context for the created view: model elements available from the current editor via references are considered, others not. This approach is useful for visualizations that rely on mostly the currently edited file, especially as it is possible to display information about the currently edited/selected part of the file as well. Furthermore, as we have an instance of the AST open, it can be reused via any EMF-based tool.

* *Strong points*:
 * IncQuery Viewers or other EMF-based view generation approaches can be reused.
 * View can react to changes in the editor as soon as its typed.
* *Known issues and limitations*:
 * _Theoretical_: how to handle changes in a file the currently file depends on? As the changes happen in a different editor (thus a different ResourceSet), EMF-based notifications from different files might be missing.
 * _Implementation level_: [Xtext sometimes turns off EMF notifications](https://bugs.eclipse.org/bugs/show_bug.cgi?id=387119) for performance reasons. We are working on [a patch for this issue](https://github.com/ujhelyiz/xtext/tree/bug-387119), and are planning to contribute it to Xtext.
 * _Implementation level_: as the user enters text into the model, the model goes through a lot of inconsistent states, e.g. references cannot be resolved until their name is written down entirely. Furthermore, the update itself might require the change of multiple notifications, during which it makes no sense to update the graphical view. For this reason, the [IXtextDocument](http://download.eclipse.org/modeling/tmf/xtext/javadoc/2.8/org/eclipse/xtext/ui/editor/model/IXtextDocument.html) interface available for each Xtext editor allows to add an [IModelListener](http://download.eclipse.org/modeling/tmf/xtext/javadoc/2.8/org/eclipse/xtext/ui/editor/model/IXtextModelListener.html) instance that is called when all changes related to the latest edit have been completed.

As an example for this kinds of view models, consider the *Outline* or *Properties* views available for Eclipse editors: they display information about the currently opened or selected elements, but do not traverse the model into other files, thus avoiding the pitfalls of this approach while still providing useful information during editing.

# Building Views from the Entire Model
If a model is split up into separate files, it makes also sense to provide view models that display the _global status_ of the model, such as the call hierarchy between the elements. Xtext uses a builder component that makes an index up-to-date with the models with qualified names, type and possibly other, language-specific information available without the need to for the files themselves being opened.

* *Strong points*
  * Possible to provide a consistent view from a model split into multiple files.
  * If the information stored in the Xtext index is enough, no Resources are to be loaded to display/update the view model.
* *Known issues and limitations*
  * _Theoretical_: it is not possible to incorporate the currently opened editor contents without them being saved, as unsaved changes are not propagated between files in Xtext, thus they might be inconsistent with each other.
  * _Implementation_: the Xtext Index does not contain all elements from the model, only ones that can be referenced from other files via a qualified name. This can only be changed by the language developer itself.
  * _Implementation_: approaches that traverse the AST are not really applicable without loading the entire model.

The various *Open*  functionalities, like the *Open Type*, in the JDT rely on a similar indexed approach to keep its content up-to-date and easily accessible. Similarly, this indexed model is used to display *Call hierarchy*.
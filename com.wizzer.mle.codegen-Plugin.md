This page describes the **com.wizzer.mle.codegen** plug-in, which is located in _$MLE_HOME/tools/java/com.wizzer.mle.codegen_ (the _tools/java/com.wizzer.mle.codegen_ folder of the mle-core-env repository).

# Table of Contents

* [Description](#description)
* [What It Is Used For](#what-it-is-used-for)
* [Dependencies](#dependencies)
* [Building the Plug-in](#building-the-plug-in)
  * [Import the Project](#import-the-project)
  * [Compile the Templates and Sources](#compile-the-templates-and-sources)
  * [Create the Jar](#create-the-jar)
  * [Run the Tests](#run-the-tests)
* [Troubleshooting](#troubleshooting)

# Description

The Magic Lantern Codegen plug-in (bundle symbolic name _com.wizzer.mle.codegen_) is an Eclipse plug-in that generates the text files needed to master a Magic Lantern title. It contains three kinds of things:

* **Templates.** The _templates_ folder holds [JET](https://help.eclipse.org/latest/index.jsp?topic=%2Forg.eclipse.emf.doc%2Ftutorials%2Fjet%2Fjet.html) (Java Emitter Templates) files. Each template is compiled into a Java class that has a `generate()` method returning the generated text:

  Template | Generated class | Generates
  -- | -- | --
  _antbuild.xmljet_ | AntBuildTemplate | an Ant _build.xml_ for mastering
  _makefile.jet_ | MakefileTemplate | a mastering Makefile
  _mastermakefile.jet_ | MasterMakefileTemplate | the master Makefile
  _topmakefile.jet_ | TopMakefileTemplate | the top-level Makefile
  _debugmakefile.jet_, _releasemakefile.jet_ | DebugMakefileTemplate, ReleaseMakefileTemplate | the Debug and Release Makefiles
  _ismdefs.jet_, _ismrules.jet_, _leafdefs.jet_ | IsmdefsTemplate, IsmrulesTemplate, LeafdefsTemplate | the Ismdefs, Ismrules and Leafdefs make files
  _simpleJavaDwp.jet_, _simpleAndroidDwp.jet_, _simpleBRenderDwp.jet_ | SimpleJavaDwpTemplate, SimpleAndroidDwpTemplate, SimpleBRenderDwpTemplate | a starter Digital Workprint for a Java, Android or BRender title

* **Configuration classes.** The templates read their values (project name, source and destination directories, verbose, endian mode, tags, the workprint and playprint names, actor, group and scene identifiers, and so on) from an object that implements `IMasteringConfiguration` or `IDwpConfiguration`. `AbstractMasteringConfiguration`, `AbstractDwpConfiguration` and `MleMasteringConfiguration` (with its _.properties_ file of defaults) are the base implementations.

* **Ant tasks.** The _com.wizzer.mle.codegen.tasks_ package has Ant tasks that run the Magic Lantern mastering tools: `GenGroupTask`, `GenSceneTask`, `GenMediaTask`, `GenTablesTask`, `GenDppScriptTask` and `GenDppTask` run _gengroup_, _genscene_, _genmedia_, _gentables_, _genppscript_ and _gendpp_. The `MleTool...` classes are the nested elements used with those tasks.

The generated Java classes (the _\*Template.java_ files in _src_) are checked in, so the templates only need to be compiled again when a _.jet_ file changes.

# What It Is Used For

The plug-in is the code generation library of the Magic Lantern authoring tools. Plug-ins of the Magic Lantern Studio (for example _com.wizzer.mle.studio_, and the BRender and Android plug-ins) use its templates and configuration classes to generate the Makefiles, Ant build files and starter workprint of a new title project. The Ant tasks let a title's Ant script run the mastering tools (_gentables_, _gengroup_, _genscene_, _genmedia_, _genppscript_ and _gendpp_) to produce a Digital Playprint from a Digital Workprint.

The plug-in is also packaged as a plain jar, _codegen.jar_, in _$MLE_HOME/lib/java/tools_ (see [Create the Jar](#create-the-jar)).

# Dependencies

**To use the plug-in** (these are the _Require-Bundle_ entries in _META-INF/MANIFEST.MF_):

* org.eclipse.core.runtime
* org.eclipse.core.resources
* org.eclipse.ui
* org.apache.ant (for the Ant tasks)
* org.junit (for the tests)

The Ant tasks also need the Magic Lantern mastering programs (_gentables_, _gengroup_, _genscene_, _genmedia_, _genppscript_, _gendpp_) installed, for example in _$MLE_ROOT/bin_, and available on the **PATH** when a task runs.

**To build the plug-in:**

* An Eclipse IDE with the **Plug-in Development Environment (PDE)**, for example "Eclipse IDE for RCP and RAP Developers". The project has the PDE plug-in nature.
* The **Eclipse Modeling Framework (EMF) Code Generation** plug-ins, which provide JET. The project has the JET nature (_org.eclipse.emf.codegen.jet.IJETNature_) and the JET builder (_org.eclipse.emf.codegen.JETBuilder_), and these come from the _org.eclipse.emf.codegen_ plug-in (the UI is in _org.eclipse.emf.codegen.ui_). They are not part of a standard Eclipse IDE package, so install them from the Eclipse release repository:
  1. Choose **Help → Install New Software...**.
  2. Select the release repository of your Eclipse version in **Work with** (for example _https://download.eclipse.org/releases/2026-12_).
  3. Under **Modeling**, select **EMF - Eclipse Modeling Framework SDK** and finish the installation.
  4. Restart Eclipse.
* A Java Development Kit that matches the execution environment of the project (see _Bundle-RequiredExecutionEnvironment_ in _META-INF/MANIFEST.MF_ and _.classpath_).

The EMF Code Generation plug-ins are only needed to compile the _.jet_ templates. Nothing in _com.wizzer.mle.codegen_ requires EMF when it runs.

# Building the Plug-in

## Import the Project

1. Set up the Magic Lantern build environment as described in [stagemle Scripts](https://github.com/magic-lantern-studio/mle-core-env/wiki/stagemle-Scripts), so that _$MLE_HOME/tools_ points to the _tools_ folder of mle-core-env. Set **MLE_HOME** in the environment that Eclipse is started from.
2. In Eclipse, choose **File → Import... → General → Existing Projects into Workspace**.
3. Browse to _$MLE_HOME/tools/java/com.wizzer.mle.codegen_ and finish the import.

## Compile the Templates and Sources

With the EMF Code Generation plug-ins installed, building the project in Eclipse does both steps. The JET settings are in _.jetproperties_: the template container is _templates_ and the source container is _src_.

1. The JET builder compiles each file in _templates_ into a Java class in _src/com/wizzer/mle/codegen_ (_\*Template.java_).
2. The Java builder compiles _src_ and _test_ into _bin_.

Use **Project → Build Automatically**, or **Project → Clean...** followed by a build. After editing a _.jet_ file, check that the matching _\*Template.java_ was regenerated.

## Create the Jar

The jar, _codegen.jar_, contains the compiled classes and the templates. There are two ways to create it, and both write _$MLE_HOME/lib/java/tools/codegen.jar_.

* **Jar description files.** _codegen.jardesc_ (with a Windows path) and _codegen-linux.jardesc_ (with a Linux path) are saved Eclipse **JAR Export** settings. Right-click the file in the Package Explorer and choose **Create JAR**. If the output path in the file is not right for your machine, create a new description with **File → Export... → Java → JAR file** and save it with the option "Save the description of this JAR in the workspace".
* **Ant.** _build-user.xml_ has the targets **create-jar**, **delete-jar**, **create-jardoc** and **delete-jardoc**. Run it from Eclipse (right-click _build-user.xml_, **Run As → Ant Build**), because the file uses the Eclipse Ant import (`<?eclipse.ant.import?>`). **MLE_HOME** must be set; the build fails with "MLE_HOME must be set!" otherwise.

To use the plug-in inside the Eclipse IDE itself, export it as a plug-in (**File → Export... → Plug-in Development → Deployable plug-ins and fragments**), or run an Eclipse Application from the workspace with the project selected.

## Run the Tests

The tests are in the _test_ folder, one for each Makefile and Ant template (for example _AntBuildTemplateTest_). Run them in Eclipse with **Run As → JUnit Test** (or **JUnit Plug-in Test**) on the _test_ folder or on one class.

# Troubleshooting

* **The project is missing the nature _org.eclipse.emf.codegen.jet.IJETNature_.** The EMF Code Generation plug-ins are not installed. Install them as described under [Dependencies](#dependencies), restart Eclipse, and close and reopen the project. If the problem remains, start Eclipse once with the **-clean** option.
* **The templates are not regenerated.** The JET builder is not running. Check that the project has the JET nature and that **Project → Build Automatically** is on, or run **Project → Clean...**.
* **Warnings about deprecated classes** may appear when compiling with a newer JDK. They do not stop the build.

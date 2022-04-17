# Patterns

**Concept**: A "Pattern" describes a reusable coding pattern in a codebase, both in terms of its structure and its rules of usage.
* Every existing coding pattern (in a codebase) manifests itself in either just code files (or a particular programming language), or in a combination of code and configuration files - depending on the programming languages and the runtimes being used. 
* Any "Pattern" can be modeled as hierarchy of "Element"(s), where each element can have one or more child elements of it own - a graph of related elements.
* The variance in a coding pattern (when required to be applied to one or more use cases) can be described in the configuration of one or more "Attribute"(s) on one or more of the elements within the pattern. Elements will have a cardinality of use (eg. OneOnlyOne, OneToMany, ManyToMany etc).
* Each element in the pattern can be associated with its own custom "Automation" that can read the structure and variance of the pattern, and can then perform operations with this data, to adapt/augment/generate/configure code and configuration assets in a real codebase to realise use cases. This automation is only executed when the pattern is "applied" to a real use case.
* Rules and constraints can be defined and enforced on the pattern structure, so that the configuration of a pattern maintains its integrity when applied to real use cases.

## Capture a new pattern

In a terminal, navigate to the root of your source codebase.

Create your pattern: `automate create pattern "MyPattern1"` this will create a new pattern, with a root element of the same name, and will set it as the "active" pattern to edit.

## Switching patterns

If you have multiple patterns going, you can switch between them using their name: `automate edit switch pattern "MyPattern2"`

You can also view all the patterns in your codebase: `automate list patterns` which will list all the patterns and their respective names and versions.

## Viewing the current pattern

You can view the current pattern: `automate view pattern` which will display the configuration of the current pattern.

## Configuring a pattern

The configuration of a pattern describes a conceptual model of your coding pattern.

The simplest coding pattern, used for a single use case, probably does not need much structure (hierarchy) or variance (attributes) to represent it. Since generating the code for it can all be hardcoded into one or more templates (with no variance). However, if a pattern is to be used for multiple use cases, some variance needs to be captured and configured by the person applying the actual use case. This is where a hierarchy of elements, attributes and automation come to play to make a model of the pattern.

Try to define the high level concepts about your coding pattern (in a hierarchy), not necessarily representing detailed coding concepts like functions and variables, but more like at the component/module level. Then decorate your hierarchy with attributes to describe what varies and on which concepts that variance would naturally be attributed to. Construct elements (OneOnlyOne) and collections (ZeroToOne, OneToMany, ManyToMany, etc) to help model your pattern.

Every pattern already has a single root element, which has no attributes defined for it.

### Add attributes

**Concept**: An "Attribute" is a means to represent variability of a pattern (or the variance within a set of use cases). When applied, they are essentially a name-value pair.

To add a new attribute to any element/collection in the pattern: `automate edit add-attribute "<NAME>" --aschildof "{<ANEXPRESSION>}"` where `<ANEXPRESSION>` is an [Expression](#Pattern-Expressions) to an existing element/collection in the pattern.

> The `--aschildof` is only optional if you are adding the attribute to the root element.

> The `--isrequired` is an optional parameter that defines that the attribute must have a value, and cannot be left undefined, when applied.

> The `--isoftype "string"` optional parameter defines the data type of the attribute. Valid values are: `string`, `bool`, `int`, `decimal`, `DateTime`. The default is `string` when `--isoftype` is not defined.

> The `--defaultvalueis "<AVALUE>"` is optional. If defined, it must match the `--isoftype`, and must match `--isoneof` (if defined).

> The `--isoneof "<VALUE1>;<VALUE2>;<VALUE3>"` is optional, and is a `;` delimited list of specific values that represent the only values for this attribute, when applied.

### Update attributes (coming later)

### Delete attributes

To delete an existing attribute: `automate edit delete-attribute "<NAME>" --aschildof "{<ANEXPRESSION>}"` where `<ANEXPRESSION>` is an [Expression](#Pattern-Expressions) to an existing element in the pattern.

> The `--aschildof` is only optional if you are deleting an attribute from the root element.

### Add elements

**Concept**: An "Element" is a means to represent some relational hierarchy in a use case, a means to relate one concept to another. Elements can be nested. An element has a fixed cardinality of `Single` (One-And-Only-One instance). Therefore, it must exist when the pattern is applied. 

> Add a collection instead of an element, if you want to represent other kinds of relationships.

To add a new element to any element/collection in the pattern: `automate edit add-element "<NAME>" --aschildof "{<ANEXPRESSION>}"` where `<ANEXPRESSION>` is an [Expression](#Pattern-Expressions) to an existing element/collection in the pattern.

> The `--aschildof` is only optional if you are adding the element to the root element.

> The `--displayedas` is an optional parameter that defines how the element might be displayed in a user interface.

> The `--describedas` is an optional parameter that defines how the element might be described in a user interface.

### Update elements (coming later)

### Delete elements (coming later)

### Add collections

**Concept**: A "Collection" is a special case of an "Element" that allows a use case to represent a collection of concepts (i.e. elements). A collection is essentially an element with a choice of cardinality (`ZeroOrOne`, `ZeroOrMany`, `OneOrMany`). When it is applied in a use case, multiple instances of the element (described by the collection) are instantiated as (`Single`) elements.

To add a new collection to any element/collection in the pattern: `automate edit add-collection "<NAME>" --aschildof "{<ANEXPRESSION>}" --ality ZeroOrMany` where `<ANEXPRESSION>` is an [Expression](#Pattern-Expressions) to an existing element/collection in the pattern.

> The `--aschildof` is only optional if you are adding the element to the root element.

> The `--displayedas` is an optional parameter that defines how the element might be displayed in a user interface.

> The `--describedas` is an optional parameter that defines how the element might be described in a user interface.

> The `--ality` is an optional parameter that defines the cardinality of the collection. Valid values are `ZeroOrOne`, `ZeroOrMany`, `OneOrMany`. The default cardinality of a collection is `ZeroOrMany` if none is specified.

### Update collections (coming later)

### Delete collections (coming later)

### Add code templates

**Concept**: A "Code Template" is a way to capture any kind of code (or configuration viz: JSON, XML, etc) of a pattern, so that when the use case is realised, code artifacts can be injected/modified/augmented/inserted/generated into codebases in specific locations of the codebase. Once a piece of code has been captured by the pattern, it can templatized by the author, and marked up so that variance in a specific use case can parameterize the actual code injected into a codebase.

To capture a piece of code: `automate edit add-codetemplate "<FILEPATH>" --aschildof {<ANEXPRESSION>}"` where `<FILEPATH>` is a relative path to an existing code file, and `<ANEXPRESSION>` is an [Expression](#Pattern-Expressions) to an existing element/collection in the pattern.

> The `--aschildof` is only optional if you are adding the code template to the root element.

> The `--name` is an optional friendly name of the code template, which will be used to reference the code template when it is connected to automation later. If no name is specified, an automatic name is assigned to this code template.

### Update code templates (coming later)

### Edit code templates (coming later)

### Delete code templates (coming later)

### Add code template command

### Update code template command

**Concept**: A "Code Template Command" is simply a type of automation that executes a "Code Template". This automation must be wired up to a "Code Template", and a "Code Template" must have a "Code Template Command" wired to it, to be applied in any use case. This kind of command is responsible for deciding how to render the "Code Template" into the target codebase (where in the codebase, and how its named).

To add a new code template command to any element/collection in the pattern: `automate edit add-codetemplate-command "<CODETEMPLATENAME>" --aschildof "{<ANEXPRESSION>}" --withpath "~/apath/afilename.anextension"` where `<CODETEMPLATENAME>` is the name of a code template already added to the element/collection and where `<ANEXPRESSION>` is an [Expression](#Pattern-Expressions) to an existing element/collection in the pattern.

> The `--aschildof` is only optional if you are adding the command to the root element. 

> The `<CODETEMPLATENAME>` is the name of an existing code template that must exist on the `--aschildof` referenced element/collection in the pattern.

> The `--withpath` expression describes the full path (including filename and file extension) of the code file when the command is applied. It can start with a `~` character to indicate that the path will be relative to codebase where the toolkit will be installed. It can also be an absolute file path on the target machine (harder to predict). This expression can also contain substitutions using the values of elements/collections and attributes rooted at the `--aschildof`. So for example: the path `~/apath/{{an_attribute_name}}.cs` would substitute the current value of the attribute called `AnAttributeName` defined on the element (`--aschildof`).


### Add CLI command

### Update CLI command (coming later)

### Delete any commands (coming later)

### Add launch points

### Delete launch points (coming later)

# Pattern Expressions



<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
Each analyzer visits a design model—using the
[GoF Visitor Pattern](https://en.wikipedia.org/wiki/Visitor_pattern)—and
extracts the key aspects from the model for use by the
[synthesizers](Synthesizers).

![Code Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Code%20Generation.jpg)

We look at the interface to each type of analyzer below.

### Language Syntax Analyzers
A syntax analyzer processes the design model for a language syntax.

![Syntax Analyzers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Syntax%20Analyzers.jpg)

The extracted aspects of the language syntax can then be used to generate the
corresponding AST and grammar packages supporting that language.

![Project Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Project%20Generation.jpg)

### Package Analyzers
A package analyzer processes the design model for a class model stored in a Go
`Package.go` file.

![Model Analyzers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Model%20Analyzers.jpg)

The extracted aspects of a class model can then be used to generate the
classes for the model.

![Classes Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Classes%20Generation.jpg)

The extracted aspects of multiple class models (i.e. packages) can be used to
generate the `Module.go` file for the Go module enclosing the packages.

![Module Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Module%20Generation.jpg)

### Class Analyzers
A class analyzer processes the design model for a single abstract class stored
in a Go `Package.go` file.

![Class Analyzers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Class%20Analyzers.jpg)

The extracted aspects of an abstract class can then be used to generate the
corresponding class implementation.

![Class Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Class%20Generation.jpg)


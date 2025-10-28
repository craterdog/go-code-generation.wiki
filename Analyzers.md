[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
Each analyzer in this package visits a design model—using the
[GoF Visitor Pattern](https://en.wikipedia.org/wiki/Visitor_pattern)—and
extracts the key aspects from the model for use by the
[synthesizers](Synthesizers).

![Code Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/CodeGeneration.jpg)

We look at the interface to each type of analyzer below.

### Language Syntax Analyzers
A syntax analyzer processes the design model for a language syntax.

![Project Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/ProjectGeneration.jpg)

The extracted aspects of the language syntax can then be used to generate the
corresponding AST and grammar packages supporting that language.

![Syntax Analyzers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/SyntaxAnalyzer.jpg)

### Class Model Analyzers
A package analyzer processes the design model for a class model stored in a Go
`package_api.go` file.

![Classes Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/ClassesGeneration.jpg)

The extracted aspects of a single class model can be used to generate the concrete
class implementations for the model.

![Module Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/ModuleGeneration.jpg)

The extracted aspects of multiple class models (i.e. Go packages) can be used to
generate the `module_api.go` file for the Go module enclosing the packages.

![Model Analyzers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/ModelAnalyzers.jpg)


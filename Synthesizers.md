[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
Each synthesizer in this package uses Go code templates to synthesize valid Go
code snippets that can then be combined by one of the [assemblers](Assemblers).

![Code Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/CodeGeneration.jpg)

The Go code templates conform to the Crater Dog Coding Guidelines located
[here](https://github.com/craterdog/go-development-tools/wiki/Coding-Conventions),
as do the resulting Go code snippets.

We look at the interface to each type of synthesizer below.

### Module Template Driven Synthesizers
A module synthesizer merges information extracted from a set of class models
(`package_api.go` files) with module specific code templates to form Go code
snippets.

![Module Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/ModuleGeneration.jpg)

The resulting Go code snippets are then assembled into a `module_api.go` file for
a project.

#### Module Synthesizer
A module synthesizer creates a Go `module_api.go` file associated with a set of
enclosed Go packages (`package_api.go` files).

![Module Synthesizer](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/ModuleSynthesizer.jpg)

### Package Template Driven Synthesizers
A package synthesizer merges information extracted from a syntax model
(`syntax.cdsn` file) with package specific code templates to form Go code
snippets.

![Package Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/PackageGeneration.jpg)

The resulting Go code snippets are then assembled into a `package_api.go` file.

#### Example Package Synthesizer
An example package synthesizer creates a new example Go `package_api.go` file.

![Package Synthesizer](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/PackageSynthesizer.jpg)

#### Grammar Package Synthesizers
The following additional package synthesizers are used to create language
grammar packages:
 * `AstSynthesizer` - Creates an `ast/package_api.go` file based on a syntax model.
 * `GrammarSynthesizer` - Creates  `grammar/package_api.go` file based on a syntax
   model.

![Package Synthesizers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/PackageSynthesizers.jpg)

### Class Template Driven Synthesizers
A class synthesizer merges information about a single class extracted from a
class model (`package_api.go` file) with class specific code templates to form Go
code snippets.

![Class Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/ClassGeneration.jpg)

The resulting Go code snippets are then assembled into a `<Class>.go` file of
the correct type within a package.

#### Concrete Class Synthesizer
A class synthesizer creates a concrete class based on its abstract interface.

![Class Synthesizer](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/ClassSynthesizer.jpg)

#### AST Node Class Synthesizer
A node synthesizer creates an AST node class based on its abstract interface.

![Node Synthesizer](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/NodeSynthesizer.jpg)

#### Grammar Class Synthesizers
The following additional class synthesizers are used to create language grammar
related classes:
 * `TokenSynthesizer` - Creates a `Token` class for use by the scanner class.
 * `ScannerSynthesizer` - Creates the `Scanner` class based on a syntax model.
 * `ParserSynthesizer` - Creates the `Parser` class based on a syntax model.
 * `ValidatorSynthesizer` - Creates the `Validator` class based on a syntax model.
 * `FormatterSynthesizer` - Creates the `Formatter` class based on a syntax model.
 * `VisitorSynthesizer` - Creates the `Visitor` class based on a syntax model.
 * `ProcessorSynthesizer` - Creates the `Processor` class based on a syntax model.

![Grammar Synthesizers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/GrammarSynthesizers.jpg)


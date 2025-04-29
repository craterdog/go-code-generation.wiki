<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
Each synthesizer in this package uses Go code templates to synthesize valid Go
code snippets that can then be combined by one of the [assemblers](Assemblers).

![Code Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Code%20Generation.jpg)

The Go code templates conform to the Crater Dog Coding Guidelines located
[here](https://github.com/craterdog/go-development-tools/wiki/Coding-Conventions),
as do the resulting Go code snippets.

We look at the interface to each type of synthesizer below.

### Module Template Driven Synthesizers
A module synthesizer merges information extracted from a set of class models
(`Package.go` files) with module specific code templates to form Go code
snippets.

![Module Synthesizers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Module%20Synthesizers.jpg)

The following module synthesizer is supported:
 * `ModuleSynthesizer` - Creates a `Module.go` file associated with a set of
     packages (`Package.go` files).

The Go code snippets are then assembled into a `Module.go` file for a project.

![Module Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Module%20Generation.jpg)

### Package Template Driven Synthesizers
A package synthesizer merges information extracted from a syntax model
(`Syntax.cdsn` file) with package specific code templates to form Go code
snippets.

![Package Synthesizers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Package%20Synthesizers.jpg)

The following package synthesizers are supported:
 * `PackageSynthesizer` - Creates an example `Package.go` file.
 * `AstSynthesizer` - Creates an `ast/Package.go` file based on a syntax model.
 * `GrammarSynthesizer` - Creates  `grammar/Package.go` file based on a syntax
   model.

The Go code snippets are then assembled into a `Package.go` file.

![Package Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Package%20Generation.jpg)

### Class Template Driven Synthesizers
A class synthesizer merges information about a single class extracted from a
class model (`Package.go` file) with class specific code templates to form Go
code snippets.

![Class Synthesizers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Class%20Synthesizers.jpg)

The following class synthesizers are supported:
 * `ClassSynthesizer` - Creates a concrete class based on its abstract interface.
 * `NodeSynthesizer` - Creates an AST node class based on its abstract interface.
 * `TokenSynthesizer` - Creates a `Token` class for use by the scanner class.
 * `ScannerSynthesizer` - Creates the `Scanner` class based on a syntax model.
 * `ParserSynthesizer` - Creates the `Parser` class based on a syntax model.
 * `ValidatorSynthesizer` - Creates the `Validator` class based on a syntax model.
 * `FormatterSynthesizer` - Creates the `Formatter` class based on a syntax model.
 * `VisitorSynthesizer` - Creates the `Visitor` class based on a syntax model.
 * `ProcessorSynthesizer` - Creates the `Processor` class based on a syntax model.

The Go code snippets are then assembled into a `<class>.go` file for a package.

![Class Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Class%20Generation.jpg)

### Template-Based Synthesis
Whereas code generators enforce the overall structure of the types of Go files
described above, each template-based synthesizer targets a specific kind of
generated file within a Go file type:
 * `ModuleTemplateDriven`
 * `PackageTemplateDriven`
 * `ClassTemplateDriven`


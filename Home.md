<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
This `github` project provides template-driven code generation capabilities that
can be integrated into a Go module.  Note, to generate Go code for your project
using a command-line interface use the `github` project located
[here](https://github.com/craterdog/go-development-tools).

The code generators in this project operate on a design model that has been
captured as an _abstract syntax tree_ (AST).

![Code Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Code%20Generation.jpg)

The design model may be based off of one of the following:
 * `Syntax.cdsn` - A language syntax definition using
   [Crater Dog Syntax Notation™](https://github.com/craterdog/go-syntax-notation/wiki) (CDSN).
 * `Package.go` - A Go class model definition that is compliant with the
   [Crater Dog Coding Conventions](https://github.com/craterdog/go-development-tools/wiki/Coding-Conventions).

There are three additional parts to the code generation process:
 * **Analysis** - The design model AST is analyzed and key aspects extracted.
 * **Synthesis** - The key aspects are integrated with Go code templates.
 * **Generation** - The filled in code templates are combined into a file.

We will now look at each of these parts in more detail.

### Analysis

### Synthesis

### Generation

### Code Generation
The code generators are file-type specific and can generate the following types
of Go files:
 * `Module.go` - This root-level file promotes the package-level type and class
   declarations to the module level and provides default constructors for each
   class.
 * `Package.go` - Each package has one of these files that defines the types and
   classes exported by the package.
 * `<className>.go` - Each abstract class defined within a package has a
   concrete implementation defined in a separate file based on the class name.

### Template-Based Synthesis
Whereas code generators enforce the overall structure of the types of Go files
described above, each template-based synthesizer targets a specific kind of
generated file within a Go file type:
 * `ModuleTemplateDriven`
   * `ModuleSynthesizer` - Creates a `Module.go` file associated with a set of
     packages.
 * `PackageTemplateDriven`
   * `PackageSynthesizer` - Creates an example `Package.go` file.
   * `AstSynthesizer` - Creates an `ast/Package.go` file based on a model.
   * `GrammarSynthesizer` - Creates  `grammar/Package.go` file based on a model.
 * `ClassTemplateDriven`
   * `ClassSynthesizer` - Creates a class template based on its abstract interfaces.
   * `NodeSynthesizer` - Creates an AST node class based on a model.
   * `TokenSynthesizer` - Creates a `Token` class for use by the scanner.
   * `ScannerSynthesizer` - Creates the `Scanner` class based on a model.
   * `ParserSynthesizer` - Creates the `Parser` class based on a model.
   * `ValidatorSynthesizer` - Creates the `Validator` class based on a model.
   * `FormatterSynthesizer` - Creates the `Formatter` class based on a model.

### Getting Started
If you want to add code generation capabilities to your own `github` project
you can do something like the following which generates the `ast/Package.go`
and `grammar/Package.go` files containing the class models for the language
syntax notation defined in a `Syntax.cdsn` file:
```go
import (
	mod "github.com/craterdog/go-class-model/v5"
	gen "github.com/craterdog/go-code-generation/v5"
	uti "github.com/craterdog/go-missing-utilities/v2"
	sts "strings"
)

// Retrieve the example class model.
var packageName = "example"
var filename = packageName + "/Package.go"
var source = uti.ReadFile(filename)
var model = mod.ParseSource(source)

// Generate the concrete class templates based on the class model.
var moduleName = "github.com/craterdog/go-test-example/v2"
var generator = gen.ClassGenerator()
var interfaceDeclarations = model.GetInterfaceDeclarations()
var classSection = interfaceDeclarations.GetClassSection()
var classDeclarations = classSection.GetClassDeclarations().GetIterator()
for classDeclarations.HasNext() {
	// Generate a new concrete class file.
	var classDeclaration = classDeclarations.GetNext()
	var className = classDeclaration.GetDeclaration().GetName()
	className = sts.TrimSuffix(className, "ClassLike")
	className = uti.MakeLowerCase(className)
	var classSynthesizer = gen.ClassSynthesizer(model, className)
	source = generator.GenerateClass(
		moduleName,
		packageName,
		className,
		classSynthesizer,
	)

	// Save the newly generated concrete class file.
	filename = packageName + "/" + className + ".go"
	uti.WriteFile(filename, source)
}
```

### Under the Covers
The package structure for this `github` project is as follows:

![Package Structure](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Packages.jpg)

The class model for the `generator` package is:

![Generators Package](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Generators.jpg)

The class model for the module related synthesizers in the `synthesizer` package is:

![Module Synthesizers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Module%20Synthesizers.jpg)

The class model for the package related synthesizers in the `synthesizer` package is:

![Package Synthesizers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Package%20Synthesizers.jpg)

The class model for the AST related synthesizers in the `synthesizer` package is:

![Class Synthesizers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/AST%20Synthesizers.jpg)

The class model for the grammar related synthesizers in the `synthesizer` package is:

![Class Synthesizers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Grammar%20Synthesizers.jpg)


<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### Overview
This `github` project provides template-driven code generation capabilities that
can be integrated into a Go module.  Note, to generate Go code for your project
using a command-line interface use the `github` project located
[here](https://github.com/craterdog/go-development-tools).

The code generators in this project operate as follows:
1. Run an _analyzer_ on the _abstract syntax tree_ (AST) for a model pulling out
   the information that is relevant to code generation.
1. Pass the relevant information to a template-driven _synthesizer_ that merges
   the information with task specific code templates to create _Crater Dog
   Technologies™_ (craterdog)
   [Coding Conventions](https://github.com/craterdog/go-class-model/wiki)
   compliant code snippets.
1. Pass the code snippets to a file-type specific code _generator_ for the final
   code assembly.

Let's look at each of those steps in more detail.

### AST Analysis

### Template-Based Synthesis

### Code Generation

### Getting Started
If you want to add code generation capabilities to your own `github` project
you can do something like the following which generates the `ast/Package.go`
and `grammar.Package.go` files containing the class models for the language
syntax notation defined in a `Syntax.cdsn` file:
```go
import (
	mod "github.com/craterdog/go-class-model/v5"
	gen "github.com/craterdog/go-code-generation/v5"
	uti "github.com/craterdog/go-missing-utilities/v2"
	sts "strings"
)

// Retrieve the AST for the class model.
var packageName = "example"
var filename = packageName + "/Package.go"
var source = uti.ReadFile(filename)
var model = mod.ParseSource(source)

// Generate the example concrete classes based on the class model.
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

The class model for the `analyzer` package is:
![Analyzers Package](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Analyzers.jpg)

The class models for the `synthesizer` package are:
![Package Synthesizers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Package%20Synthesizers.jpg)

![Class Synthesizers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Class%20Synthesizers.jpg)

![Module Synthesizers](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Module%20Synthesizers.jpg)

The class model for the `generator` package is:
![Generators Package](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Generators.jpg)

And the universal constructors and global functions for the `module` package are:
![Module Package](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Module.jpg)


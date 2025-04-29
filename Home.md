<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
This `github` project provides template-driven code generation capabilities that
can be integrated into a Go module.  Note, to generate Go code for your project
using a command-line interface use the `github` project located
[here](https://github.com/craterdog/go-development-tools).

The code generation components in this project operate on a design model that
has been captured as an _abstract syntax tree_ (AST).

![Code Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Code%20Generation.jpg)

The design model is based on one of the following file types:
 * `Syntax.cdsn` - A language syntax definition using
   [Crater Dog Syntax Notation™](https://github.com/craterdog/go-syntax-notation/wiki) (CDSN).
 * `Package.go` - A Go class model definition that is compliant with the
   [Crater Dog Coding Conventions](https://github.com/craterdog/go-development-tools/wiki/Coding-Conventions).

This Go module is made up of the following packages:

![Package Model](https://raw.githubusercontent.com/wiki/craterdog/go-collection-framework/docs/images/Package%20Model.jpg)

To view the details of a particular package, click on links listed in the side
bar in the upper right corner [↗️](Home) of this page.

### Module Interface
The following UML diagram shows the constructors and class functions defined for
the packages that make up this module.

![Module Interface](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Module%20Interface.jpg)


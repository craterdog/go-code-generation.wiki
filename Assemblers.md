<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
Each assembler in this package takes the Go code snippets created by the
[synthesizers](Synthesizers) and assembles them into a coherent Go file that is
consistent with the [Crater Dog Coding Conventions](https://github.com/craterdog/go-development-tools/wiki/Coding-Conventions).

![Code Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Code%20Generation.jpg)

We look at the interface to each type of assembler below.

### Class Assemblers
A class assembler combines the code snippets created by a class synthesizer
into a single Go concrete class file.

![Class Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Class%20Generation.jpg)

The structure of the concrete class and many of its methods are complete.  The
method bodies for the remaining methods contain a "TBD" comment for the
developer to augment.

![Class Assembler](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Class%20Assembler.jpg)

### Package Assemblers
A package assembler combines the code snippets created by a package synthesizer
into a single Go `package_spec.go` file for a Go package.

![Package Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Package%20Generation.jpg)

The generated `package_spec.go` file contains the complete class model for the
package.

![Package Assembler](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Package%20Assembler.jpg)

### Module Assemblers
A module assembler combines the code snippets created by a module synthesizer
into a single Go `module_spec.go` file for the Go module.

![Module Generation](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Module%20Generation.jpg)

The generated `module_spec.go` file uplevels the exports from the Go packages
contained within the module.  It also provides default constructors for each
class defined in each package.

![Module Assembler](https://raw.githubusercontent.com/wiki/craterdog/go-code-generation/docs/images/Module%20Assembler.jpg)


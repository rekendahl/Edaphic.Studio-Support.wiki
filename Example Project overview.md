To get started we will use an existing open-source verification project available on [GitHub](https://github.com/rekendahl/edaphic-studio-truss-project). First we will make sure you have the code on your computer.
The following command clones the project into a directory named `edaphic_demo` - or you can use your favorite [GitHub tool](https://desktop.github.com).

```
git clone https://github.com/rekendahl/edaphic-studio-truss-project.git edaphic_demo
```

## Code overview:

We will use this example to show how we can use Edaphic.Studio to:
 * Setup projects (or configurations)
 * Browse and understand the code
 * Write and edit code
 
These examples where used in the book
[Hardware Verification with SystemVerilog: An Object Oriented approach](https://www.amazon.com/Hardware-Verification-System-Verilog-Object-Oriented-ebook/dp/B000SF4MLU/ref=sr_1_2?ie=UTF8&qid=1510930898&sr=8-2&keywords=ekendahl). 
and in [Hardware Verification with C++: A Practitioners Handbook](https://www.amazon.com/Hardware-Verification-C-Practitioners-Handbook/dp/0387255435/ref=la_B001IXU7BU_1_1?s=books&ie=UTF8&qid=1510931019&sr=1-1).
Both books show best practices for object oriented hardware verification for respective language. This code example is used in Part IV of the books. 
The code and directory structure in this example has has been simplified form the original.

###File structure

![](images/project_overview/edaphic_demo_directory%20structure.png)

* `bin` contains scripts to build and run the environment - _Not used in this example_
* `examples` contains three different `teal` and `truss` configurations. 
    * `alu` is a small block level example
    * `block_uart` is used to verify a single UART 16550 block
    * `quad_uart` expand in block uart and contains 4 block uarts
* `teal` contains the source the low level verification library
* `truss` contains the source for the high level verification infrastructure

### Block diagram for `quad_uart` example

In the next step we will setup a project (or configuration) for the system level `quad_uart` configuration
The example design consists of four [UART 16550](https://en.wikipedia.org/wiki/16550_UART) blocks connected to [Wishbone](https://en.wikipedia.org/wiki/Wishbone_(computer_bus)) 
back-end bus as per this diagram:
![](images/project_overview/block_diagram.png)

_Next we will [configure the project](Initial%20project%20setup) for Edaphic.Studio_





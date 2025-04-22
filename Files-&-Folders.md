# A typical folder hierarchy looks like:

```bash
.
├── common
│   ├── digit_select.sv
│   ├── ...
│   └── timed_enable.sv
├── dependencies.mk
├── examples
│   └── simple_comb
│       ├── dependencies.mk
│       ├── ledandkey.sv -> ../../common/ledandkey.sv
│       ├── pins.pcf
│       ├── products
│       │   ├── simple_comb.asc
│       │   ├── ... 
│       │   └── simple_comb_tb.vcd
│       ├── simple_comb.sv
│       ├── simple_comb_tb.sv
│       └── top.sv
├── images
│   ├── blue.bin
│   ├── ...
│   └── ledandkey_test.bin
└── questions.md
```

# Folders / Folder Use 

There are several special folders:
* `images` is where bit streams and other files that are "served" by the FPGA programmer are placed. 
* Project folders have a user defined name, like `simple_comb`. 
  * Project folders contain a `dependencies.mk` that specifies the types of tasks that are part of the project. These tasks can include things like running the circuit simulator, running a testbench, and building a bitstream.  This is what's used to build the list of tasks shown. 
  * Project folders *typically* contain a `products` sub-folder that contains files generated as a result of the tasks for simulating and building the project. 
    * Files are only placed in the `products` folder if the folder name is included in the target part a build in `dependencies.mk`.
    * VS Code's File Explorer normally automatically expands any folders if new files are created.  This can be distracting, so the Dev Container suppresses automatic expansion of folders name `products`.  
* `common` is generally used to include provided files, especially if they are used in multiple projects. 

Files that are shared between multiple projects/folders should either be:
1. Linked via **symbolic** links (not hard links, which can cause duplication when copying repos).  Use `ln -s`, like `ln -s ../common/file.ext  file.ext` !
2. Referenc in dependencies via relative directories  (ex: `../otherfolder/shared.sv`).  This approach doesn't work well with code linting tools and referenced modules may be shown as missing in the `Problems` tab.
3. Explicit copies of files.  

# Files

## Tasks

[Tasks in VS Code](https://code.visualstudio.com/docs/debugtest/tasks) represent either:
1. An editor command, like opening a specific file; or
2. A mechanism to interact with external tools needed for development, like for building a project or running a simulator.  

The Dev Container uses tasks to simplify access to building projects and includes an extension to make tasks easy to access and run.

## `dependencies.mk` 

Each folder can contain a `dependencies.mk`, which specifies the tasks that can be run for the projects represented in that folder. Many tasks  describe a product to build or run and the files that it depends on.

Dependencies typically follow the form:
```
# label="..."  ...
products/thing.extension:  LIST OF FILEs
```

The comment preceding the product rule indicates the label to be used for the task.  If such a comment is omitted, a default name will be used.  The thing to the left of the `:` is the product to be built.  The extension name will be used to designate how to build it.  Most `dependencies.mk` files have comments at the beginning that list the types of products that are supported.  To the right of the `:` is a list of **ALL** files needed to build the product.   An end-of-line continuation can be indicated with a `\` to separate the files on multiple lines.  For example:
```
# label="1.05 ice40 Bitstream"
products/simple_comb.bin: \
	simple_comb.sv \
	top.sv \
	ledandkey.sv \
	pins.pcf

```
This will create a task labelled `1.05 ice40 Bitstream`.  The extension `.bin` is used by the tools to indicate it should build an iCE40 bitstream for programming.  It will be named `simple_comb.bin` and placed in the `products` folder (to slightly hide and separate the generated files form the source files).  It depends on three SystemVerilog files (the `.sv` files) and `pins.pcf`.  The `.pcf` file is a "pin configuration file" and controls how pins on the device correspond to signals used in the top module.  

After any updates to tasks the `Refresh Tasks` task can be used to update the list of tasks shown in VSCode. 

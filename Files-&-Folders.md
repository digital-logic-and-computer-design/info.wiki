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
1. Linked via **symbolic** links (not hard links, which can cause duplication when copying repos).  Use `ln -s`!
2. Referenc in dependencies via relative directories  (ex: `../otherfolder/shared.sv`).  This approach doesn't work well with code linting tools and referenced modules may be shown as missing in the `Problems` tab.
3. Explicit copies of files.  

# Files

## Tasks

[Tasks in VS Code](https://code.visualstudio.com/docs/debugtest/tasks) represent either an editor command or a mechanism to interact with external tools needed for development.  The Dev Container uses tasks to simplify access to building projects. 

## `dependencies.mk` 

Each folder can contain a `dependencies.mk` which specifies the tasks that can be run for the projects represented in that folder. 

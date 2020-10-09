## The problem

Using git for Vivado projects is a nightmare. For simple projects it's not really worth it.

You have to manually modify the created project files after creation to ensure that it will work on other machines. Then sometimes it does some unnecessary modifications in files, so you could end up with hundreds of changes that don't really do anything. 

The safest way is to package the whole project in Vivado, then unpack it when you want to use it again. Doing this after every modification is tedious, and you end up committing changes to a giant TCL script that will generate the project for you.

We are going to work around this a bit, and only deal with full projects when absolutely necessary. 



## HDL modules

Modules will be in separate repos, and will be imported in local projects for development.

Example module repo structure:
```
repo-name/
├── sources/
│   ├── module1.v
│   └── module2.v
├── constraints/
│   └── constraints1.xdc
└── simulation/
    ├── test_module1.v
    ├── test_module2.v
    ├── module1_behav.wcfg
    └── module2_behav.wcfg
```

When working on a module you should create a local Vivado project and reference the sources in the module repo. You can clone/create the repo anywhere you want.

Open the project and click on the add sources button:

<img src="images/addsource1.png" width="40%">

Select the type of the source. 

On the next page click on `Add Files`, and select the ones you want. Make sure to **uncheck** `Copy sources into project`.

If you want to create a new file, just click on `Create File` and change `File location` to the folder in the repo. 

<img src="images/addsource2.png" width="60%">


Now you only have to use git in the module's folder, and the Vivado project will be there only to keep stuff together.



## IP sources
_TODO_



## HLS modules
_TODO_



## Vivado projects
_TODO_
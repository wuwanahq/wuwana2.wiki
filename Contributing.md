Every body is welcome to contribute to this project.
Wuwana is written in PHP and follows the MVC design pattern without any framework.

# Project architecture

```
index.php  <- Front controller (router)

homepage (and all other page folders)
├─ controller.php  
├─ view.php
├─ text en.php
└─ text...

Models
├─ Design          <- Graphic resources
├─ Unit Testing
│  └─ experiments  <- Benchmarks, etc...
└─ Web root        <- Source code

Templates
├─ admin menu.php
├─ page footer.php
├─ page header.php
├─ page metadata.php
└─ text xx.php      <- Text translations

static  <- All static ressources
├─ favicon
├─ dhtml       <- CSS + JavaScript files
└─ picture, logo, icon...
```

# Naming convention

**PHP**
- PascalCase: Name of classes, interfaces and namespaces
- camelCase: Name of functions, methods, properties and variables
- UPPERCASE_UNDERSCORE: Name of constants
- array...

**CSS**
- lowercase-dash: Name of classes
- --lowercase-dash: Name of custom properties (variables)

**SQL database**
- PascalCase: Name of tables

**JavaScript**
...
# Packages

Packages run in the exact manner you would expect them to. The code of the package is run, and all global variables and functions defined there are carried over into the main program that just called to import it. 

A package follows a format along these lines:
```
mypackage
│   deps
│   setup.py
│   mypackage.ph
│   init.py
```

To create a package, create a new directory, `/yourpackagename`. Then, create your main file, `yourpackagename.ph` inside that folder. Remember, make all variables that you want to keep private local! Then, add a file called `deps` and add your dependency names, one per line. Finally, create a file called `setup.py`. This code will run when your package is installed, so if you don't know what you're doing, just leave it empty. 

To install a python dependency via pip, use the prefix `pip:`. If I were to make a wrapper for a python module, `foo`, the `deps` file might look like this:
```
pip:foo
bar
```


Finally, the `init.py` file contains the code (in python) that is run on initialization of your module. Then, you can call the functions or variables defined within your file using `py("functionname(params)")`

Once done with development, you can publish your package so others can install it easily. During publishing, add a `README.md` file in your package folder if you want a publicly accessible description of your package. Just head over to the [Solution Packages](https://github.com/HENRYMARTIN5/SolutionPackages) repo and create a pull request. Add your module folder to the root directory and give it a good name. As well as this, you *MUST* add the name of your package to the `packages.txt` file, or else your package will not be able to be discovered via the package explorer. Once accepted, use `phlang install <yourpackagename>` to install it from the cloud, and call `import(<module name>)` to import it!
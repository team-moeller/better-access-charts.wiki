We love to see contributions to this project.

The fact, that we have an Access database in play, makes it necessary to publish some rules to make it easier to merge the contributions.

An Access database is saved as a binary file. GitHub cannot merge binary files. Here is the problem. So what to do?

Quite simply: We leave the Access database unchanged and only check in the code modules as text files.

The PrepareXXx function is used to save the modules as text files. This ensures that all standard and class modules are exported as text files. The files are saved in a folder named "Modules" in the directory of the database.

You are now checking in these text files into GitHub. I can than merge your pull request. I import the modules into the database with the LoadAllModules function. I then check them in.

In this way I can easily integrate your contributions.

Many thanks for your support.
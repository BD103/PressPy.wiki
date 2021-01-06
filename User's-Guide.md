> Read this if you are confused on how to run and use `.press` files.

Using a `.press` file is extremely simple! Follow the following steps to run a program.

First, download the latest version of [PressPy](https://pypi.org/project/presspy).
_**Note:** Make sure when you installed Python, you checkmarked the "Add Python the PATH" button._
```console
pip install -U presspy
```

Next, view all the commands available:
```console
presspy --help
```

This will return something like this:
_**Note:** This help page was generated in version 1.0. Depending on your PressPy version, this list might be different._
```console
Usage: presspy [OPTIONS] COMMAND [ARGS]...

  A Python Project Compression Software

Options:
  --help  Show this message and exit.

Commands:
  extract  Puts source of .press file into folder.
  press    Presses a Python program into a .press file.
  run      Runs a .press file.
```

Make sure under "Commands:" it has an option called "run", or something along those lines.

Now, once you've found the run command, navigate with the `cd` command to the directory containing your `.press` file. Type the following to run the program. Replace `<program>` with the file name. It should end in `.press`, but in a rare case `.zip` might work.
```console
presspy run <program>
```

This command should run the program. If you are having trouble using this package, you can [ask a question on the Discussions page](https://github.com/BD103/PressPy/discussions). Or, if the package is not functioning properly, you can [also open up an issue](https://github.com/BD103/PressPy/issues).
Thanks for using!
~BD103
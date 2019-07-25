### Files and File-format

Our transcription are stored in `xml` format. To edit xml files you might wish to use a special text editor, such as [atom](https://atom.io) \(free\) or [oxygenxml](https://www.oxygenxml.com) \(commercial\)

Both editors will already warn you of structural errors in your xml files, as in the following example.

```xml
<p>漢字漢字漢字<lb/><p>
<p>漢字漢字漢字<lb/></p>
```

Where a `/` is missing in the first line. 

Once you push a branch to GitHub a TravisCI will run a more thorough test of your files. Before you open a Pull Request your latest commit needs to successfully pass our travis test. It is your job as the one opening a Pull Request to ensure that they do. 

### Branches
Please help everyone involved to keep the work flowing smoothly. Before creating a new working branch, check the names of other open branches to see if somebody is already doing what you were planning to do. In return, adapt a sensible name for your branch so others can see what you are doing, without having to check your files. If you want to, e.g. work on the issue for `july 19`. 

```
A-July-19
``` 

All editors have been assigned a Team designator `A` or `B`. This is to ensure we transcribe each resources twice to limit the number of accidental errors. Branches that you create should always start with either `A` or `B` depending on your team. 

### Issues
Secondly, if you notice that something will need to get done, but you can't do it right away, open an issue. Issues describing what needs to get done. You can assign yourself or someone to take on an issue. This makes it even more visible who is working on what. It is also a great way to assign a more senior team member to a task, that you feel ill-equipped to deal with. To show that your work is connected to a certain task simply add the following to a commit message:

```
see #[issue-number]
```

You can do the same from the comments section of a pull-request. If you have solved an issue the keyword becomes:
 
```
close #[issue-number]
```

This will automatically close the issue once the change is merged into the master branch. 
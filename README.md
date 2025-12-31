# techsupport
A repository to share information and collaborate on projects.  We can use this to share questions, code, and useful information related to technology.


### Usage
Clone the repository to make a local copy.  This will create a folder called **techsupport** in your current working directory.
`git clone https://github.com/jasonbrisbin/techsupport.git`

The default branch is **main**.  To work with the repository review the **Development Process** for an over of the workflow.  You will start by creating a local branch off of **main**.  Change mynewbranch to whatever you would like to name your branch.  I recommend avoiding spaces in the name, but underscores and dashes are just fine. mynewbranch, my-new-branch, my_new_branch all work just fine.  Some systems treat upper and lower case letters the same and others do not.  For simplicity sake, use only lower case letters.

Once you are in your own branch you can start making changes and adding files.  Below is the overview of the process.  Boxes in blue outlines are done on your local machine, while boxes in red outlines are done on github.  

```mermaid
---
title: Development Process
---
graph TD;
    1@{shape: rectangle, label: "git checkout main"};
    2@{shape: rectangle, label: "git pull origin"};
    A@{shape: rectangle, label: "git branch _mynewbranch_"};
    B@{shape: rectangle, label: "git checkout _mynewbranch_"};
    C@{shape: rectangle, label: "git add -A"};
    D@{shape: rectangle, label: "git commit -m _'message'_"};
    E@{shape: rectangle, label: "git push"};
    F@{shape: rectangle, label: "Submit Pull Request from _mynewbranch_ to _main_"};
    G@{shape: rectangle, label: "Merge Pull Request"};
    classDef local stroke:blue,stroke-width:2px;
    classDef remote stroke:red,stroke-width:2px;
    class 1 local;
    class 2 local;
    class A local;
    class B local;
    class C local;
    class D local;
    class E remote;
    class F remote;
    class G remote;
    1-->2;
    2-->A;
    A-->B;
    B-->C;
    C-->D;
    D-->E;
    E-->F;
    F-->G;
    G-->1;
```

You can see a reference for this diagramming language here https://mermaid.js.org/syntax/flowchart.html

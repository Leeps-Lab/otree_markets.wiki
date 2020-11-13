# Creating Market Interfaces

Creating an interface for your market experiment can be a difficult task. These interfaces need to communicate a lot of information, so naturally they end up being relatively complex. oTree Markets comes with several plug-and-play components that greatly simplify this task, though you may still have difficulty getting things set up without at least a moderate amount of experience with HTML/Javascript.

If you don't have any Javascript skills, all is not lost! We have two pre-built market experiments that should at least get you close to what you need. You can see those on the [examples](./Examples) page. Even if you do have Javascript chops, starting with one of those experiments and modifying it to suit your needs will probably be easier than starting from scratch.

## Frontend Basics

When you create a fresh oTree experiment, your experiment folder will have the following essential directory structure. This example assumes the newly-created experiment is named "my_experiment".

```
* my_experiment
  * templates
    * my_experiment
      - MyPage.html
      - Results.html
  - models.py
  - pages.py
```

The Pages specified in `pages.py` should have the same name as one of the templates in your `templates` folder. In a basic oTree experiment, these templates are where you design and write all of your frontend. This works fine for simple experiments, but in a more complex experiment you'll probably want to split your frontend into multiple files.

## Polymer.js

## trader-state
# State testing

The state testing branch can be found [here](https://github.com/Carifio24/cosmicds/tree/state-testing), with the associated PR [here](https://github.com/cosmicds/cosmicds/pull/145). The goal of this branch is to test out how well the UI is preserved based on our persisted state when a student closes and re-opens the app. For each error that we find, we can then diagnose whether it's a frontend problem, or whether the preserved backend representation needs adjustment.

## Installation

- You'll need to install the `hubbleds` package. Since @Carifio24 will fix bugs as they come in, use the branch located [here](https://github.com/Carifio24/hubbleds/tree/state-testing)

`pip install git+https://github.com/Carifio24/hubbleds.git@state-testing`

- You'll also need the state testing branch of cosmicds, linked above

`pip install git+https://github.com/Carifio24/cosmicds/tree/state-testing`  -> Note from @patudom: this didn't work. (error: '  fatal: repository 'https://github.com/Carifio24/cosmicds/tree/state-testing/' not found')

Did you mean:
`pip install git+https://github.com/Carifio24/cosmicds.git@state-testing`?

## Testing

When you want to start the app as a "new student", use the `create_new_student` keyword when instantiating the application:

```
app = Application(story='hubbles_law', create_new_student=True)
app
```

This will create a new "student" that you can use for testing. In a Jupyter notebook, the student ID will be printed in the cell output, above the application window. In voila, the student ID will be visible in the top-left corner.


After you do some stuff in the app as a particular student, you can restart the app with that student's state by instead using the `student_id` keyword. For example, to use the student with ID# 1776:

```
app = Application(story='hubbles_law', student_id=1776)
app
```

## Reporting Issues

Please leave a comment on the GitHub [issue](https://github.com/cosmicds/cosmicds/issues/146) for each problem that you notice.
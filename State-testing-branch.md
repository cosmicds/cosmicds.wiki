# State testing

The state testing branch can be found [here](https://github.com/Carifio24/cosmicds/tree/state-testing), with the associated PR [here](https://github.com/cosmicds/cosmicds/pull/145). The goal of this branch is to test out how well the UI is preserved based on our persisted state when a student closes and re-opens the app. For each error that we find, we can then diagnose whether it's a frontend problem, or whether the preserved backend representation needs adjustment.

## Installation

- You'll need to install the `hubbleds` package. Since @Carifio24 will fix bugs as they come in, use the branch located [here](https://github.com/Carifio24/hubbleds/tree/state-testing)

Until [#148](https://github.com/cosmicds/cosmicds/issues/148) is resolved, you can use the following recipe to get things set up:

```
conda create --name state-testing -y python=3.9 # Feel free to change the environment name
conda activate state-testing
pip install git+https://github.com/Carifio24/hubbleds.git@state-testing
pip install git+https://github.com/Carifio24/cosmicds.git@state-testing
```

To get updates to these once they're made, you'll just need to re-install with pip.

-----------

Once #148 is resolved:

I would recommend creating a new conda environment, cloning the `state-testing` branch of both the `cosmicds` and `hubbleds` repositories, and installing in editable mode. See the recipe below:

```
conda create --name state-testing -y python=3.9 # Feel free to change the environment name
conda activate state-testing
mkdir state-testing # Again, feel free to change this
cd state-testing
git clone https://github.com/Carifio24/hubbleds.git --branch state-testing
git clone https://github.com/Carifio24/cosmicds.git --branch state-testing
cd hubbleds
pip install -e .
cd ../cosmicds
pip install -e .
```

To update either of the repositories with new commits, go into that repository's folder and run:
```
git pull origin state-testing
```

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
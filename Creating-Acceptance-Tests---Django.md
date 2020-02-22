## Dependencies Installed

Make sure you have all dependencies installed in the "requirements.txt".
`pip3 install -r requirements.txt`

## Beginning with Behave Django

Behave-Django is a framework which basically turns Gherkin files into executable acceptance tests. However, we need to define "steps" in Python in order to run these acceptance tests. 

For each Django app (i.e. users or events), create a folder inside that app called "features" and inside of this, create another "steps" folder.

In the features folder, put the .feature files.
In the test folder, put the python test files.

So your directory structure will look like the following:

`MyCampus-Backend/<app>/features/feature1.feature`
`MyCampus-Backend/<app>/features/steps/feature1_steps.py`

## Creating Your First Test

In order to create your first test, it is easier if Behave tells you what you have to fill in.
To do this, just leave your python file empty and make sure the `.feature` file follows the Gherkin format and is in your `features` folder.

Then run: `python manage.py behave <app>/features`

In my example, my Gherkin script is the following: [ID030_Login.feature](https://github.com/Citram/MyCampus-Backend/blob/master/users/features/ID030_Login.feature)

Now, when I run `python manage.py behave users/features`, this is my output.
(Note, to get this output, I deleted `users/features/steps/login.py`)

![](https://user-images.githubusercontent.com/32401419/75098881-5e591b80-5589-11ea-9e6c-1d5e75b8e543.png)

Notice that step definitions are provided. Now, let's copy and paste this into our Python file in `MyCampus-Backend/<app>/features/steps/feature1_steps.py`

## Writing the Steps

Now, we have to add definitions to each step. Remove the `raise NotImplementedError` and this is where your code for each step should go. If you want to assert that something is true as part of a test, use the `assert` keyword.

### Using Tables

Tables are often useful for creating and checking many database entries. In your Gherkin file, make sure to put a copy of the table right after the step in which you want to access it from.

We can access this table by using the `context` argument in the Python step.
To access each row in the table, use `for row in context.table:`.

Let's say that we have a column called `col1` in our Gherkin file, to get the value for a specific row, we use `row['col1']`. 

### Getting Data from Gherkin Steps

Let's say we have a Gherkin step: `Then a error message "User is not authorized" is issued`.
Gherkin has automatically created for us a `@then(u'a error message "User is not authorized" is issued')`.

But, maybe we want to assert that the error message is the same as the one issued by the system. Furthermore, this allows us to combine multiple steps (see "Writing _Good_ Tests" at bottom).

To do this, let's change Gherkin's step to `@then(u'a error message "{error}" is issued')`.
We now add a parameter in `def step_impl(context, error)`. 

We can really call this variable anything and you can put as many variables as you want. Now, you can access the variable `error` and use it in your step (in this case, to get the error message expected in Gherkin).

### Sharing Information across Steps

One problem with Gherkin is it makes it difficult to access information across steps. For instances, if we create an object in the `when` step that we want to access in the `then` step, it's not straight forward. For this, I would just use global variables in Python to make it more easy.

## Other Information

### How should I organize my files?

I would create a new Python file for each Gherkin file but this is technically not necessary. Behave will look at all of the Python files in the `steps` folder when deciding which step to run.

### Writing _Good_ Tests

In the same way that we abstract code into functions, we can do the same thing with steps. If Gherkin identifies that two steps are the same, it will run the same function. 

Let's say we have two steps for instance in two separate Gherkin scenarios:
`Then a error message "User is not authorized" is issued`.
`Then a error message "All fields must be filled in" is issued`.

If we use Gherkin's default step definition (i.e. `@then(u'a error message "User is not authorized" is issued')`), then we will have two separate steps. However, this can be combined into one step by changing the step definition to `@then(u'a error message "{error}" is issued')`.

Sometimes however, we do not want to alter the Gherkin scripts too much (when attempting to make steps match). For instance, let's say you have two `Given` steps where you are creating users but maybe in the Gherkin script, you want to specify whether these users are authenticated or not. We will still have to different Python "steps" for this. However, I would recommend creating a separate purely Python function to abstract creating a user which both steps can call.

## Help

Documentation: https://behave-django.readthedocs.io/en/stable/

Examples: https://github.com/Citram/MyCampus-Backend/tree/master/events/features

Examples: https://github.com/Citram/MyCampus-Backend/tree/master/users/features


* Contact Cyril Yared for any issues or help

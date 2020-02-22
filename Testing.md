# Testing in Django

Here is some documentation to help the testing team while testing our application on Django : 

## Writing Tests

### Acceptance Tests

See [this page](https://github.com/Citram/MyCampus-Backend/wiki/Creating-Acceptance-Tests---Django) for a more thorough tutorial.

Acceptance testing is done with the behave_django framework.

For each app, create a folder called "features" and inside of this, create another "steps" folder.
* In the features folder, put the .feature files.
* In the test folder, put the python test files.

Running Tests:
Run tests with `python manage.py behave <app>/features` where app is the name of the app. For example, for events, I would put 'events/features'.

Creating Tests:
* Create your .feature file and put it in the features folder.
* Run `python manage.py behave <app>/features` and it will tell you which methods you have to implement.
* Implement the methods and use `assert` to confirm the results of the tests.

Documentation: https://behave-django.readthedocs.io/en/stable/

Examples: https://github.com/Citram/MyCampus-Backend/tree/master/events/features
* Create New Event and Delete Event
* These examples also include the use of tables
* Contact Cyril Yared for any issues or help


### Unit Tests

Django has its own special library for unit testing called `unittest`. You can use it by importing django.test.TestCase

Here is an example of how you would write a unit test : 

`from django.test import TestCase
from myapp.models import Animal

class AnimalTestCase(TestCase):
    def setUp(self):
        Animal.objects.create(name="lion", sound="roar")
        Animal.objects.create(name="cat", sound="meow")

    def test_animals_can_speak(self):
        """Animals that can speak are correctly identified"""
        lion = Animal.objects.get(name="lion")
        cat = Animal.objects.get(name="cat")
        self.assertEqual(lion.speak(), 'The lion says "roar"')
        self.assertEqual(cat.speak(), 'The cat says "meow"')`

## Running Tests

You can run your unit tests by simply going to the project's MyCampus-Backend/ directory, and issuing these commands : 

`./manage.py test` //This will run any test with the `TestCase` class

If you want to run specific tests, here if how you can test them : 

` Run all the tests in the animals.tests module
$ ./manage.py test animals.tests`

`Run all the tests found within the 'animals' package
$ ./manage.py test animals`

`Run just one test case
$ ./manage.py test animals.tests.AnimalTestCase`

`Run just one test method
$ ./manage.py test animals.tests.AnimalTestCase.test_animals_can_speak`

These are the basic commands that you can use to run unit tests, for more documentation on testing with django in more detail, please refer to this tutorial website by clicking [here](https://docs.djangoproject.com/en/3.0/topics/testing/overview/)
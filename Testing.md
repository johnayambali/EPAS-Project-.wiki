# Testing

Automotive unit testing was the extent of the testing done on the EPAS. The automotive unit testing went over the urls, views, models, and forms. More complex testing for functionality an integration will be need to be required as more development occurs. 

Testing in Django is extensive and includes unit, integral, and functional. Django’s unit tests use a Python standard library module: unittest. This module defines tests using a class-based approach. The tests are located in the test.py file normally but for the unit tests for the EPAS are located in the tests folder under ./projectListng/tests. 
Below is a snippet of testing the form, specifically the project form. Theres's also a how-to-run and how results are interpreted This unit test, tests whether the form is valid, using the values coded or if there are no values.  


## Running Tests 


Here's a snippet of a unit test for the forms 

```
class TestForms(TestCase):


    def test_post_form_is_valid(self):
        self.testProf = User.objects.create_user(
            username='user',
            password='test',
            type='professor',
        )

        form = PostForm(data={
            'title': 'testProj',
            'description': 'testDesc',
            'date_posted': '2022-04-23',
            'professor': self.testProf.id,
            'desiredNumStudents': 2,
            'maxNumStudents': 3,
            'minTermLength': 4,
            'maxTermLength': 8,
            'relatedProgram': 'Comp Sci',
            'course': 'CSI4900',
            'active': True
        })
        print(form.errors)
        self.assertTrue(form.is_valid())

    def test_post_form_no_data(self):
        form = PostForm(data={})

        self.assertFalse(form.is_valid())
        self.assertEquals(len(form.errors), 10)

```


Once the test is written, run it to see if it provides the results or more debugging. This is done by:

    $ python manage.py test projectListing



The test either passes as the output will show

```
	----------------------------------------------------------------------
Ran 1 tests in 0.221s

OK
```
Or it fails as this output will show…which then leads to everyone’s favourite task debugging. 

```
======================================================================
FAIL: test_was_published_recently_with_future_poll (polls.tests.PollMethodTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/dev/mysite/polls/tests.py", line 16, in test_was_published_recently_with_future_poll
    self.assertIs(future_poll.was_published_recently(), False)
AssertionError: True is not False

----------------------------------------------------------------------
Ran 1 test in 0.003s

FAILED (failures=1)
```

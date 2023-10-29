### Unit Testing in Our Project
In our project, we've implemented unit testing to ensure the reliability and correctness of our code. We've used Python's built-in unittest module to create and manage our tests.

Here's a snippet from our test case for the get_matching_job_listings function:

```
def test_get_matching_job_listings(self):
    user = User(username='testuser', password='testpassword')
    self.db.session.add(user)
    self.db.session.commit()

    job_search = JobSearch(user_id=user.id, job_type='Software Engineer')
    self.db.session.add(job_search)
    self.db.session.commit()

    job_listing = JobListing(job_type='Software Engineer')
    self.db.session.add(job_listing)
    self.db.session.commit()

    result = get_matching_job_listings(job_search)

    self.assertEqual(len(result), 1)
    self.assertEqual(result[0].id, job_listing.id)
```

### Running Our Tests
To run our tests, we use the command python -m unittest test.py in the terminal. This command discovers all the test cases in test.py and runs them.

### Our Test Database
We've chosen to use a separate SQLite database for testing to avoid any potential impact on our production database. This test database is created at the start of each test and dropped at the end of each test, ensuring a clean state for each test.
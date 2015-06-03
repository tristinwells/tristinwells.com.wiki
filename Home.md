Tests
--------
###Creating User(Utils)
```
def create_user (username=None):
    """Create a new test user."""
    return User.objects.create(
        username=username or random_alphanum(),
        email='{0}@blah.com'.format(random_alphanum())
    )
``` 
###Testing 
``` 
"""Make names relevant to what you are doing"""
class BlogPostTest(TestCase):
    """This tests to make sure there is at least one blog entry"""
    def test_create_unpublished(self):
        user = create_user()
        entry = Entry(title="Title Me", body="Hello world", created_user=user)
        entry.save()
        self.assertEqual(Entry.objects.all().count(), 1)
        entry.publish = True
        entry.save()
```
---
```
class BlogEntryManagerTest(TestCase):

    def test_create_blog_posts(self):
        # - get the user
        # self.non_superuser()
        user = create_user(username=random_alphanum())
        # - get the number of current blog posts
        count_before = Entry.objects.filter(created_user=user).count()
        # - run the management command
        call_command('datascript', user.username)
        # - assert that after the manamaement command has run that the user now
        #   has 3 more blog entries than they did before running the management
        #   command.
        count_after = Entry.objects.filter(created_user=user).count()
        self.assertEqual(count_after - count_before, 3)
```
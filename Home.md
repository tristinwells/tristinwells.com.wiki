Test Examples
--------
#####Creating a new user
```
def create_user (username=None):
    """Create a new test user."""
    return User.objects.create(
        username=username or random_alphanum(),
        email='{0}@blah.com'.format(random_alphanum())
    )
``` 
#####Testing if the user was created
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
#####Creating Initial Data 
```
class Command(BaseCommand):
    help = ("Creates superuser, creates non-superuser, creates 3 blog posts "
            "from non-super user")

    def add_arguments(self, parser):
        parser.add_argument('username', type=str)

    def handle(self, username=None, *args, **options):
        self.superuser(username=username)
        user, created = self.non_superuser(username=username)
        self.create_blog_entries(user=user)

    def superuser(self, username):
        user, created = User.objects.get_or_create(
            username='{0}-admin'.format(username),
            first_name='Tristin'
        )

        if not user.is_superuser:
            user.is_superuser = True
            user.is_staff = True
            user.save()

        return user

    def non_superuser(self, username):
        defaults = {
            'first_name': 'Tristin',
            'last_name': 'Wells'
        }
        return User.objects.get_or_create(
            username=username,
            defaults=defaults
        )

    def create_blog_entries(self, user):
        entry1 = Entry.objects.create(
            title='title',
            slug='title-{0}'.format(random_alphanum()),
            body='content',
            created_user=user)
        entry2 = Entry.objects.create(
            title=('title kal jdfalkd klsjdals kfjaklfjaskdljfklfjsj fkajsflk'
                   'sjflkdsjf slkdjflkdj lk'),
            slug='title-{0}'.format(random_alphanum()),
            body='content',
            created_user=user
        )
        entry3 = Entry.objects.create(
            title='title-3',
            slug='title-{0}'.format(random_alphanum()),
            body='content',
            created_user=user
        )
        print('added 3 new blog entries for: {0}'.format(user.username))
```
#####Testing if initial data was created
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
* Creates user using the `create_user()` and passes a random parameter for the name.
* Then counts how many users are currently being used.
* Then runs the custom command.
* Then recounts the usernames and makes sure that three were added.
---
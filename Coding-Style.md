The code styles we implement for this project are

1. Sphinx Docstrings and type hints

We will use the Sphinx style of docstrings, type hints to describe parameters and return variables' type

```py
class Post(models.Model):
    """Represents a post with content, date, likes, dislikes, user, and tag.

    And related to another model
    :model:`auth.User` username: The user who posted the post.
    :model:`Tags` tag_id: The tag associated with the post.

    :field post_content: The content of the post.
    :field post_date: The date the post was posted.
    :field post_likes: The number of likes post has.
    :field post_dislikes: The number of dislikes post has.
    """

    username = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    post_content = models.CharField(max_length=200)
    post_date = models.DateTimeField('date posted', null=True, blank=True)
    post_likes = models.IntegerField(default=0)
    post_dislikes = models.IntegerField(default=0)
    tag_id = models.ForeignKey('Tags', on_delete=models.CASCADE, default=1)

    def was_published_recently_post(self) -> bool:
        """Return True if the post was published within the last day."""
        now = timezone.now()
        return now - datetime.timedelta(days=1) <= self.post_date <= now
```

2. Imports will be on separate lines and Absolute imports

```py
from kuhub.models import Post
```

3. Naming Convention

* Variables are named using Snake Case. i.e. `example_veriable` 
* Classes are named using Camel Case. i.e. `ExampleClass`
* Constant variables are named in all capitals letters with underscores. i.e. `CONSTANT_VARIABLE`

4. Indentation

We will use taps to stay consistent

5. Maximum line length

We set the limit for all lines to a maximum of 79 characters.

6. Style Checker

We will run `flake8`, and `mypy` when pushing code to the remote repository.


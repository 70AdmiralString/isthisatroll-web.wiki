# Project guidelines
The project runs on Python 3. In particular, the website relies on Django 3.1. Please stick to the following guidelines.

## Coding
For a general introduction to coding best practices, see [this link](https://realpython.com/python-code-quality/).

### Tests
As a general good coding practice, the code should have as much tests as possible. Remember that it is better to have one more test than necessary than one less. In order for a pull request to be approved, it must pass all tests. Please write all the tests you need using the testing suite included in Django. You can run the tests with `make test`.

### Linter
The project follows [PEP 8](https://pep8.org/) for coding style conventions and [PEP 257](https://www.python.org/dev/peps/pep-0257/) for docstrings conventions. As an exception to the original conventions, the maximum line length is extended to 180 characters.

In order for a merge to be approved, it must pass lint tests. We use `flake8` for stylistic and logical tests and `pydocstyle` for docstring stylistic tests. You can run the lint tests with `make lint`.

## Version control

### Branches management
The two main branches are `master` and `development`. In particular:
 - `master` contains the stable published code;
 - `development` contains the most recent working code (i.e. the most recent functioning code, passing all tests, but not published yet).

You should **never** work directly on these two branches. If you want to develop a new feature, fix a bug, etc. you should always create a new branch. Once you are done and you are sure that the code is passing all tests (`make test`) and all lint tests (`make lint`), you can create a pull request. If possible, **don't approve your own pull requests**.

### Commit messages style
Commit messages should follow the following seven rules:
 - Separate subject from body with a blank line
 - Limit the subject line to 50 characters
 - Capitalize the subject line
 - Do not end the subject line with a period
 - Use the imperative mood in the subject line
 - Wrap the body at 72 characters
 - Use the body to explain what and why vs. how

In particular, a properly formed Git commit subject line should always be able to complete the following sentence:
 > If applied, this commit will _[your subject line here]_

[This page](https://chris.beams.io/posts/git-commit/) contains many useful tips on how to write commit messages.
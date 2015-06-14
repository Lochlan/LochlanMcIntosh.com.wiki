# Testing (`make test`)

* If coverage outputs a "[No source for code](http://stackoverflow.com/questions/2386975/no-source-for-code-message-in-coverage-py)" error , run:

    ```bash
    nosetests --with-coverage --cover-erase
    ```
    Also try deleting .pyc files.
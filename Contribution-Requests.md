We are welcoming contributions from the community.
Here is a list of topics, ideas, and projects where we could use your help!

## Work with other concurrency libraries ##

Currently qdb only supports gevent; however, it would be ideal if it supported other
popular concurrency libraries like eventlet and twisted.

## C Tracer ##
Currently, qdb slows down the execution of the application by a noticable amount.
Ideally, debugging should not take a dramatic toll on the preformance of the application.
If there was an optionally trace function written as a CPython extension, this would
speed up tracing.


### Python 3 ###
qdb has not been tested with python 3. It would be best if this library worked under
both python 2 or 3. To start, getting tracer support for python 3 would be good, as that
would allow users to debug python 3 applications even if the server was running under python
2.
 
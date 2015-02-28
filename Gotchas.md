* The storm.py script has a few print statements that don't contain parentheses. This causes the code to break when run with Python 3.
* The storm.py script had except Exception, e. This broke with Python 3, so I changed it to except Exception as e.
* The storm.py script creates a map that in Python 3 is not JSON serializable. I fixed this. See root cause explanation here: https://groups.google.com/forum/#!topic/python-tornado/V1kYgvuEEVE

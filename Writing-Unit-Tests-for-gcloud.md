Take a look at the gcloud unit tests for python linked bellow.  Unit tests can be used to debug code you write for the deployment process.  They insure the methods you execute work in a virtual environment, helping you avoid typical errors and bugs.  Production/interaction bugs are caught by monitoring and trending software, such as nagios and cacti.  A good suite of unit tests will tell you if your code is written in such a way that it should deploy correctly to your instance (in theory) before you deploy a test node.  This helps narrow down future errors to your environment or the actual code you deployed.

https://cloud.google.com/appengine/docs/standard/python/tools/localunittesting

Chef and other configuration management programs allow and encourage unit testing.  A nice little tutorial here:

https://semaphoreci.com/community/tutorials/unit-tests-for-chef-cookbooks-with-chefspec



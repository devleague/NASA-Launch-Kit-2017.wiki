### Sign Up for Mode:

1. Visit https://modeanalytics.com/ and sign up for an account.  It asks you for your work email, but it can be any email.  Or feel free to sign up with a Google, Slack, or Microsoft account.
1. After clicking the verification link in your email inbox, complete your profile.
1. Mode will then ask you to enter an organization name: this can be arbitrary (does not need to be your actual company).
1. Skip the step to invite teammates and continue to your home page instead of connecting a database to Mode.
1. Grats!  You now have an account and are ready for the next set of steps.

### Access the Python Notebook on Mode:

1. From your Mode dashboard, click on the green and white plus icon in the top right corner to create a new report.
1. You're brought to the SQL editor and should see Reporting, Notebook, and Queries on the left sidebar and the Mode Public Warehouse on the right sidebar.
1. If you click on Python Notebook on the left sidebar, Mode will display some text, requesting that you first "Run a query to create a python notebook."  So you'll have to go back and select SQL on the left sidebar.  (This is a Mode convention unlike Jupyter Notebook, in which you can simply load data from a CSV via code in the notebook.)
1. Back on the SQL view, while you can choose to select any dataset from the tutorial on the right sidebar, search the public datasets for `meteorite_landings` and click on the first result: this brings up the dataset's schema on the bottom of the right sidebar.
1. Type the following select query in the middle section, within the SQL tab: `select * from mrbarbasa.meteorite_landings;`
1. Then uncheck `Limit 100` and click on the green Run button to execute the query (note that if you're on a smaller screen, you may have to stretch the width of your browser to see the button or collapse the right sidebar).
1. You should expect to see `45716 rows returned`.  Now you can click on Python Notebook on the left sidebar.
1. Within the Python Notebook, you'll see that Mode has pre-populated the first cell for you with `datasets`.  It shows you that the name of the query is `Query 1`, there are `45716` rows, and there are `10` columns.
1. Mode also says that to access your dataset, simply provide the name of the query within brackets.  So within the next blank input cell, type `datasets['Query 1']` and then, to execute the Python code, either a) click Run on the tooltip that appears or b) press Shift+Enter.
1. Now you should see all 10 columns, the first 30 rows, and the last 30 rows of data from the Meteorite Landings dataset.
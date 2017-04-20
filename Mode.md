### Sign Up for Mode:

1. Visit https://modeanalytics.com/ and sign up for an account.  It asks you for your work email, but it can be any email.  Or feel free to sign up with a Google, Slack, or Microsoft account.
1. After clicking the verification link in your email inbox, complete your profile.
1. Mode will then ask you to enter an organization name: this can be arbitrary (does not need to be your actual company).
1. Skip the step to invite teammates and continue to your home page instead of connecting a database to Mode.
1. Grats!  You now have an account and are ready for the next set of steps.

### Access the Python Notebook:

1. From your Mode dashboard, click on the green and white plus icon in the top right corner to create a new report.
1. You're brought to the SQL editor and should see Reporting, Notebook, and Queries on the left sidebar and the Mode Public Warehouse on the right sidebar.
1. If you click on Python Notebook on the left sidebar, Mode will display some text, requesting that you first "Run a query to create a python notebook."  So you'll have to go back and select SQL on the left sidebar.  (This is a Mode convention unlike Jupyter Notebook, in which you can simply load data from a CSV via code in the notebook.)
1. Back on the SQL view, while you can choose to select any dataset from the tutorial on the right sidebar, search the public datasets for `meteorite_landings` and click on the first result: this brings up the dataset's schema on the bottom of the right sidebar.
1. Type the following select query in the middle section, within the SQL tab: `select * from mrbarbasa.meteorite_landings;`
1. Then uncheck `Limit 100` and click on the green Run button to execute the query (note that if you're on a smaller screen, you may have to stretch the width of your browser or collapse the right sidebar to see the button).
1. You should expect to see `45716 rows returned`.  Now you can click on Python Notebook on the left sidebar.
1. Within the Python Notebook, you'll see that Mode has pre-populated the first cell for you with `datasets`.  It shows you that the name of the query is `Query 1`, there are `45716` rows, and there are `10` columns.
1. Mode also says that to access your dataset, simply provide the name of the query within brackets.  So within the next blank input cell, type `datasets['Query 1']` and then, to execute the Python code, either a) click Run on the tooltip that appears or b) press Shift+Enter.
1. Now you should see all 10 columns, the first 30 rows, and the last 30 rows of data from the Meteorite Landings dataset.

### Intro to the Python Notebook:

1. Any changes you make are automatically saved.  The Python Notebook, just like the Jupyter Notebook, is made up of multiple cells.  The notebook keeps track of which cells have run and in what order (hence the numeric labels on the inputs and outputs).
1. If you switch between the first two cell inputs and run, say `datasets['Query 1'].head()` first (in the second input cell) and then run `datasets` second, you'll see that the second cell now has a lower number than the first cell: input cells 1 and 2 now become 4 and 3, respectively.
1. Click Run Notebook at the top to execute all cells within the notebook.  Notice that the numbering has now changed to 5 and 6 for the first two cells.  This means that running all cells within the notebook starts the ordinal labels after the last number of the previous run and simply runs all cells from top to bottom.
1. If you click on Restart Session, however, and then click Run Notebook, you should see that the numbering is now as if you had run the notebook for the first time (cells are now 1 and 2 from top to bottom).
1. The last option on the top is Export, which you can use to download a Python file for the code (does not export the Markdown cells) or a CSV file for the dataset used within the notebook.
1. When clicking on an input cell, you're provided with a tooltip to Run the cell, Freeze the cell (ignore re-running it), use Markdown or Python within the cell, Fold the cell (hide it from view but still run it), or Delete the cell.

### Access and Rename Saved Reports:

1. From your Mode dashboard, click on Personal under Spaces on the left sidebar.  You should see your Untitled Report.
1. If you click on the pencil, you're brought back to the SQL editor.
1. On the left sidebar, if you hover over Untitled Report, an icon of three dots should appear.  Clicking on the icon will give you the option to rename your report and add a description to it.

### Add a New Public Dataset to Mode:

1. From your Mode dashboard, click on your name on the left sidebar and select the Contribute a Public Dataset option from the list that appears.
1. Click the Choose and Upload button on the new page and select the CSV file that you wish to upload.
1. Once the upload completes, you're presented with the option to customize the column names and data types.  Feel free to do so as you see fit.
1. At the bottom of the Customize Columns page, you can a) click the "I'd like to start over" link to cancel your contribution or b) acknowledge that the dataset will be public to all Mode users and click Finish Import.
1. If your dataset is large enough, Mode will inform you that it may take a few minutes to complete, asking you to "refresh this page for status updates."  If so, be sure to refresh.
1. You should now see your table with a preview of the data at `your_schema_name.your_table_name`.  Click on the Query button to begin a new report with your dataset.
1. You are then brought to the SQL editor.  Now, if you search for your table within the Mode Public Warehouse on the right sidebar, you should be able to find it.


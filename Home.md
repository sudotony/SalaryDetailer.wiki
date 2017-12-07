Welcome to the SalaryDetailer wiki!

Please consider this wiki home page to be my readme with details on coding decisions and application documentation.

The static void Main in Program.cs has been kept to just user input and console output as best as I can. 

Intentionally separating the Salary.cs class with all it's calculations means that we're able to use that class in any other application, e.g. a web page (although currently exception messages are output to Console).

The rules for Medicare Levy, Budget Repair Levy and Income Tax rules can be easily updated by editing the respective files under RulesFiles. These files are comma separated values (csv) and have the following basic format.

Lower threshold, Upper threshold, Mathematical Expression

e.g. 37001,87000,3572+(TI-37000)*0.325

Both lower and upper thresholds can be 0, it is assumed that it only occurs for the first lower threshold and the last upper threshold. 0 for the upper threshold indicates "and over".

A 0 in the expression column will indicate that no formula / expression is to be executed and that a zero value is to be returned. This is normally for the first row.

The expression is a basic maths expression utilising [DataTable.Compute](https://msdn.microsoft.com/en-us/library/system.data.datatable.compute.aspx). I believe [DataColumn.Expression](https://msdn.microsoft.com/en-us/library/system.data.datacolumn.expression.aspx?f=255&MSPPError=-2147217396) can be useful for creating expressions. The expression is to have TI as a token for the Taxable Income. That string will be replaced in the code with the actual Taxable Income.

Unit Tests have been created to cover as many permutations as I could think of. Whilst initially created after a significant amount of code was written, they did then become useful for "test driven development" during refactoring of the levy/deduction rule calculation. 
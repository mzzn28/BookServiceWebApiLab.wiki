#### Q-1: Describe how you display SQL queries in debug console

We can create log in debugger by adding this line in our DbContext class:
this.Database.Log = s => System.Diagnostics.Debug.WriteLine(s);
just debug your program and in the output window we can see the sql queries created by DBContext class.

#### Q-2:what method controls of related entities are loaded

eager loading/lazy loading and Explicit Loading, we follow the eager loading and added include method which did this task.

#### Q-3. What Columns are used to create relationships between tables?

In this case, author name and its corresponding  ID makes a relation with two tables.

#### Q-4. How does Entity Framework map key relationships? What are the Model object properties?


#### Q-5. What problems are caused by Circular References?


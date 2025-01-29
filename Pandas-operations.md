# Operations that can be performed using pandas lib

<html>
<body>
<!--StartFragment--><html><head></head><body><h3><strong>Different Operations on a CSV File Using Pandas</strong></h3>
<p>Pandas provides powerful operations to work with <strong>CSV files</strong>. Below are the most important operations you can perform:</p>
<hr>
<h2><strong>1️⃣ Reading CSV Files</strong></h2>
<h3><strong>Load a CSV File into a DataFrame</strong></h3>
<pre><code class="language-python">import pandas as pd

df = pd.read_csv("data.csv")  # Load CSV file
print(df.head())  # Display first 5 rows
</code></pre>
<p>🔹 <code inline="">pd.read_csv("data.csv")</code> loads the CSV file into a <strong>DataFrame</strong>.</p>
<hr>
<h2><strong>2️⃣ Writing to a CSV File</strong></h2>
<h3><strong>Save DataFrame to CSV</strong></h3>
<pre><code class="language-python">df.to_csv("new_data.csv", index=False)
</code></pre>
<p>🔹 <code inline="">index=False</code> prevents Pandas from writing the row index to the CSV file.</p>
<hr>
<h2><strong>3️⃣ Viewing Data</strong></h2>
<h3><strong>Check the first or last few rows</strong></h3>
<pre><code class="language-python">print(df.head(5))   # First 5 rows
print(df.tail(3))   # Last 3 rows
</code></pre>
<h3><strong>Get DataFrame Shape (Rows, Columns)</strong></h3>
<pre><code class="language-python">print(df.shape)  # Output: (rows, columns)
</code></pre>
<h3><strong>Get Column Names</strong></h3>
<pre><code class="language-python">print(df.columns)
</code></pre>
<hr>
<h2><strong>4️⃣ Selecting Specific Data</strong></h2>
<h3><strong>Select a Single Column</strong></h3>
<pre><code class="language-python">print(df["Salary"])
</code></pre>
<h3><strong>Select Multiple Columns</strong></h3>
<pre><code class="language-python">print(df[["Name", "Salary"]])
</code></pre>
<h3><strong>Select a Row by Index</strong></h3>
<pre><code class="language-python">print(df.iloc[2])  # Select third row
</code></pre>
<h3><strong>Select a Range of Rows</strong></h3>
<pre><code class="language-python">print(df.iloc[1:4])  # Rows from index 1 to 3
</code></pre>
<h3><strong>Filter Rows Based on Condition</strong></h3>
<pre><code class="language-python">high_salary = df[df["Salary"] &gt; 50000]
print(high_salary)
</code></pre>
<hr>
<h2><strong>5️⃣ Editing and Modifying Data</strong></h2>
<h3><strong>Add a New Column</strong></h3>
<pre><code class="language-python">df["Bonus"] = df["Salary"] * 0.10  # 10% Bonus
print(df.head())
</code></pre>
<h3><strong>Modify a Column</strong></h3>
<pre><code class="language-python">df["Salary"] = df["Salary"] + 5000  # Increase salary by 5000
</code></pre>
<h3><strong>Rename Columns</strong></h3>
<pre><code class="language-python">df.rename(columns={"Salary": "Annual_Income"}, inplace=True)
</code></pre>
<h3><strong>Delete a Column</strong></h3>
<pre><code class="language-python">df.drop(columns=["Bonus"], inplace=True)
</code></pre>
<h3><strong>Delete a Row</strong></h3>
<pre><code class="language-python">df.drop(index=2, inplace=True)  # Remove 3rd row (index=2)
</code></pre>
<hr>
<h2><strong>6️⃣ Handling Missing Values</strong></h2>
<h3><strong>Check for Missing Values</strong></h3>
<pre><code class="language-python">print(df.isnull().sum())  # Count missing values per column
</code></pre>
<h3><strong>Remove Rows with Missing Data</strong></h3>
<pre><code class="language-python">df.dropna(inplace=True)  # Drop rows with missing values
</code></pre>
<h3><strong>Fill Missing Values</strong></h3>
<pre><code class="language-python">df.fillna(value={"Salary": 50000}, inplace=True)  # Replace NaN in Salary with 50000
</code></pre>
<hr>
<h2><strong>7️⃣ Sorting Data</strong></h2>
<h3><strong>Sort by a Single Column</strong></h3>
<pre><code class="language-python">df_sorted = df.sort_values(by="Salary", ascending=False)
print(df_sorted)
</code></pre>
<h3><strong>Sort by Multiple Columns</strong></h3>
<pre><code class="language-python">df_sorted = df.sort_values(by=["Age", "Salary"], ascending=[True, False])
</code></pre>
<hr>
<h2><strong>8️⃣ Aggregation and Statistics</strong></h2>
<h3><strong>Calculate Mean, Median, and Sum</strong></h3>
<pre><code class="language-python">print(df["Salary"].mean())   # Average salary
print(df["Salary"].median()) # Median salary
print(df["Salary"].sum())    # Total salary
</code></pre>
<h3><strong>Group By and Aggregate</strong></h3>
<pre><code class="language-python">grouped = df.groupby("Department")["Salary"].mean()
print(grouped)
</code></pre>
<hr>
<h2><strong>9️⃣ Merging and Joining Data</strong></h2>
<h3><strong>Merge Two DataFrames</strong></h3>
<pre><code class="language-python">df1 = pd.DataFrame({"ID": [1, 2, 3], "Name": ["Alice", "Bob", "Charlie"]})
df2 = pd.DataFrame({"ID": [1, 2, 3], "Salary": [50000, 60000, 70000]})

merged_df = pd.merge(df1, df2, on="ID")
print(merged_df)
</code></pre>
<hr>
<h2><strong>🔟 Exporting Data</strong></h2>
<h3><strong>Save to CSV</strong></h3>
<pre><code class="language-python">df.to_csv("updated_data.csv", index=False)
</code></pre>
<h3><strong>Save to Excel</strong></h3>
<pre><code class="language-python">df.to_excel("data.xlsx", index=False)
</code></pre>
<hr>
<h2><strong>🔹 Summary of Operations</strong></h2>

Operation | Command
-- | --
Read CSV | pd.read_csv("file.csv")
Save CSV | df.to_csv("file.csv")
View Data | df.head(), df.tail()
Select Column | df["column"]
Filter Data | df[df["column"] > value]
Add Column | df["NewColumn"] = ...
Remove Column | df.drop(columns=["Column"])
Handle Missing Data | df.fillna(), df.dropna()
Sort Data | df.sort_values(by="column")
Aggregate Data | df["column"].mean(), df.groupby()
Merge DataFrames | pd.merge(df1, df2, on="column")


<hr>
<h3><strong>🚀 Try This Example</strong></h3>
<pre><code class="language-python">import pandas as pd

# Create a DataFrame
data = {
    "Name": ["Alice", "Bob", "Charlie", "David"],
    "Age": [30, 25, 28, 35],
    "Salary": [50000, 60000, 70000, 80000]
}

df = pd.DataFrame(data)

# Filter: Get employees older than 28
filtered_df = df[df["Age"] &gt; 28]

# Calculate Average Salary
average_salary = df["Salary"].mean()

print("Filtered Data:\n", filtered_df)
print("\nAverage Salary:", average_salary)

# Save to CSV
df.to_csv("output.csv", index=False)
</code></pre>
<hr>
<p>💡 <strong>Now, you can handle CSV files like a pro using Pandas!</strong><br>
Let me know if you need more details or practice exercises. 🚀🔥</p></body></html><!--EndFragment-->
</body>
</html>
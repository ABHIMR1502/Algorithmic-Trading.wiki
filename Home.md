Welcome to the Algorithmic-Trading wiki!

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Let's go step by step to understand how to use <strong>Pandas</strong> for:</p>
<p>✅ Reading data from CSV files<br>
✅ Performing basic <strong>DataFrame</strong> operations (filtering, slicing, aggregation)<br>
✅ Example: <strong>Loading a dataset and calculating the average of a column</strong></p>
<hr>
<h2><strong>Step 1: Install Pandas</strong></h2>
<p>First, ensure <strong>pandas</strong> is installed in your Python environment. Open your <strong>terminal</strong> or <strong>cmd</strong> and run:</p>
<pre><code class="language-bash">pip install pandas
</code></pre>
<hr>
<h2><strong>Step 2: Import Pandas and Read a CSV File</strong></h2>
<p>In Python, import <code inline="">pandas</code> and read a CSV file using <code inline="">pd.read_csv()</code>.</p>
<h3><strong>Example: Read a CSV file</strong></h3>
<pre><code class="language-python">import pandas as pd  # Import pandas

# Read the CSV file (replace 'data.csv' with your actual file name)
df = pd.read_csv("data.csv")

# Display the first 5 rows of the dataset
print(df.head())
</code></pre>
<p>🔹 <strong><code inline="">pd.read_csv("data.csv")</code></strong> loads the CSV file into a <strong>DataFrame</strong>.<br>
🔹 <strong><code inline="">df.head()</code></strong> shows the first 5 rows of the dataset.</p>
<p><strong>👉 Sample CSV File:</strong></p>

ID | Name | Age | Salary
-- | -- | -- | --
1 | Alice | 30 | 50000
2 | Bob | 25 | 60000
3 | John | 28 | 70000
4 | Mike | 32 | 80000


<hr>
<h2><strong>Step 3: Basic DataFrame Operations</strong></h2>
<h3><strong>1️⃣ Selecting Columns</strong></h3>
<p>You can access a column like this:</p>
<pre><code class="language-python">print(df["Salary"])  # Print the 'Salary' column
</code></pre>
<p>Output:</p>
<pre><code>0    50000
1    60000
2    70000
3    80000
Name: Salary, dtype: int64
</code></pre>
<h3><strong>2️⃣ Filtering Rows</strong></h3>
<p>Example: Get employees with <strong>Age &gt; 28</strong>:</p>
<pre><code class="language-python">filtered_df = df[df["Age"] &gt; 28]
print(filtered_df)
</code></pre>
<p>🔹 <strong><code inline="">df["Age"] &gt; 28</code></strong> creates a condition, and <code inline="">df[]</code> filters rows that meet it.</p>
<h3><strong>3️⃣ Slicing Rows (Selecting Specific Rows)</strong></h3>
<pre><code class="language-python">print(df.iloc[1:3])  # Select rows from index 1 to 2
</code></pre>
<p>🔹 <code inline="">iloc[1:3]</code> selects rows by index (excludes row 3).</p>
<hr>
<h2><strong>Step 4: Aggregation (Calculating Average)</strong></h2>
<h3><strong>Example: Calculate the Average Salary</strong></h3>
<pre><code class="language-python">average_salary = df["Salary"].mean()
print("Average Salary:", average_salary)
</code></pre>
<p>🔹 <strong><code inline="">df["Salary"].mean()</code></strong> calculates the mean (average) of the Salary column.</p>
<hr>
<h2><strong>Final Example</strong></h2>
<p>Let's combine everything in one script:</p>
<pre><code class="language-python">import pandas as pd  # Import pandas

# Load CSV file
df = pd.read_csv("data.csv")

# Display first 5 rows
print("First 5 rows:\n", df.head())

# Filter employees older than 28
filtered_df = df[df["Age"] &gt; 28]
print("\nEmployees older than 28:\n", filtered_df)

# Calculate average salary
average_salary = df["Salary"].mean()
print("\nAverage Salary:", average_salary)
</code></pre>
<hr>
<h2><strong>Summary of What You Learned</strong></h2>
<p>✔ <strong>Read CSV files</strong> using <code inline="">pd.read_csv()</code><br>
✔ <strong>Select columns</strong> using <code inline="">df["column_name"]</code><br>
✔ <strong>Filter rows</strong> based on conditions<br>
✔ <strong>Slice rows</strong> using <code inline="">.iloc[]</code><br>
✔ <strong>Calculate aggregations</strong> like <code inline="">mean()</code></p>
<p>Try it out with your own dataset! Let me know if you have any questions. 🚀</p></body></html><!--EndFragment-->
</body>
</html>

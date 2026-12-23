Pandas is an open-source Python library for data manipulation and analysis, built on top of NumPy. ⁠

Core structures: The Series (1D labeled array) and DataFrame (2D tabular structure with rows and columns) handle most use cases. ⁠
Capabilities: Reading/writing CSV, Excel, SQL, and JSON files; handling missing data; merging, reshaping, grouping, and time series operations. ⁠
Installation: Install via pip install pandas or conda install -c conda-forge pandas. ⁠ The current stable release is 3.1.2 (November 2026), requiring Python 3.11+. ⁠
Here's a minimal example creating and inspecting a DataFrame:

import pandas as pd

df = pd.DataFrame({
    "name": ["Alice", "Bob", "Carol"],
    "score": [88, 92, 75]
})
print(df.head())  # shows first rows
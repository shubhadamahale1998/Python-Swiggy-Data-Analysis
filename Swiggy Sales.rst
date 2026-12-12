Import libraries
================

.. code:: ipython3

    import pandas as pd
    import numpy as np
    import matplotlib.pyplot as plt
    import seaborn as sns
    import plotly.express as px 

Import Data
===========

.. code:: ipython3

    df = pd.read_excel("C:/Users/Admin/Downloads/swiggy_data.xlsx")
    

.. code:: ipython3

    df.head()




.. raw:: html

    <div>
    <style scoped>
        .dataframe tbody tr th:only-of-type {
            vertical-align: middle;
        }
    
        .dataframe tbody tr th {
            vertical-align: top;
        }
    
        .dataframe thead th {
            text-align: right;
        }
    </style>
    <table border="1" class="dataframe">
      <thead>
        <tr style="text-align: right;">
          <th></th>
          <th>State</th>
          <th>City</th>
          <th>Order Date</th>
          <th>Restaurant Name</th>
          <th>Location</th>
          <th>Category</th>
          <th>Dish Name</th>
          <th>Price (INR)</th>
          <th>Rating</th>
          <th>Rating Count</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th>0</th>
          <td>Karnataka</td>
          <td>Bengaluru</td>
          <td>2025-06-29</td>
          <td>Anand Sweets &amp; Savouries</td>
          <td>Rajarajeshwari Nagar</td>
          <td>Snack</td>
          <td>Butter Murukku-200gm</td>
          <td>133.9</td>
          <td>4.0</td>
          <td>0</td>
        </tr>
        <tr>
          <th>1</th>
          <td>Karnataka</td>
          <td>Bengaluru</td>
          <td>2025-04-03</td>
          <td>Srinidhi Sagar Deluxe</td>
          <td>Kengeri</td>
          <td>Recommended</td>
          <td>Badam Milk</td>
          <td>52.0</td>
          <td>4.5</td>
          <td>25</td>
        </tr>
        <tr>
          <th>2</th>
          <td>Karnataka</td>
          <td>Bengaluru</td>
          <td>2025-01-15</td>
          <td>Srinidhi Sagar Deluxe</td>
          <td>Kengeri</td>
          <td>Recommended</td>
          <td>Chow Chow Bath</td>
          <td>117.0</td>
          <td>4.7</td>
          <td>48</td>
        </tr>
        <tr>
          <th>3</th>
          <td>Karnataka</td>
          <td>Bengaluru</td>
          <td>2025-04-17</td>
          <td>Srinidhi Sagar Deluxe</td>
          <td>Kengeri</td>
          <td>Recommended</td>
          <td>Kesari Bath</td>
          <td>65.0</td>
          <td>4.6</td>
          <td>65</td>
        </tr>
        <tr>
          <th>4</th>
          <td>Karnataka</td>
          <td>Bengaluru</td>
          <td>2025-03-13</td>
          <td>Srinidhi Sagar Deluxe</td>
          <td>Kengeri</td>
          <td>Recommended</td>
          <td>Mix Raitha</td>
          <td>130.0</td>
          <td>4.0</td>
          <td>0</td>
        </tr>
      </tbody>
    </table>
    </div>



.. code:: ipython3

    df.tail()




.. raw:: html

    <div>
    <style scoped>
        .dataframe tbody tr th:only-of-type {
            vertical-align: middle;
        }
    
        .dataframe tbody tr th {
            vertical-align: top;
        }
    
        .dataframe thead th {
            text-align: right;
        }
    </style>
    <table border="1" class="dataframe">
      <thead>
        <tr style="text-align: right;">
          <th></th>
          <th>State</th>
          <th>City</th>
          <th>Order Date</th>
          <th>Restaurant Name</th>
          <th>Location</th>
          <th>Category</th>
          <th>Dish Name</th>
          <th>Price (INR)</th>
          <th>Rating</th>
          <th>Rating Count</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th>197425</th>
          <td>Sikkim</td>
          <td>Gangtok</td>
          <td>2025-01-25</td>
          <td>Mama's Kitchen</td>
          <td>Gangtok</td>
          <td>Momos</td>
          <td>Soya cheese chilli momo&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ...</td>
          <td>112.0</td>
          <td>4.4</td>
          <td>0</td>
        </tr>
        <tr>
          <th>197426</th>
          <td>Sikkim</td>
          <td>Gangtok</td>
          <td>2025-07-02</td>
          <td>Mama's Kitchen</td>
          <td>Gangtok</td>
          <td>Momos</td>
          <td>Kurkure momo fried&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...</td>
          <td>140.0</td>
          <td>4.4</td>
          <td>0</td>
        </tr>
        <tr>
          <th>197427</th>
          <td>Sikkim</td>
          <td>Gangtok</td>
          <td>2025-03-25</td>
          <td>Mama's Kitchen</td>
          <td>Gangtok</td>
          <td>Momos</td>
          <td>Chilli cheese momo</td>
          <td>126.0</td>
          <td>4.4</td>
          <td>0</td>
        </tr>
        <tr>
          <th>197428</th>
          <td>Sikkim</td>
          <td>Gangtok</td>
          <td>2025-03-26</td>
          <td>Mama's Kitchen</td>
          <td>Gangtok</td>
          <td>Momos</td>
          <td>Veg Momos (8 Pc)</td>
          <td>85.0</td>
          <td>4.4</td>
          <td>0</td>
        </tr>
        <tr>
          <th>197429</th>
          <td>Sikkim</td>
          <td>Gangtok</td>
          <td>2025-03-27</td>
          <td>Mama's Kitchen</td>
          <td>Gangtok</td>
          <td>Momos</td>
          <td>Soya Momo</td>
          <td>100.0</td>
          <td>4.4</td>
          <td>0</td>
        </tr>
      </tbody>
    </table>
    </div>



.. code:: ipython3

    df.shape(0)


::


    ---------------------------------------------------------------------------

    TypeError                                 Traceback (most recent call last)

    Cell In[24], line 1
    ----> 1 df.shape(0)
    

    TypeError: 'tuple' object is not callable


Metadata
~~~~~~~~

.. code:: ipython3

    print("No of rows:",df.shape[0])


.. parsed-literal::

    No of rows: 197430
    

.. code:: ipython3

    print("No of Fields:",df.shape[1])


.. parsed-literal::

    No of Fields: 10
    

.. code:: ipython3

    df.info




.. parsed-literal::

    <bound method DataFrame.info of             State       City Order Date           Restaurant Name  \
    0       Karnataka  Bengaluru 2025-06-29  Anand Sweets & Savouries   
    1       Karnataka  Bengaluru 2025-04-03     Srinidhi Sagar Deluxe   
    2       Karnataka  Bengaluru 2025-01-15     Srinidhi Sagar Deluxe   
    3       Karnataka  Bengaluru 2025-04-17     Srinidhi Sagar Deluxe   
    4       Karnataka  Bengaluru 2025-03-13     Srinidhi Sagar Deluxe   
    ...           ...        ...        ...                       ...   
    197425     Sikkim    Gangtok 2025-01-25            Mama's Kitchen   
    197426     Sikkim    Gangtok 2025-07-02            Mama's Kitchen   
    197427     Sikkim    Gangtok 2025-03-25            Mama's Kitchen   
    197428     Sikkim    Gangtok 2025-03-26            Mama's Kitchen   
    197429     Sikkim    Gangtok 2025-03-27            Mama's Kitchen   
    
                        Location     Category  \
    0       Rajarajeshwari Nagar        Snack   
    1                    Kengeri  Recommended   
    2                    Kengeri  Recommended   
    3                    Kengeri  Recommended   
    4                    Kengeri  Recommended   
    ...                      ...          ...   
    197425               Gangtok        Momos   
    197426               Gangtok        Momos   
    197427               Gangtok        Momos   
    197428               Gangtok        Momos   
    197429               Gangtok        Momos   
    
                                                    Dish Name  Price (INR)  \
    0                                    Butter Murukku-200gm        133.9   
    1                                              Badam Milk         52.0   
    2                                          Chow Chow Bath        117.0   
    3                                             Kesari Bath         65.0   
    4                                              Mix Raitha        130.0   
    ...                                                   ...          ...   
    197425  Soya cheese chilli momo                       ...        112.0   
    197426  Kurkure momo fried                            ...        140.0   
    197427                                Chilli cheese momo         126.0   
    197428                                   Veg Momos (8 Pc)         85.0   
    197429                                          Soya Momo        100.0   
    
            Rating  Rating Count  
    0          4.0             0  
    1          4.5            25  
    2          4.7            48  
    3          4.6            65  
    4          4.0             0  
    ...        ...           ...  
    197425     4.4             0  
    197426     4.4             0  
    197427     4.4             0  
    197428     4.4             0  
    197429     4.4             0  
    
    [197430 rows x 10 columns]>



Data Types
~~~~~~~~~~

.. code:: ipython3

    df.dtypes




.. parsed-literal::

    State                         str
    City                          str
    Order Date         datetime64[us]
    Restaurant Name               str
    Location                      str
    Category                      str
    Dish Name                     str
    Price (INR)               float64
    Rating                    float64
    Rating Count                int64
    dtype: object



.. code:: ipython3

    df.describe()




.. raw:: html

    <div>
    <style scoped>
        .dataframe tbody tr th:only-of-type {
            vertical-align: middle;
        }
    
        .dataframe tbody tr th {
            vertical-align: top;
        }
    
        .dataframe thead th {
            text-align: right;
        }
    </style>
    <table border="1" class="dataframe">
      <thead>
        <tr style="text-align: right;">
          <th></th>
          <th>Order Date</th>
          <th>Price (INR)</th>
          <th>Rating</th>
          <th>Rating Count</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th>count</th>
          <td>197430</td>
          <td>197430.000000</td>
          <td>197430.000000</td>
          <td>197430.000000</td>
        </tr>
        <tr>
          <th>mean</th>
          <td>2025-05-01 19:41:20.996809</td>
          <td>268.512920</td>
          <td>4.341582</td>
          <td>28.321805</td>
        </tr>
        <tr>
          <th>min</th>
          <td>2025-01-01 00:00:00</td>
          <td>0.950000</td>
          <td>1.500000</td>
          <td>0.000000</td>
        </tr>
        <tr>
          <th>25%</th>
          <td>2025-03-01 00:00:00</td>
          <td>139.000000</td>
          <td>4.300000</td>
          <td>0.000000</td>
        </tr>
        <tr>
          <th>50%</th>
          <td>2025-05-02 00:00:00</td>
          <td>229.000000</td>
          <td>4.400000</td>
          <td>2.000000</td>
        </tr>
        <tr>
          <th>75%</th>
          <td>2025-07-01 00:00:00</td>
          <td>329.000000</td>
          <td>4.500000</td>
          <td>15.000000</td>
        </tr>
        <tr>
          <th>max</th>
          <td>2025-08-31 00:00:00</td>
          <td>8000.000000</td>
          <td>5.000000</td>
          <td>999.000000</td>
        </tr>
        <tr>
          <th>std</th>
          <td>NaN</td>
          <td>219.338363</td>
          <td>0.422585</td>
          <td>87.542593</td>
        </tr>
      </tbody>
    </table>
    </div>



KPI’s
=====

Total Sales
~~~~~~~~~~~

.. code:: ipython3

    df["Price (INR)"],sum()


::


    ---------------------------------------------------------------------------

    TypeError                                 Traceback (most recent call last)

    Cell In[32], line 1
    ----> 1 df["Price (INR)"],sum()
    

    TypeError: sum() takes at least 1 positional argument (0 given)


.. code:: ipython3

    Total_Sales = df["Price (INR)"].sum()
    print("Total Sales (INR):", round (Total_Sales,2))


.. parsed-literal::

    Total Sales (INR): 53012505.77
    

Average Rating
~~~~~~~~~~~~~~

.. code:: ipython3

    average_rating = df["Rating"].mean()
    print("Average_rating:", round (average_rating,1))


.. parsed-literal::

    Average_rating: 4.3
    

Average Order Value
~~~~~~~~~~~~~~~~~~~

.. code:: ipython3

    average_order_value = df["Price (INR)"].mean()
    print("average_order_value (INR):", round (average_order_value,2))


.. parsed-literal::

    average_order_value (INR): 268.51
    

Ratings Count
~~~~~~~~~~~~~

.. code:: ipython3

    Ratings_Count = df["Rating Count"].sum()
    print("Ratings_Count:", round(Ratings_Count,2))


.. parsed-literal::

    Ratings_Count: 5591574
    

Total Orders
~~~~~~~~~~~~

.. code:: ipython3

    total_orders = len(df)
    print("total_orders:", round (total_orders,2))
    


.. parsed-literal::

    total_orders: 197430
    

CHARTS Design
=============

Monthly Sales Trend
~~~~~~~~~~~~~~~~~~~

.. code:: ipython3

    df["Order Date"] = pd.to_datetime(df["Order Date"])
    
    df["YearMonth"] = df["Order Date"].dt.to_period("M").astype(str)
    
    monthly_revenue = df.groupby("YearMonth")["Price (INR)"].sum().reset_index()
    
    plt.figure()
    plt.plot(monthly_revenue["YearMonth"],monthly_revenue["Price (INR)"])
    plt.xticks(rotation=45)
    plt.xlabel("Month")
    plt.ylabel("Total Sales (INR)")
    plt.title("Monthly Sales Trend")
    plt.tight_layout()
    plt.show()
    



.. image:: output_28_0.png


Daily Sales Trends
==================

.. code:: ipython3

    df["DayName"] = pd.to_datetime(df["Order Date"]).dt.day_name()
    
    daily_revenue = (
        df.groupby("DayName")["Price (INR)"]
        .sum()
        .reindex(["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"])
    )
    plt.figure(figsize=(10,5))
    plt.bar(daily_revenue.index, daily_revenue.values)
    plt.title("Daily Revenue Trend (Mon-Sun)")
    plt.xlabel("Day")
    plt.ylabel("Revenue (INR)")
    plt.xticks(rotation=30)
    
    plt.show()



.. image:: output_30_0.png


Total sales by food type (VEG VS NON VEG)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code:: ipython3

    non_veg_keywords = [
        "chicken", "egg", "fish", "mutton",
        "prawn", "biryani", "kabab", "kebab", 
        "non-veg", "non veg"
    ]
    
    df["Food Category"] = np.where(
        df["Dish Name"].str.lower().str.contains("|".join(non_veg_keywords), na=False),
        "Non-Veg",
        "Veg"
    )

.. code:: ipython3

    food_revenue = (
        df.groupby("Food Category")["Price (INR)"]
        .sum()
        .reset_index()
    )

.. code:: ipython3

    fig = px.pie(
    food_revenue,
    values="Price (INR)",
    names="Food Category",
    hole=0.5,
    title= "Revenue Contribution: Veg vs Non-Veg",
    )
    
    fig.update_traces(
        textinfo="percent+label",
        pull=[0.05,0]
    )
    
    fig.update_layout(
        height=500,
        margin=dict(t=60, b=40, l=40, r=40)
    )
    
    fig.show()



.. image:: output_34_0.png


Total sales by State
~~~~~~~~~~~~~~~~~~~~

.. code:: ipython3

    fig = px.bar(
        df.groupby("State", as_index=False)["Price (INR)"].sum()
        .sort_values("Price (INR)", ascending=False),
        x="Price (INR)",
        y="State",
        orientation="h",
        title ="Revenue by State (INR)"
        )
    
    fig.update_layout(height=600, yaxis=dict(autorange="reversed"))
    fig.show()



.. image:: output_36_0.png


Quarterly Performance Summary
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code:: ipython3

    df["Order_Date"] = pd.to_datetime(df["Order Date"])
    df["Quarter"] = df["Order_Date"].dt.to_period("Q").astype(str)
    quarterly_summary = (
    df.groupby("Quarter", as_index=False)
    .agg(
    Total_Sales= ("Price (INR)", "sum"),
    Avg_Rating=("Rating", "mean"),
    Total_Orders=("Order_Date", "count")
    )
    .sort_values("Quarter")
    )
    quarterly_summary["Total_Sales"] = quarterly_summary["Total_Sales"].round(0)
    quarterly_summary["Avg_Rating"] = quarterly_summary["Avg_Rating"].round(2)
    
    quarterly_summary




.. raw:: html

    <div>
    <style scoped>
        .dataframe tbody tr th:only-of-type {
            vertical-align: middle;
        }
    
        .dataframe tbody tr th {
            vertical-align: top;
        }
    
        .dataframe thead th {
            text-align: right;
        }
    </style>
    <table border="1" class="dataframe">
      <thead>
        <tr style="text-align: right;">
          <th></th>
          <th>Quarter</th>
          <th>Total_Sales</th>
          <th>Avg_Rating</th>
          <th>Total_Orders</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th>0</th>
          <td>2025Q1</td>
          <td>19667822.0</td>
          <td>4.34</td>
          <td>73096</td>
        </tr>
        <tr>
          <th>1</th>
          <td>2025Q2</td>
          <td>19902257.0</td>
          <td>4.34</td>
          <td>74163</td>
        </tr>
        <tr>
          <th>2</th>
          <td>2025Q3</td>
          <td>13442427.0</td>
          <td>4.34</td>
          <td>50171</td>
        </tr>
      </tbody>
    </table>
    </div>



Top 5 Cities by Sales
~~~~~~~~~~~~~~~~~~~~~

.. code:: ipython3

    top_5_cities = (
        df.groupby("City")["Price (INR)"]
        .sum()
        .nlargest(5)
        .sort_values()
        .reset_index()
    )
    
    fig = px.bar(
        top_5_cities,
        x="Price (INR)",
        y="City",
        orientation="h",
        title="Top 5 Cities by Sales (INR)",
        color_discrete_sequence=["red"]
    )
    fig.show()



.. image:: output_40_0.png



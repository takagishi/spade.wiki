# プログラミング課題_WEEK1
python の　pandasを使ったデータ操作演習

***

##### 1.
```
Print the shape of the loaded dataframes and use df.head function
to print several rows. Examine the features you are given.
```
答え:
> 'transactions'  
> (2935849, 6)  
> date	date_block_num	shop_id	item_id	item_price	item_cnt_day  
> 0	02.01.2013	0	59	22154	999.00	1.0  
> 1	03.01.2013	0	25	2552	899.00	1.0  
> 2	05.01.2013	0	25	2552	899.00	-1.0  
> 3	06.01.2013	0	25	2554	1709.05	1.0  
> 4	15.01.2013	0	25	2555	1099.00	1.0  
> 'items'  
> (22170, 3)  
> item_name	item_id	item_category_id  
> 0	! ВО ВЛАСТИ НАВАЖДЕНИЯ (ПЛАСТ.) D	0	40  
> 1	!ABBYY FineReader 12 Professional Edition Full...	1	76  
> 2	***В ЛУЧАХ СЛАВЫ (UNV) D	2	40  
> 3	***ГОЛУБАЯ ВОЛНА (Univ) D	3	40  
> 4	***КОРОБКА (СТЕКЛО) D	4	40  
> 'item_categories'  
> (84, 2)  
> item_category_name	item_category_id  
> 0	PC - Гарнитуры/Наушники	0  
> 1	Аксессуары - PS2	1  
> 2	Аксессуары - PS3	2  
> 3	Аксессуары - PS4	3  
> 4	Аксессуары - PSP	4  
> 'shops'  
> (60, 2)  
> shop_name	shop_id  
> 0	!Якутск Орджоникидзе, 56 фран	0  
> 1	!Якутск ТЦ "Центральный" фран	1  
> 2	Адыгея ТЦ "Мега"	2  
> 3	Балашиха ТРК "Октябрь-Киномир"	3  
> 4	Волжский ТЦ "Волга Молл"	4  

***

##### 2.
```
What was the maximum total revenue among all the shops in September, 2014?
Hereinafter revenue refers to total sales minus value of goods returned.
```
Hints:
```
Sometimes items are returned, find such examples in the dataset.
It is handy to split date field into [day, month, year] components and use df.year == 14 and df.month == 9
in order to select target subset of dates.
You may work with date feature as with srings, or you may first convert it to pd.datetime type with 
pd.to_datetime function, but do not forget to set correct format argument
```
答え:
> 7982852.199999956

***

##### 3.
```
What item category generated the highest revenue in summer 2014?
Submit id of the category found.
Here we call "summer" the period from June to August.
```
Hints:
```
Note, that for an object x of type pd.Series: x.argmax() returns index of the maximum element. 
pd.Series can have non-trivial index (not [1, 2, 3, ... ]).
```
答え：
> item_category_id          20.00  
> total_revenue       32157302.43  

***

##### 4.
```
How many items are there, such that their price stays constant (to the best of our knowledge)
during the whole period of time?
Let's assume, that the items are returned for the same price as they had been sold.
```
答え：
> 5926

***
```
Remember, the data can sometimes be noisy.
What was the variance of the number of sold items per day sequence for 
the shop with shop_id = 25 in December, 2014?
Fill total_num_items_sold and days arrays, and plot the sequence with the code below.
Then compute variance. Remember, there can be differences in how you
normalize variance (biased or unbiased estimate, see link). 
Compute unbiased estimate (use the right value for ddof argument in pd.var or np.var).
```
答え：
![サンプルプロット](https://github.com/takagishi/spade/blob/master/wiki/cousera/week1_program_plot.png)
>不偏分散（または標本不偏分散という）: 117167.70229885059  
>標本統計量:113262.11222222223  

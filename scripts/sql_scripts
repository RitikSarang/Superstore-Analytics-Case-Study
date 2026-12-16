use superstore_bronze;

#BUSINESS QUESTION 1 - First Discovery – Are All Products Actually Profitable?

#Below are the products where profit margin is low and dicount is higher
select category,sub_category,round(sum(profit)/sum(sales)*100,2) as Profit_Margin,sum(quantity) as sold_qty,round(100*avg(discount),2) as avg_discount from products as pd
join sales as sl
on pd.product_id=sl.product_id
group by 1,2
having round(sum(profit)/sum(sales)*100,2)<2
order by avg_discount desc;



#BUSINESS QUESTION 2 - Which Sub-Categories Were Performing Well?
/*
1.Labels
2.Paper
3.Envelopes
4.Copiers
5.Fasteners
*/

#Category wise high margin
select category,sub_category,round(sum(profit)/sum(sales)*100,2) as Profit_Margin from products as pd
join sales as sl
on pd.product_id=sl.product_id
group by 1,2
having round(sum(profit)/sum(sales)*100,2)>2
order by profit_margin desc
limit 5;

#BUSINESS QUESTION 3 - Regional Investigation – Where Is the Business Losing Profitability?

select region,round(sum(profit)/sum(sales)*100,2) as Profit_Margin,format(sum(sales),2) as total_sales,format(sum(quantity),0) as total_qty,round(100*avg(discount),2) as avg_discount,
format(sum(profit),2) as total_profit from geography as gg
join sales as sl
on gg.geo_id=sl.geo_id
group by 1 
order by profit_margin;

/*Business - The Major Business Question – Why Did Profitability Change in 2017?*/

with cte as (
select Year(order_date) as years,round(sum(profit)/sum(sales)*100,2) as Profit_Margin,sum(sales) as total_sales,sum(quantity) as total_qty,round(100*avg(discount),2) as avg_discount,
sum(profit) as total_profit
from sales as sl
join orders as o
on sl.order_id=o.order_id
join geography as g
on g.geo_id=sl.geo_id and g.region in ('east', 'west')
group by 1
order by years)
, temp as (
select *,
lag(total_sales) over(order by years) as prev_sales,
lag(total_qty) over(order by years) as prev_order_volume
from cte)

select *,round((total_sales-prev_sales)/prev_sales*100,1) as sales_growth,
round((total_qty-prev_order_volume)/prev_order_volume*100,1) as orders_growth from temp;


/*
select region,category,sub_category,sales,quantity,profit,discount,
order_date,ship_date,ship_mode 
from geography as gg
join sales as sl
on gg.geo_id=sl.geo_id and gg.region in ('central','south')
join products as pd
on pd.product_id=sl.product_id 
join orders as ord
on ord.order_id=sl.order_id;


select segment,category,sub_category,round(sum(profit)/sum(sales)*100,2) as Profit_Margin,format(sum(sales),2) as total_sales,format(sum(quantity),0) as total_qty,round(100*avg(discount),2) as avg_discount,
format(sum(profit),2) as total_profit
from geography as gg
join sales as sl
on gg.geo_id=sl.geo_id and gg.region in ('central')
join products as pd
on pd.product_id=sl.product_id and pd.category in ('furniture') 
join orders as ord
on ord.order_id=sl.order_id
join customers as c
on c.customer_id=sl.customer_id
group by 1,2,3;*/


/*
select segment,category,sub_category,round(sum(profit)/sum(sales)*100,2) as Profit_Margin,format(sum(sales),2) as total_sales,format(sum(quantity),0) as total_qty,round(100*avg(discount),2) as avg_discount,
format(sum(profit),2) as total_profit
from geography as gg
join sales as sl
on gg.geo_id=sl.geo_id and gg.region in ('east')
join products as pd
on pd.product_id=sl.product_id and pd.category in ('furniture') 
join orders as ord
on ord.order_id=sl.order_id
join customers as c
on c.customer_id=sl.customer_id
group by 1,2,3
order by total_qty desc;*/


/*
#Business case study - Sales increased by 20.4% from 2016 to 2017, but profit margin declined from 13.43% to 12.74%. Management wants to understand why profitability did not keep pace with sales growth.
is this any regional prob? Or heavy discounting?
Sales ↑ 20.4%
Orders ↑ 26.8%
Profit ↑ 14.2%

But

Profit Margin ↓ 0.69%

Hypo
1. The company sold a lot more low-margin or loss-making products in 2017.
2. 

Analsysis
1.Through analysis we can see the we can margin droppped specifically in central and south region whereas east and west has margin proper growth
2.Furhture drilling we found that Office Supplies -Binders and furnirure tables are high selling yet discount provided is high

Who are contributing loss
1.As compared to 2016 in 2017 we have sold 91 less furnishing with 1.11% hihger discount
2.Due to increase in discount of 5.71% we are loss making for tables. Although we have sold prods in same qty.
3.Office Supplies - Binders is a loss making product can be discontinue as although we sold 298 units more this 2017 yaer
with almost same discount price as last year we are loss making in this.
4.In technology mahcines we can reduce the discount price to adjust the loss making.

Furnishings
Year	Sales	Discount	Profit Margin	Profit
2016	10,498	26.55%	-2.89%	-304
2017	8,460	27.66%	-8.87%	-751

Already loss-making and became worse.

Tables
Year	Sales	Discount	Profit Margin	Profit
2016	26,421	22.66%	1.26%	332
2017	24,696	28.37%	-23.33%	-5,762

🔥 This is huge.

Discount increased:

22.66% → 28.37%
(+5.7%)

Profit:

+332 → -5762
 

This is probably one of your major drivers.

Binders
Year	Sales	Qty	Discount	Profit
2016	18,169	581	45.10%	3,537
2017	32,249	879	44.29%	-3,551

This is even more interesting.

Sales increased:
18k → 32k

Quantity increased:
581 → 879

Discount slightly decreased.
Yet profit turned negative.
That means discount is NOT the whole story.
Something about the product mix inside Binders is causing losses.

Machines
Year	Sales	Discount	Profit
2016	15,897	27.78%	4,365
2017	15,939	33.64%	-3,236

Sales unchanged.
Discount increased:
27.78 → 33.64
 

Profit flipped positive to negative.
Very likely discount-driven.

What I would conclude

I would NOT say:
Low sales products sold in bulk caused the issue.
Your data doesn't fully support that yet.

Instead I would say:
The decline in overall profitability during 2017 was driven by specific sub-categories that became significantly less profitable. Tables, Machines, Furnishings, and Binders collectively shifted from generating profit to generating losses. While sales and order volumes increased, higher discounting in some categories and a growing share of low-margin products resulted in margin erosion and reduced profitability.
This conclusion is directly supported by the numbers.

Strong Portfolio Case Study Title
"Why Did Profit Margin Decline Despite Growing Sales in 2017?"

Recommendations
1.Reduce discounting on Tables and Machines.
2.Review pricing strategy for Binders.
3.Promote high-margin Technology products.
*/
/*USEFULL*/
select category,sub_category,round(sum(profit)/sum(sales)*100,2) as Profit_Margin,sum(sales) as total_sales,sum(quantity) as total_qty,round(100*avg(discount),2) as avg_discount,
sum(profit) as total_profit
from sales as sl
join geography as g
on sl.geo_id=g.geo_id and g.region in ('central','south')
join orders as o
on sl.order_id=o.order_id and Year(o.order_date)=2017
join products as p
on sl.product_id=p.product_id
group by 1,2
order by profit_margin
limit 4;


#Month and dow wise sales
/*
Key Insight:

Highest sales occur in November and December (holiday season)
Lowest sales occur in January and February
Day of week has minimal variation (sales are consistent Monday-Friday)
No significant spike on weekends
Recommendation:

Focus marketing spend in September-October to build pre-holiday momentum
Run promotions in January-February to boost slow months
Maintain consistent weekday staffing (no weekend surge)
*/
select month(order_date) as month_no,monthname(order_date) as months,format(sum(sales),2) as total_sales from sales as sl
join orders as o
on sl.order_id=o.order_id
group by 1,2
order by month_no;

select dayofweek(order_date) as DOW,DAYNAME(order_date) as day_of_week,format(avg(sales),2) as total_sales from sales as sl
join orders as o
on sl.order_id=o.order_id
group by 1,2
order by dayofweek(order_date)


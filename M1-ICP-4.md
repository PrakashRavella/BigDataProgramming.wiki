**Hive is a data warehousing system to store structured data on Hadoop file system and provides an easy query these data by execution Hadoop MapReduce plans. In this exercise we will learn basics of Hive QL.**

1.Create Hive Tables and Perform Queries for Use Case based on Petrol Data. 

We have Created the petrol table 

QUERIES

SELECT distributer_name,SUM(vol_OUT)  FROM  petrol GROUP  BY distributer_name;

1.![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/1.1.JPG)

2.SELECT distributer_id,vol_OUTFROM petrol order by vol_OUTdesclimit 10;
![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/1.2.JPG)

3.SELECT distributer_id,vol_OUTFROM petrol order by vol_OUTlimit 10;

![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/1.3.JPG)

4.List all distributors who have this difference, along with the year and the difference which they have in that year.

![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/1.4.JPG)

2.Create Hive Tables and Perform Queries for Use Case based on Olympics Data. See the Slides for details

we loaded the Olympic data 
![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/2%20File.JPG)

1.Using the dataset list the total number of medals won by each country in swimming.select country,SUM(total) from olympicwhere sport = “Swimming” GROUP BY country;

![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/2.1.JPG)

2.Display real life number of medals India won year wise.select year,SUM(total) from olympicwhere country = “India” GROUP BY year

![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/2.2.JPG)

Find the total number of medals each country won display the name along with total medals.select country,SUM(total) from olympicGROUP BY country;

![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/2.3.JPG)

Find the real life number of gold medals each country won.select country,SUM(gold) from olympicGROUP BY country;

![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/2.4.JPG)

Which country got medals for Shooting, year wise classification

![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/2.5.JPG)

**Bonus Question :**
In this i have created two tables 
![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/petrol%201.JPG)

and applied the select operation 

![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/Join%20Operation.JPG)

Second table 

![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/petrol%202.JPG)

We have applied the join operation for both tables 

![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/Join%20Operation.JPG)

The output is 
![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/join%20output.JPG)


We have applied the join operation and have selected only the ditributed name as shell 
select distinct p1.distributed_id,p1.distributor_name,p1.amt_out,p2.vol_in,p2.vol_out,p2.year FROM petrol1 p1 JOIN petrol2 p2 ON(p1.distributed_name="shell");

We have only selected shell customers 
![](https://github.com/PrakashRavella/BigDataProgramming/blob/master/M1%20ICP4/Documents/shell.JPG)

CREATE TABLE zomato (RestaurantID INT,RestaurantName STRING,Address STRING,Location STRING,City STRING,CountryCode INT,
Longitude INT, Latitude INT,Cuisines STRING,TableBooking STRING,OnlineDelivery STRING,DeliverNow STRING,OrderMenu STRING,
AverageCost INT,Currency STRING,PriceRange INT,AggregateRating STRING,RatingColor STRING,Rating STRING,Votes INT)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ‘,’ stored as textfile;

2) hadoop fs –copyFromLocal /home/user/data/weather/2012.txt --.xlxs

3)LOAD DATA INPATH ‘hdfs:/data/2012.txt’ INTO TABLE zomato;

a) Create a Hive Table including Complex Data Types
b.Use built-in functions in your queries
c.Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.). Use your innovation to think out of box.

## Queries:

This is to display the zomato table from Hive:

select * from zomato; 

* Query 1 :

select Cusines from zomato where City="Hyderabad" and Rating="Excellent";

* Query 2 :

select RestauantName from zomato where (select max(AggregateRating) from zomato where City="Bangalore");

* Query 3 :

select RestaurantName,Cuisine from Zomato where OnlineDelivery="yes" and Locality="Banjara Hills";

* Query 4:


solr dataset for zomato:

https://raw.githubusercontent.com/adityasomann/Big-Data-Programming/master/Labs/Lab%202/Question%202/Source/lab2%20sol.txt

Schema.xml:

https://github.com/adityasomann/Big-Data-Programming/blob/master/Labs/Lab%202/Question%202/Source/schema.xml



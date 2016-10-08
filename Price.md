```
Usage:
!price <itemName|itemId> [-c|--chart=<days>]

Description:
Gets the price for the given item name or id. Can also provide a chart of the 
item price history

Example:
!price "Abyssal whip" -c 31

The above command would get the current price of an Abyssal Whip and draw a chart
showing the price history over the last 31 days.

Options:
-c, --chart OPTIONAL INT
If provided will draw a chart displaying the price history for however many days
passed to this option.
```
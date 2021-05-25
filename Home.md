`KeyzLogo`

The wiki is pending ... loading ... 

## What is Mini-Keyz ?

## Data organization


***

## Variable naming pattern

We decided to use a specific variable naming pattern because of the several notions included in a variable. A variable can contain notions of name, frequency, amount, percentage on a certain amount, etc.  
<br>

In order to make our code more human-readable we use the following naming pattern:  
<br>
<p align="center"><b>typology_name_units</b></p>
<br>

* **typology** => matches our three types of financial flows which are house, credit, and fiscal  
* **name** => is the name of the financial flow  
* **units** => specifies in which unit(s) is the variable  
    * **amount:** in euros
    * **percentage:** in percentage, we do not specify the related variable on what it relies on though
    * **per_year:** yearly financial flow
    * **per_month:** monthly financial flow
<br>
<u>Some examples here:</u>

* **house_first_works_amount**
    * typology (house) => house financial flow
    * name (first_works) => potential works to be done when buying the house
    * unit(s) (amount) => in euros
* **credit_loan_interest_total_amount**
    * typology (credit) => credit financial flow
    * name (loan_interest) => interests paid on the loan
    * unit(s) (total_amount) => for all periods, in euros
<br>
This naming pattern will hopefully make our code more readable even if it makes variable name a bit longer. 
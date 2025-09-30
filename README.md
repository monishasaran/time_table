# Ex03 Time Table
# Date:29.09.2025
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TIME TABLE</title>
    <style>
        table{
            height:320px;
            width:470px;
            border:4px solid;
            background-color:aqua;
            text-align: center;
            margin: 60px;
            margin-right: 20px;

        }
        td{
            border:2px solid;
        }
        th{
            border:3px solid;
            background-color:plum;
        }
    </style>
<body>
    <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2025-09-26 190550.png" height="100" width="900" align="center">
    <h1>Slot Timetable - S.Monisha(25017984)</h1>
    <table cellpadding="10" cellspacing="2">
        <tr>
            <th>DAYS</th>
            <th>MONDAY</th>
            <th>TUESDAY</th>
            <th>WEDNESDAY</th>
            <th>THURSDAY</th>
            <th>FRIDAY</th>
            <th>SATURDAY</th>
        </tr>
        <tr>
            <th>8-10</th>
            <td>-</td>
            <td>web</td>
            <td>-</td>
            <td>C prg</td>
            <td>P.S</td>
            <td>web</td>
        </tr>
        <tr>
            <th>10-12</th>
            <td>web</td>
            <td> - </td>
            <td colspan="2">C prg</td>
            <td>-</td>
            <td>C prg</td>
        </tr>
        <tr>
            <th>12-1</th>
            <td colspan="6"> L U N C H  </td>
        </tr>
        <tr>
            <th>1-3</th>
            <td>P.S</td>
            <td>web</td>
            <td>-</td>
            <td>P.S</td>
            <td>web</td>
            <td colspan="2">P.S</td>
        </tr>
        <tr>
            <th>3-5</th>
            <td>-</td>
            <td>P.S</td>
            <td>C prg</td>
            <td colspan="2">-</td>
            <td>P.S</td>
            
        </tr>
    </table>
        
     <table>

        <th>S.NO</th>
        <th >SUBJECT CODE</th>
        <th>SUBJECT NAME</th>
        </tr>
        <tr>
            <td>1</td>
            <td>19AI414</td>
            <td>Fundamental of Web Application Development </td>
        </tr>
        <tr>
            <td>2</td>
            <td>19AI304</td>
            <td>Fundamental of C Programming</td>
        </tr>
        <tr>
            <td>3</td>
            <td>19EN105</td>
            <td>Public Speaking</td>
        </tr>
    </table>
    </body>
</head>
</html>







```
# OUTPUT
![alt text](<Screenshot 2025-09-29 180335.png>)
# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.

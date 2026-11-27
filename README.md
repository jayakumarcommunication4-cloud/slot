# Ex02 Time Table
## Date:17.11.2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<html>
    <head>
        <title>student time table</title>
    </head>
    <body>
        <img src="logo.png" width="850">
        <br><br>
        <h1 align="center"><b>SLOT TIMETABLE-JAYAKUMAR (26019389) </b></h1>
         <table border="1" align="center" cellpadding="7" cellspacing="2">
           <tr bgcolor="green" style="color:pink;">
              <th>Time</th>
              <th>Monday</th>
              <th>Tuesday</th>
              <th>wednesday</th>
              <th>Thursday</th>
              <th>Friday</th>
              <th>Saturday</th>
           </tr>

           <tr bgcolor="blue">
              <td bgcolor="green" style="color:pink;">8:00-9:30 a.m</td>
              <td>PYTHON</td>
              <td>PYTHON</td>
              <td>PYTHON</td>
              <td>DE</td>
              <td>FREE</td>
              <td>PS</td>
           </tr>

           <tr bgcolor="blue">
              <td bgcolor="green" style="color:pink;">9:45-11:14 a.m</td>
              <td>DE</td>
              <td>web</td>
              <td>free slot</td>
              <td>JAPANESE</td>
              <td>web</td>
              <td>FREE SLOT</td>
           </tr>

           <tr bgcolor="blue">
            <td bgcolor="green" style="color: pink;">11:30-12:15 p.m</td>
            <th colspan="1">Mentor meet </th>
            <td>free slot</td>
            <th colspan="4">Mentor meet</th>
           </tr>

           <tr bgcolor="blue">
           <tr bgcolor="">
            <td bgcolor="green" style="color:pink;">12:15-1:00 p.m</td>
            <th colspan="6">Lunch</th>
           </tr>
            
           <tr bgcolor="blue">
           <tr bgcolor="">
               <td bgcolor="green" style="color:pink;">1:15-2:45 p.m</td>
               <td>web</td>
               <td>EMPD</td>
               <td>free slot</td>
               <td>PS</td>
               <td>FREE SLOT </td>
               <td>JAPANESE</td>
           </tr>
           
           <tr bgcolor="blue">
           <tr bgcolor="" >
               <td bgcolor="green" style="color:pink;">3:00-4:30 p.m</td>
               <td>free slot</td>
               <td>free slot</td>
               <td>EMPD</td>
               <td>free slot</td>
               <td>free slot</td>
               <td>JAPANESE</td>
            </tr>   
            
        </table><br><br>
        
        
         <table border="1" align="center" cellpadding="10" cellspacing="0">
            <tr>
                <th>S.No</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
            </tr>

            <tr>
                <td>1</td>
                <td>19EE404td</td>
                <td>digital electronics(DE)</td>
            </tr>
            
            <tr>
                <td>2</td>
                <td>19AI301</td>
                <td>Python Programming (python)</td>
            </tr>

            <tr>
                <td>3</td>
                <td>19AI414</td>
                <td>Fundementals of web application development (web)</td>
            </tr>

            <tr>
                <td>4</td>
                <td>19AI303</td>
                <td>engineering mechanics and product development(EMPD)<td>
            </tr>

            <tr>
                <td>5</td>
                <td>19GE624</td>
                <td>JAPANESE N5</td>
            </tr>

            <tr>
                <td>6</td>
                <td>19EN105</td>
                <td>public speaking(PS)<td>
            </tr>

            
            </tr>
        </table>    
    </body>
</html>

```

## OUTPUT
![alt text](<jayakumar/freefire/static/Screenshot (79).png>)
## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.

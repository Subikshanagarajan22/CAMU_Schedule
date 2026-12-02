# Ex08 CAMU Schedule using Bootstrap
## Date:02.12.2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
    <head>
        <title>My time table</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        
        <table class ="table">
            <caption><b>SLOT TIME TABLE-SUBIKSHA MN(26019133)</b></caption><br><br>
            <tr class = "bg-primary">
                <th>Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
            <tr class="bg-danger" align="center">
                <td class = "bg-primary"><b>8.00 - 9.30</b></td>
                <td class="bg-success"colspan="2" align="center">FREE SLOT</td>
                <td>FWAD</td>
                <td>CE</td>
                <td>STAT</td>
                <td>PYTHON</td>
            </tr>
            <tr class="bg-danger" align="center">
                <td class = "bg-primary"><b>9.45 - 11.15</b></td>
                <td>FWAD</td>
                <td class="bg-success" colspan="2" align="center">FREE SLOT</td>
                <td>STAT</td>
                <td class="bg-success">FREE SLOT</td>
                <td>EDM</td>
            </tr>
            <tr class="bg-info" align="center">
                <td class = "bg-primary"><b>11.15 - 1.15</b></td>
                <td colspan="6" align="center">LUNCH</td>
            </tr>
            <tr class="bg-danger" align="center">
                <td class = "bg-primary"><b>1.15 - 2.45</b></td>
                <td class="bg-success">FREE SLOT</td>
                <td>FWAD</td>
                <td class="bg-success">FREE SLOT</td>
                <td colspan="2" align="center">JAP</td>
                <td>CE</td>
            </tr>
            <tr class="bg-danger" align ="center">
                <td class = "bg-primary"><b>3.00 - 4.30</b></td>
                <td>EMPD</td>
                <td>EDM</td>
                <td>PYTHON</td>
                <td class="bg-success">FREE SLOT</td>
                <td>PYTHON</td>
                <td>EMPD</td>
            </tr>
            <table border="1" cellspacing="5" cellpadding="10" align="center">
            <tr align="center">
                <th>S.NO.</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
            </tr>
            <tr align="center">
                <td>1.</td>
                <td>19AI414</td>
                <td>Fundamentals of Web Application Development(FWAD)</td>
            </tr>
            <tr align="center">
                <td>2.</td>
                <td>19GE624</td>
                <td>Japanese(JAP)</td>
            </tr>
            <tr align="center">
                <td>3.</td>
                <td>19AI301</td>
                <td>Python Programming(PYTHON)</td>
            </tr>
            <tr align="center">
                <td>4.</td>
                <td>19EN101</td>
                <td>Communicative English(CE)</td>
            </tr>
            <tr align="center">
                <td>5.</td>
                <td>19MA211</td>
                <td>Statistics and Numerical Methods(STAT)</td>
            </tr>
            <tr align="center">
                <td>6.</td>
                <td>19AI302</td>
                <td>Engineering Design and Modelling(EDM)</td>
            </tr>
            <tr align="center">
                <td>7.</td>
                <td>19AI303</td>
                <td>Engineering Mechanics and Product Development(EMPD)</td>
            </tr>
            
        </table>
    </body>
</html>

```


## OUTPUT:
![alt text](image.png)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.

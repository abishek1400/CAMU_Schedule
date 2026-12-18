# Ex08 CAMU Schedule using Bootstrap
## Date:18-12-2026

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
    <title>Document</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>
    <center>
        
        
        <h1>CLASS TIME TABLE - ABISHEK KUMAR S (26016424)</h1>
        <table class="table">
            <tr class="warning">
                <th>Day/Time</th>
                <th>M0NDAY</th>
                <th>TUESDAY</th>
                <th>WEDNESDAY</th>
                <th>THURSDAY</th>
                <th>FRIDAY</th>
                <th>SATURDAY</th>
            </tr>
            <tr class="success">
                <td >08:00-9:30</td>
                <td colspan="3" style="text-align: center;">PY</td>
                <td style="text-align: center;">CA</td>
                <td  colspan="2" style="text-align: center;">MFAI</td>
                
            </tr>
            <tr class="warning">
                <td class="success">9:45-11:15</td>
                <td style="text-align: center;">MFAI</td>
                <td style="text-align: center;">CA</td>
                <td colspan="3" style="text-align: center;">FREE SLOT</td>
                <td style="text-align: center;">FWAP</td>
            </tr>
            <tr class="success">
                <td>11:30-12:15</td>
                <td style="text-align: center;">FREE SLOT</td>
                <td style="text-align: center;">SCOFT </td>
                <td colspan="4" style="text-align: center;">FREE SLOT</td>
              
              
            </tr>
            <tr class="warning" >
                <td>12:15-01:00</td>
                <td style="text-align: center;">SCOFT </td>
                <td style="text-align: center;">FREE SLOT</td>
                <td style="text-align: center;">SCOFT </td>       
                <td style="text-align: center;">FREE SLOT</td>
                <td style="text-align: center;">SCOFT </td>   
                <td style="text-align: center;">FREE SLOT</td>
            </tr>
            <tr class="success ">
                <td >01:15-02:45</td>
                <td colspan="4" style="text-align: center;">FREE SLOT</td>
              
                <td colspan="2" style="text-align: center;">FWAP</td>
            
            
            </tr>
            <tr class="warning">
                <td class="success">03:00-04:30</td>
                <td colspan="2" style="text-align: center;">FREE SLOT</td>
                <td style="text-align: center;">BEE</td>
                <td style="text-align: center;">CDS</td>
                <td colspan="2" style="text-align: center;">EDM</td>   
             
            </tr>
        </table>
           
           
           
           
            <br>
            <br>


        <h2>SUBJECT CODE AND NAME</h2>
        <table class="table" >
           <tr class="success">
                <th class="warning" >S.NO.</th>
                <th class="warning" > SUBJECT CODE</th>
                <th class="warning" >SUBJECT NAME</th>

            </tr>
            <tr class="warning"> 
                <td >1</td>
                <td>19AI301</td>
                <td>PYTHON PROGRAMMING</td>
            </tr>
            <tr class="success">
                <td     >2</td>
                <td>19MA220</td>
                <td>MATHEMATICS FOR ARTIFICIAL INTELLIGENCE</td>
            </tr>
            <tr class="warning">
                <td    >3</td>
                <td>ECA</td>
                <td>SCOFT-M-SCOFT MENTOR MEET</td>
            </tr>
            <tr class="success">
                <td >4</td>
                <td>19CS305</td>
                <td>COMPUTER ARCHITECTURE</td>
            </tr>
            <tr class="warning">
                <td  >5</td>
                <td>19EE305</td>
                <td>ELECTRICAL ELECTRONICS AND MEASUREMENT ENGINEERING</td>
            </tr>
            <tr class="success">
                <td >6</td>
                <td>19EY708</td>
                <td>CAREER DEVELOPMENT SKILL</td>
            </tr>
            <tr class="warning">
                <td  >7</td>
                <td>19AI414</td>
                <td>FUNDAMETALS OF WEB APPLICATION DEVELOPMENT</td>
            </tr>
            <tr class="success">
                <td >8</td>
                <td>19AI302</td>
                <td>ENGINEERING DESIGN AND MODELLING</td>
            </tr>
            
           
        </table>
    </center>
</body>
</html>

```


## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.

# Ex08 CAMU Schedule using Bootstrap
## Date: 30-11-2026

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
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>CAMU - SCHEDULE</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
    body { background-color: #ffffff; font-family: Arial, sans-serif; font-size: 13px; }
     h2 { color: #1565b0; text-align: center; margin: 12px 0 8px; font-size: 22px; font-weight: 400; }
    .table { margin-bottom: 0; font-size: 13px; }
    .table thead th { background-color: #1565b0; color: #ffffff; font-size: 13px; }
    .table td, .table th { padding: 4px 10px; }
    footer { background-color: #1f2937; color: #cbd5e1; text-align: center; padding: 6px; font-size: 12px; margin-top: 10px; }

    </style>
</head>
<body>
<div class="container-fluid px-4">

    <h2>SLOT TIMETABLE - KANISHKA M (26006227)</h2>

    <div class="table-responsive">
        <table class="table table-striped table-hover">
            <thead>
                <tr>
                    <th>DAY / TIME</th>
                    <th>8:00 TO 9:30</th>
                    <th>9:45 TO 11:15</th>
                    <th>11:30 TO 12:15</th>
                    <th>12:30 TO 1:00</th>
                    <th>1:15 TO 2:45</th>
                    <th>3:00 TO 4:30</th>
                </tr>
            </thead>
            <tbody>
                <tr><th>MONDAY</th><td>FWAD</td><td>PP</td><td>MENTOR MEET</td><td>LUNCH</td><td>FREE SLOT</td><td>FREE SLOT</td></tr>
                <tr><th>TUESDAY</th><td>FWAD</td><td>EDM</td><td>MENTOR MEET</td><td>LUNCH</td><td>FCC</td><td>FREE SLOT</td></tr>
                <tr><th>WEDNESDAY</th><td>PP</td><td>FREE SLOT</td><td>MENTOR MEET</td><td>LUNCH</td><td>FREE SLOT</td><td>FREE SLOT</td></tr>
                <tr><th>THURSDAY</th><td>PP</td><td>CA</td><td>MENTOR MEET</td><td>LUNCH</td><td>FCC</td><td>EDM</td></tr>
                <tr><th>FRIDAY</th><td>CDS</td><td>FREE SLOT</td><td>MENTOR MEET</td><td>LUNCH</td><td>FREE SLOT</td><td>FREE SLOT</td></tr>
                <tr><th>SATURDAY</th><td>CA</td><td>BEEE</td><td>MENTOR MEET</td><td>LUNCH</td><td>FWAD</td><td>FREE SLOT</td></tr>
            </tbody>
        </table>
    </div>

    <h2>SUBJECT DETAILS</h2>

    <div class="table-responsive">
        <table class="table table-striped table-hover">
            <thead>
                <tr>
                    <th>S.NO</th>
                    <th>SUBJECT CODE</th>
                    <th>SUBJECT NAME</th>
                </tr>
            </thead>
            <tbody>
                <tr><td>1</td><td>19AI414</td><td>Fundamentals of Web Application Development (FWAD)</td></tr>
                <tr><td>2</td><td>19AI301</td><td>Python Programming (PP)</td></tr>
                <tr><td>3</td><td>19AI302</td><td>Engineering Design and Modelling (EDM)</td></tr>
                <tr><td>4</td><td>19CS547</td><td>Fundamentals of CryptoCurrency (FCC)</td></tr>
                <tr><td>5</td><td>19CS305</td><td>Computer Architecture (CA)</td></tr>
                <tr><td>6</td><td>19EE305</td><td>Basic Electrical, Electronics and Measurement Engineering (BEEE)</td></tr>
                <tr><td>7</td><td>19EY708</td><td>Career Development Skills (CDS)</td></tr>
            </tbody>
        </table>
    </div>

</div>

<footer>Designed by KANISHKA M | B.E(CSE)</footer>
</body>
</html>
```
## OUTPUT:
<img width="1906" height="823" alt="CAMU TT" src="https://github.com/user-attachments/assets/8bf869f2-b71e-40da-ae5e-f8720b866de9" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.

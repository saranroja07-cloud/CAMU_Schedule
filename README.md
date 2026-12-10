# Ex08 CAMU Schedule using Bootstrap
## Date: 26.11.2026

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
~~~
index.html


<!DOCTYPE html>
<html>
<head>
    <title>CAMU Schedule</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body>

<nav class="navbar navbar-dark bg-primary">
    <div class="container">
        <a class="navbar-brand">CAMU Schedule</a>
    </div>
</nav>

<div class="container mt-4">

    <h2 class="text-center mb-4">Class Timetable</h2>

    <div class="table-responsive">
        <table class="table table-bordered table-striped table-hover text-center">

            <thead class="table-dark">
                <tr>
                    <th>Day/Time</th>
                    <th>Monday</th>
                    <th>Tuesday</th>
                    <th>Wednesday</th>
                    <th>Thursday</th>
                    <th>Friday</th>
                    <th>Saturday</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <th>8:00-9:30</th>
                    <td>Python Programming</td>
                    <td>Python Programming</td>
                    <td>Python Programming</td>
                    <td>Digital Electronics</td>
                    <td>Statistics and Numerical Methods</td>
                    <td>Cyber Law and Compliance</td>
                </tr>

                <tr>
                    <th>9:45-11:15</th>
                    <td>Digital Electronics</td>
                    <td>Fundamentals of Web Application Development</td>
                    <td>Free Slot</td>
                    <td>Statistics and Numerical Methods</td>
                    <td>Free Slot</td>
                    <td>Career Development Skills</td>
                </tr>

                <tr>
                    <th>11:30-12:15</th>
                    <td colspan="6">MENTOR MEET</td>
                </tr>

                <tr>
                    <th>12:15-1:15</th>
                    <td colspan="6">LUNCH</td>
                </tr>

                <tr>
                    <th>1:15-2:45</th>
                    <td>Free Slot</td>
                    <td>Fundamentals of Web Application Development</td>
                    <td>Free Slot</td>
                    <td>Cyber Law and Compliance</td>
                    <td>Free Slot</td>
                    <td>Basic Electrical Electronics and Measurement Engineering</td>
                </tr>

                <tr>
                    <th>3:00-4:30</th>
                    <td>Free Slot</td>
                    <td>Free Slot</td>
                    <td>Fundamentals of Web Application Development</td>
                    <td>Free Slot</td>
                    <td>Free Slot</td>
                    <td>Free Slot</td>
                </tr>
            </tbody>

        </table>
    </div>

</div>

<footer class="bg-primary text-white text-center p-3">
    Created by Saravanan Mani
</footer>

</body>
</html>

~~~

## OUTPUT:

![alt text](<Screenshot 2026-12-09 205916.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.

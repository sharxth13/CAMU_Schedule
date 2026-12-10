# Ex08 CAMU Schedule using Bootstrap
## Date:30.11.2026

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
index.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Student Timetable</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet">

    <style>
        body {
            background-color: #f4f7fc;
            font-family: Arial, sans-serif;
        }

        .navbar {
            background-color: #212529;
        }

        .page-header {
            background: linear-gradient(135deg, #0d6efd, #6610f2);
            color: white;
            padding: 35px 15px;
            border-radius: 12px;
        }

        .section-title {
            color: #0d6efd;
            font-weight: bold;
        }

        .table th {
            white-space: nowrap;
            vertical-align: middle;
        }

        .table td {
            vertical-align: middle;
        }

        .lunch {
            background-color: #ffc107 !important;
            font-weight: bold;
            color: #212529;
        }

        .free-slot {
            background-color: #d1e7dd !important;
        }

        footer {
            background-color: #212529;
            color: white;
            padding: 20px;
            margin-top: 40px;
        }
    </style>
</head>

<body>

<!-- Navigation Bar -->
<nav class="navbar navbar-expand-lg navbar-dark">
    <div class="container">

        <a class="navbar-brand fw-bold" href="#">
            Student Timetable
        </a>

        <button class="navbar-toggler" type="button"
                data-bs-toggle="collapse"
                data-bs-target="#navbarMenu">
            <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="navbarMenu">

            <ul class="navbar-nav ms-auto">
                <li class="nav-item">
                    <a class="nav-link active" href="#home">Home</a>
                </li>

                <li class="nav-item">
                    <a class="nav-link" href="#timetable">Timetable</a>
                </li>

                <li class="nav-item">
                    <a class="nav-link" href="#subjects">Subjects</a>
                </li>
            </ul>

        </div>
    </div>
</nav>

<!-- Main Content -->
<div class="container my-4" id="home">

    <!-- Header Section -->
    <div class="page-header text-center mb-4">

        <img src="logo.png"
             class="img-fluid mb-3"
             alt="College Logo"
             style="max-height:120px;">

        <h2 class="fw-bold">
            WEEKLY TIME TABLE
        </h2>

        <h5>
            STUDENT NAME - Sharath K C (26010717)
        </h5>

        <p class="mb-0">
            Academic Weekly Schedule
        </p>

    </div>

    <!-- Timetable Section -->
    <section id="timetable" class="mb-5">

        <h3 class="section-title text-center mb-3">
            Weekly Timetable
        </h3>

        <div class="card shadow-sm">
            <div class="card-body">

                <div class="table-responsive">

                    <table class="table table-bordered table-striped table-hover text-center align-middle">

                        <thead class="table-primary">
                            <tr>
                                <th>DAY</th>
                                <th>8:00 - 9:30</th>
                                <th>9:45 - 11:15</th>
                                <th>11:30 - 1:00</th>
                                <th>1:15 - 2:45</th>
                                <th>3:00 - 4:30</th>
                            </tr>
                        </thead>

                        <tbody>

                            <tr>
                                <th>MONDAY</th>
                                <td>WEB APPLICATION</td>
                                <td>PYTHON PROGRAMMING</td>
                                <td rowspan="7" class="lunch">
                                    L<br>U<br>N<br>C<br>H
                                </td>
                                <td class="free-slot">FREE SLOT</td>
                                <td class="free-slot">FREE SLOT</td>
                            </tr>

                            <tr>
                                <th>TUESDAY</th>
                                <td>WEB APPLICATION</td>
                                <td>COMPUTER ARCHITECTURE</td>
                                <td>CALCULUS AND MATRIX ALGEBRA</td>
                                <td>PYTHON PROGRAMMING</td>
                            </tr>

                            <tr>
                                <th>WEDNESDAY</th>
                                <td>CALCULUS AND MATRIX ALGEBRA</td>
                                <td class="free-slot">FREE SLOT</td>
                                <td class="free-slot">FREE SLOT</td>
                                <td class="free-slot">FREE SLOT</td>
                            </tr>

                            <tr>
                                <th>THURSDAY</th>
                                <td>COMPUTER ARCHITECTURE</td>
                                <td>JAPANESE N5</td>
                                <td>CYBER LAW AND COMPLIANCE</td>
                                <td class="free-slot">FREE SLOT</td>
                            </tr>

                            <tr>
                                <th>FRIDAY</th>
                                <td>PYTHON PROGRAMMING</td>
                                <td class="free-slot">FREE SLOT</td>
                                <td class="free-slot">FREE SLOT</td>
                                <td class="free-slot">FREE SLOT</td>
                            </tr>

                            <tr>
                                <th>SATURDAY</th>
                                <td>CYBER LAW AND COMPLIANCE</td>
                                <td>CAREER DEVELOPMENT</td>
                                <td>WEB APPLICATION</td>
                                <td>JAPANESE N5</td>
                            </tr>

                            <tr>
                                <th>SUNDAY</th>
                                <td>HOLIDAY</td>
                                <td>HOLIDAY</td>
                                <td>HOLIDAY</td>
                                <td>HOLIDAY</td>
                            </tr>

                        </tbody>

                    </table>

                </div>
            </div>
        </div>
    </section>

    <!-- Subject Details Section -->
    <section id="subjects" class="mb-5">

        <h3 class="section-title text-center mb-3">
            Subject Details
        </h3>

        <div class="card shadow-sm">
            <div class="card-body">

                <div class="table-responsive">

                    <table class="table table-bordered table-hover text-center">

                        <thead class="table-dark">
                            <tr>
                                <th>S.NO</th>
                                <th>SUBJECT CODE</th>
                                <th>SUBJECT NAME</th>
                            </tr>
                        </thead>

                        <tbody>

                            <tr>
                                <th>1</th>
                                <td>19MA201</td>
                                <td>CALCULUS AND MATRIX ALGEBRA</td>
                            </tr>

                            <tr>
                                <th>2</th>
                                <td>19EY708</td>
                                <td>CAREER DEVELOPMENT</td>
                            </tr>

                            <tr>
                                <th>3</th>
                                <td>19AI301</td>
                                <td>PYTHON PROGRAMMING</td>
                            </tr>

                            <tr>
                                <th>4</th>
                                <td>19AI414</td>
                                <td>WEB APPLICATION</td>
                            </tr>

                            <tr>
                                <th>5</th>
                                <td>19CS418</td>
                                <td>CYBER LAW AND COMPLIANCE</td>
                            </tr>

                            <tr>
                                <th>6</th>
                                <td>19CS305</td>
                                <td>COMPUTER ARCHITECTURE</td>
                            </tr>

                            <tr>
                                <th>7</th>
                                <td>19GE624</td>
                                <td>JAPANESE N5</td>
                            </tr>

                        </tbody>

                    </table>

                </div>
            </div>
        </div>
    </section>

</div>

<!-- Footer -->
<footer class="text-center">

    <div class="container">

        <h5>Student Timetable</h5>

        <p class="mb-1">
            Designed using HTML, CSS and Bootstrap 5
        </p>

        <p class="mb-0">
            &copy; 2026 Student Timetable. All Rights Reserved.
        </p>

    </div>

</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js">
</script>

</body>
</html>

```


## OUTPUT:
![alt text](<Screenshot 2026-12-09 225222.png>)
![alt text](<Screenshot 2026-12-09 225240.png>)
## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.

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
<html>
<head>
    <title>CAMU Schedule</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

</head>
<body>
    
    <nav class="navbar navbar-dark bg-primary py-2">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">
                CAMU Schedule
            </a>
        </div>
    </nav>

    <div class="container mt-3">

        <h3 class="text-center text-primary fw-bold">
            My Class Timetable
        </h3>

        <p class="text-center mb-3">
            Department of Computer Science and Engineering
        </p>

    </div>

   
        <!-- Class Timetable -->
        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover table-sm text-center align-middle">

                <thead class="table-primary">
                    <tr>
                        <th>Day</th>
                        <th>8 - 10 AM</th>
                        <th>10 - 12 PM</th>
                        <th>1 - 3 PM</th>
                        <th>3 - 5 PM</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <th>Monday</th>
                        <td>Web Development</td>
                        <td>Python</td>
                        <td>Software Engineering</td>
                        <td>Calculus</td>
                    </tr>

                    <tr>
                        <th>Tuesday</th>
                        <td>Web Development</td>
                        <td>FREE</td>
                        <td>Calculus</td>
                        <td>EDM</td>
                    </tr>

                    <tr>
                        <th>Wednesday</th>
                        <td>Comp.Architecture</td>
                        <td>FREE</td>
                        <td>FREE</td>
                        <td>FREE</td>
                    </tr>

                    <tr>
                        <th>Thursday</th>
                        <td>Python</td>
                        <td>Computer Architecture</td>
                        <td>Software Engineering</td>
                        <td>FREE</td>
                    </tr>

                    <tr>
                        <th>Friday</th>
                        <td>Career Development</td>
                        <td>FREE</td>
                        <td>FREE</td>
                        <td>FREE</td>
                    </tr>

                    <tr>
                        <th>Saturday</th>
                        <td>Python</td>
                        <td>FREE</td>
                        <td>Web Development</td>
                        <td>EDM</td>
                    </tr>
                </tbody>

            </table>
            
        <footer class="bg-primary text-white text-center p-2 mt-2">
            <p class="mb-0">Developed by: Kiran | 26014662</p>
        </footer>

        </div>

</body>
</html>
```

## OUTPUT:
<img width="700" height="500" alt="webex8o" src="https://github.com/user-attachments/assets/1b518443-b3ac-4a58-8a3a-260520eccb22" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.

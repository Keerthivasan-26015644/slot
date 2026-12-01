# Ex03 Time Table
## Date: 01-12-2026
## Ref.No: 26015644

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
<title>Saveetha Slot Timetable</title>

<style>
body {
    font-family: Arial;
    background-color: #f2f5fa;
}
h1 {
    text-align: center;
    color: navy;
}
h2, h3 {
    text-align: center;
}
table {
    margin: auto;
    width: 95%;
    border-collapse: collapse;
    background: white;
}
th, td {
    border: 2px solid black;
    padding: 15px;
    text-align: center;
}
th {
    background-color: #203f85;
    color: white;
}
td {
    cursor: pointer;
}
td:hover {
    background-color: #dceaff;
}
button {
    display: block;
    margin: 20px auto;
    padding: 10px 25px;
    background: navy;
    color: white;
    border: none;
    cursor: pointer;
}
</style>
</head>

<body>

<!-- College Logo -->
<center>
<img src="/static/logo.png" height="100" width="540"
style="object-fit:contain;" alt="College Logo">
</center>

<h1>Saveetha Engineering College</h1>
<h2>Academic Timetable 2026-2027</h2>
<h3>Student: Keerthivasan C</h3>

<table id="timetable">

<tr>
<th>Day / Time</th>
<th>8:00 - 9:30</th>
<th>9:45 - 11:15</th>
<th>11:15 - 1:15</th>
<th>1:15 - 2:45</th>
<th>3:00 - 4:30</th>
</tr>

<tr>
<th>Monday</th>
<td>Python Programming</td>
<td>Basic Electrical</td>
<td rowspan="6" bgcolor="lightgray">LUNCH BREAK</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
</tr>

<tr>
<th>Tuesday</th>
<td>Cyber Law</td>
<td>Web App Development</td>
<td>Web App Development</td>
<td>Engineering Design</td>
</tr>

<tr>
<th>Wednesday</th>
<td>Statistics & Numerical Methods</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
<td>Web App Development</td>
</tr>

<tr>
<th>Thursday</th>
<td>Python Programming</td>
<td>Cyber Law</td>
<td>German A1</td>
<td>FREE SLOT</td>
</tr>

<tr>
<th>Friday</th>
<td>Python Programming</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
<td>FREE SLOT</td>
</tr>

<tr>
<th>Saturday</th>
<td>Statistics & Numerical Methods</td>
<td>Engineering Design</td>
<td>German A1</td>
<td>FREE SLOT</td>
</tr>

</table>

<button onclick="resetTable()">Reset Timetable</button>

<script>

let original = [];

let cells = document.querySelectorAll("#timetable td");

cells.forEach(function(cell, index) {

    original[index] = cell.innerHTML;

    cell.onclick = function() {

        let subject = prompt("Enter Subject Name:", cell.innerText);

        if (subject !== null) {
            cell.innerText = subject;
        }

    };

});

function resetTable() {

    cells.forEach(function(cell, index) {
        cell.innerHTML = original[index];
    });

}

</script>

</body>
</html>
```
## OUTPUT

![alt text](Exp-4.png)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.

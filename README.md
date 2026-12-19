
<!DOCTYPE html>
<html>
<head>
    <title>Student Grade Calculator</title>
</head>
<body>

    <h1>Student Grade Calculator</h1>

    <div id="login">
        <h2>Student Login</h2>
        <input id="name" placeholder="Enter student name">
        <button onclick="login()">Login</button>
    </div>

    <div id="result"></div>

    <script src="script.js"></script>
</body>
</html>

let students = {
    Lucky: {average: 95, grade: "A", gpa: 4.0, result: "Excellent"},
    Sarah: {average: 85, grade: "B", gpa: 3.0, result: "Very Good"},
    Michael: {average: 75, grade: "C", gpa: 2.0, result: "Good"}
};

function login() {
    let name = document.getElementById("name").value.trim();

    let student = students[name];

    if (student) {
        document.getElementById("login").style.display = "none";

        document.getElementById("result").innerHTML =
            "<h2>Welcome " + name + "</h2>" +
            "<h3>Student Results</h3>" +
            "Average: " + student.average + "%<br><br>" +
            "Final Grade: " + student.grade + "<br><br>" +
            "GPA: " + student.gpa + "<br><br>" +
            "Performance: " + student.result;
    } else {
        alert("Student not found!");
    }
}

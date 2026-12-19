<html>
<head>
    <title>Student Grade Calculator</title>
</head>
<body>

    <h1>Student Grade Calculator</h1>

    <div id="loginPage">
        <h2>Student Login</h2>
        <input type="text" id="name" placeholder="Enter student name">
        <button onclick="login()">Login</button>
    </div>
    </body>
    </html>
//LOGIN
function login() {
    let name = document.getElementById("name").value.trim();

    if (name === "") {
        alert("Please enter your name!");
        return;
    }

    document.getElementById("student").textContent = name;
    document.getElementById("loginPage").style.display = "none";
    document.getElementById("dashboard").style.display = "block";

    calculate();
}
// CALCULATE RESULTS
function calculate() {
    let inputs = document.querySelectorAll(".score");
    let scores = [];

    for (let input of inputs) {
        let score = Number(input.value);

        if (input.value.trim() === "" || !Number.isFinite(score) || score < 0 || score > 100) {
            alert("Enter valid scores between 0 and 100!");
            return;
        }

        scores.push(score);
    }

    let total = scores.reduce((sum, score) => sum + score, 0);
    let average = total / scores.length;

    let grade, gpa;

    if (average >= 90) {
        grade = "A";
        gpa = 4.0;
    } else if (average >= 80) {
        grade = "B";
        gpa = 3.0;
    } else if (average >= 70) {
        grade = "C";
        gpa = 2.0;
    } else if (average >= 60) {
        grade = "D";
        gpa = 1.0;
    } else {
        grade = "F";
        gpa = 0.0;
    }

    document.getElementById("average").textContent = average.toFixed(2);
    document.getElementById("grade").textContent = grade;
    document.getElementById("gpa").textContent = gpa.toFixed(1);
}
// LOGOUT
function logout() {
    document.getElementById("dashboard").style.display = "none";
    document.getElementById("loginPage").style.display = "block";
    document.getElementById("name").value = "";
}


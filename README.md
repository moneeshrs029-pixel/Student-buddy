# Student-buddy
My first student productivity app
class="dashboard
<link rel="stylesheet" href="style.css">
<!DOCTYPE html>
<html>
<head>
    <title>Student Buddy</title>
</head>

<body>

    <h1>STUDENT BUDDY</h1>

    <p>Welcome to your study world!</p>

    <h2>My Dashboard</h2>

    <button>Homework</button>
    <button>Timetable</button>
    <button>My Notes</button>

</body>

<!DOCTYPE html>
<html>
<head>
    <title>Student Buddy</title>

    <meta name="viewport"
    content="width=device-width, initial-scale=1">

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <h1>📚 STUDENT BUDDY</h1>

    <p>Welcome to your study world!</p>

    <div class="dashboard">

        <h2>My Dashboard</h2>

        <button>Homework</button>
        <button>Timetable</button>
        <button>My Notes</button>

    </div>

</body>
</html>
class="dashboard"
 .dashboard

function addHomework() {

    let input = document.getElementById("homeworkInput");

    let homework = input.value.trim();

    if (homework === "") {
        alert("Please enter your homework!");
        return;
    }

    let li = document.createElement("li");

    li.textContent = homework;

    li.onclick = function() {
        li.style.textDecoration = "line-through";
    };

    document.getElementById("homeworkList").appendChild(li);

    input.value = "";
}
<!DOCTYPE html>
<html>
<head>
    <title>Student Buddy</title>
    <meta name="viewport"
    content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <h1>📚 STUDENT BUDDY</h1>
    <p>Your daily study companion</p>

    <div class="dashboard">

        <h2>My Homework</h2>

        <input
            type="text"
            id="homeworkInput"
            placeholder="Enter your homework">

        <button onclick="addHomework()">ADD</button>

        <ul id="homeworkList"></ul>

    </div>

    <script src="script.js"></script>

</body>
</html>

// Get saved homework or start with an empty list
let tasks = JSON.parse(
    localStorage.getItem("homework")
) || [];

// Display saved homework
function showTasks() {

    let list = document.getElementById("homeworkList");

    list.innerHTML = "";

    tasks.forEach(function(task, index) {

        let li = document.createElement("li");

        li.textContent = task;

        li.onclick = function() {
            tasks.splice(index, 1);
            saveTasks();
            showTasks();
        };

        list.appendChild(li);
    });
}

// Add new homework
function addHomework() {

    let input = document.getElementById("homeworkInput");

    let homework = input.value.trim();

    if (homework === "") {
        alert("Enter your homework!");
        return;
    }

    tasks.push(homework);

    saveTasks();

    showTasks();

    input.value = "";
}

// Save homework
function saveTasks() {

    localStorage.setItem(
        "homework",
        JSON.stringify(tasks)
    );
}

// Show saved tasks when app opens
showTasks();

input {
    width: 90%;
    padding: 12px;
    margin: 10px 0;
    border-radius: 8px;
    border: 1px solid red;
    background: #303030;
    color: white;
    box-sizing: border-box;
}

ul {
    padding: 0;
    list-style: none;
}

li {
    background: #333333;
    padding: 14px;
    margin: 10px 0;
    border-radius: 8px;
    text-align: left;
    cursor: pointer;
}

/* Main app background */
body {
    background-color: #101010;
    color: white;
    font-family: Arial, sans-serif;
    text-align: center;
    padding: 20px;
}

/* Main heading */
h1 {
    color: #ff3030;
    font-size: 30px;
}

/* Dashboard card */
.dashboard {
    background-color: #202020;
    padding: 20px;
    border-radius: 15px;
    margin-top: 20px;
}

/* Buttons */
button {
    background-color: #e60000;
    color: white;
    border: none;
    padding: 12px 20px;
    margin: 8px;
    border-radius: 8px;
    font-size: 16px;
}



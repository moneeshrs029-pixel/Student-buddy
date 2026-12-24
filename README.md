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




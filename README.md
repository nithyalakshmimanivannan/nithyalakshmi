<!DOCTYPE html>
<html>
<head>
    <title>Activity Tracker</title>

    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #74ebd5, #ACB6E5);
            padding: 20px;
            display: flex;
            justify-content: center;
        }

        .container {
            background: white;
            padding: 25px;
            border-radius: 15px;
            width: 350px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
        }

        h2 {
            text-align: center;
            color: #333;
        }

        #progress {
            text-align: center;
            font-weight: bold;
            margin-bottom: 15px;
            color: #555;
        }

        ul {
            list-style: none;
            padding: 0;
        }

        li {
            background: #f9f9f9;
            margin: 10px 0;
            padding: 12px;
            border-radius: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: transform 0.2s, box-shadow 0.2s;
        }

        li:hover {
            transform: scale(1.02);
            box-shadow: 0 5px 10px rgba(0,0,0,0.1);
        }

        .completed {
            text-decoration: line-through;
            color: gray;
            background: #e0ffe0;
        }

        button {
            padding: 6px 10px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 12px;
            transition: background 0.3s, transform 0.2s;
        }

        button:hover {
            transform: scale(1.05);
        }

        button:not(.done) {
            background: #4CAF50;
            color: white;
        }

        button.done {
            background: #999;
            color: white;
            cursor: default;
        }

    </style>
</head>

<body>

<div class="container">

    <h2>Activity Tracker</h2>

    <p id="progress">0 out of 0 activities completed</p>

    <ul id="activityList"></ul>

</div>

<script>
    let activities = [
        { id: 1, name: "Wake up early", completed: false },
        { id: 2, name: "Exercise", completed: false },
        { id: 3, name: "Study JavaScript", completed: false },
        { id: 4, name: "Complete assignment", completed: false }
    ];

    function renderActivities() {
        const list = document.getElementById("activityList");
        list.innerHTML = "";

        activities.forEach(activity => {
            const li = document.createElement("li");

            li.textContent = activity.name;

            if (activity.completed) {
                li.classList.add("completed");
            }

            const btn = document.createElement("button");
            btn.textContent = activity.completed ? "Done" : "Mark Complete";

            if (activity.completed) {
                btn.classList.add("done");
            }

            btn.onclick = () => toggleStatus(activity.id);

            li.appendChild(btn);
            list.appendChild(li);
        });

        updateProgress();
    }

    function toggleStatus(id) {
        activities = activities.map(activity => {
            if (activity.id === id) {
                return { ...activity, completed: true };
            }
            return activity;
        });

        renderActivities();
    }

    function updateProgress() {
        const completedCount = activities.filter(a => a.completed).length;
        const total = activities.length;

        document.getElementById("progress").textContent =
            `${completedCount} out of ${total} activities completed`;
    }

    renderActivities();
</script>

</body>
</html>

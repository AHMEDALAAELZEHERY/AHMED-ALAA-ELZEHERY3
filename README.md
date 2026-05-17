<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ahmed Dev</title>

    <style>

        *{
            margin:0;
            padding:0;
            box-sizing:border-box;
            font-family:Arial;
        }

        body{
            background:#0f172a;
            color:white;
        }

        header{
            height:100vh;
            background:linear-gradient(135deg,#020024,#090979,#00d4ff);
            display:flex;
            flex-direction:column;
            justify-content:center;
            align-items:center;
            text-align:center;
            padding:20px;
        }

        header h1{
            font-size:70px;
            margin-bottom:15px;
        }

        header p{
            font-size:24px;
            max-width:700px;
            color:#dbeafe;
        }

        .btn{
            margin-top:30px;
            padding:15px 35px;
            border:none;
            border-radius:15px;
            background:white;
            color:black;
            font-size:20px;
            cursor:pointer;
            transition:0.3s;
        }

        .btn:hover{
            background:#38bdf8;
            color:white;
            transform:scale(1.1);
        }

        section{
            padding:80px 20px;
            text-align:center;
        }

        section h2{
            font-size:45px;
            margin-bottom:50px;
        }

        .cards{
            display:flex;
            justify-content:center;
            gap:25px;
            flex-wrap:wrap;
        }

        .card{
            background:#1e293b;
            width:300px;
            padding:30px;
            border-radius:25px;
            transition:0.4s;
            box-shadow:0 0 15px rgba(0,0,0,0.5);
        }

        .card:hover{
            transform:translateY(-12px);
            background:#334155;
        }

        .card h3{
            color:#38bdf8;
            font-size:30px;
            margin-bottom:15px;
        }

        .card p{
            color:#cbd5e1;
            line-height:1.6;
        }

        footer{
            background:#020617;
            padding:25px;
            text-align:center;
            color:#94a3b8;
        }

    </style>

</head>

<body>

<header>

    <h1>🚀 Ahmed Dev</h1>

    <p>
        Web Developer | Future Game Creator | Learning HTML CSS JavaScript Python
    </p>

    <button class="btn" onclick="welcome()">
        Explore
    </button>

</header>

<section>

    <h2>🔥 My Skills</h2>

    <div class="cards">

        <div class="card">
            <h3>HTML</h3>

            <p>
                Building modern and structured web pages professionally.
            </p>
        </div>

        <div class="card">
            <h3>CSS</h3>

            <p>
                Creating responsive and beautiful website designs.
            </p>
        </div>

        <div class="card">
            <h3>JavaScript</h3>

            <p>
                Adding interaction and dynamic features to websites.
            </p>
        </div>

    </div>

</section>

<section>

    <h2>🎯 My Goals</h2>

    <div class="cards">

        <div class="card">
            <h3>Learn</h3>

            <p>
                Improve programming skills and build powerful projects.
            </p>
        </div>

        <div class="card">
            <h3>Create</h3>

            <p>
                Develop websites, apps, and creative games in the future.
            </p>
        </div>

        <div class="card">
            <h3>Grow</h3>

            <p>
                Share projects on GitHub and become a professional developer.
            </p>
        </div>

    </div>

</section>

<footer>

    © 2026 Ahmed Dev | GitHub Portfolio

</footer>

<script>

function welcome(){
    alert("Welcome Ahmed 🔥");
}

</script>

</body>

</html>

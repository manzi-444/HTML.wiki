Welcome to the HTML wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>School Website - Home</title>
    <link rel="stylesheet" href="epsss.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: url("IMG_0809.JPG") no-repeat center/cover;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            text-align: center;
        }

        .navbar {
            width: 100%;
            background: rgba(0, 0, 0, 0.7);
            padding: 15px 0;
            display: flex;
            align-items: center;
            justify-content: space-between;
            position: fixed;
            top: 0;
            padding: 10px 30px;
        }

        .logo {
            height: 70px;
        }

        .nav-links {
            list-style: none;
            display: flex;
        }

        .nav-links li {
            margin: 0 15px;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            font-size: 16px;
        }

        .nav-links a:hover {
            color: orangered;
        }

        .container {
            margin-top: 80px;
            color: yellow;
            font-size: x-large;
        }

        .container button {
            margin-top: 15px;
            padding: 10px 20px;
            font-size: 16px;
            background: orange;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            color: white;
        }

        .container button:hover {
            background: rgb(248, 164, 7);
        }

        .form-container {
            background: rgba(10, 243, 49, 0.8);
            padding: 20px;
            border-radius: 10px;
            width: 350px;
            margin-top: 20px;
            text-align: center;
        }

        .form-container input {
            width: 100%;
            padding: 10px;
            margin: 10px 0;
            border-radius: 5px;
            text-align: center;
            background-color: white;
        }

        .form-container button {
            width: 100%;
            padding: 10px;
            background: orange;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        .form-container button:hover {
            background: rgb(248, 164, 7);
        }

        .form-container .link {
            display: block;
            margin-top: 10px;
            color: orange;
            text-decoration: none;
        }

        .form-container .link:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>
    <nav class="navbar">
        <img src="New Microsoft Publisher Document.jpg" alt="School Logo" class="logo">
        <ul class="nav-links">
            <li><a href="home.html">Home</a></li>
            <li><a href="ADMISSIN FORM.HTML">Adimission form</a></li>
            <li><a href="payments.html">Payment</a></li>
            <li><a href="entertainments and sports.html">Entertainment & Sports</a></li>
            <li><a href="academics.html">Academics</a></li>
            <li><a href="SCHOOL CLUBS.HTML">School clubs</a></li>
            <li><a href="ABOUT US.HTML">About us</a></li>
            <li><a href="SOFTWARE CODING TEAM.HTML">About </a></li>
        </ul>
    </nav>

    <div class="container">
        <h1>WELCOME TO ENTEBBE PARENT'S SECONDARY SCHOOL</h1>
        <p>Providing quality education and exciting extracurricular activities</p>
        <p>This platform provides resources and tools for students and educators to enhance learning experiences.</p>
        <button type="button">Join Us</button>
    </div>

    <div class="form-container">
        <h2>Login</h2>
        <form action="login.php" method="POST">
            <input type="text" name="username" placeholder="Username" required>
            <input type="password" name="password" placeholder="Password" required>
            <button type="submit">Login</button>
            <a href="SIGNIN FORM.HTML" class="link">Don't have an account? Sign up</a>
        </form>
    </div>
</body>
</html>

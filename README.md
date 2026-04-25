TYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Profile Card</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(to right, #ffdfbe, #fdfdfd);
        }

        /* NAVBAR */
        .navbar {
            background: #00e1ff;
            padding: 15px;
            text-align: center;
            position: sticky;
            top: 0;
        }

        .navbar a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
        }

        .navbar a:hover {
            text-decoration: underline;
        }

        /*smooth scrolling */html
{
    scroll-behavior: smooth;
}

        /* PROFILE CARD */
        .card {
            background: white;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 6px 15px rgba(0,0,0,0.1);
            text-align: center;
        }

        #home {
            width: 320px;
            margin: 40px auto;
        }

        .card img {
            width: 110px;
            height: 110px;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid #ff6a00;
            margin-bottom: 15px;
        }

        .card h2 {
            color: #333;
        }

        .card h3 {
            color: #000000;
            margin-bottom: 10px;
        }

        .role {
            color: #ce9166;
            font-weight: bold;
            margin-bottom: 10px;
        }

        .contact {
            margin-bottom: 15px;
        }

        .btn {
            display: inline-block;
            padding: 10px 20px;
            background: #1f0e02;
            color: white;
            text-decoration: none;
            border-radius: 25px;
        }

        .btn:hover {
            background: #333;
        }

        /* WEEK SECTION */
        section {
            margin-top: 30px;
        }

        h1 {
            text-align: center;
            margin-bottom: 15px;
        }

        .day {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            padding: 20px;
        }
    </style>
</head>

<body>

<!-- NAVBAR -->
<nav class="navbar">
    <a href="#home">Home</a>
    <a href="#week1">Week1</a>
    <a href="#week2">Week2</a>
    <a href="#week3">Week3</a>
</nav>

<!-- PROFILE -->
<div class="card" id="home">
    <img src="c:\Users\User\Desktop\PIC\download (2).jpeg">
    <h2>CYUBAHIRO OWEN</h2>
    <h3>L4 NIT Student • Glory Academy</h3>
    <div class="role">WEB DEVELOPER</div>
    <div class="contact">Tel: 0784639393</div>
    <a href="#" class="btn">Contact Me</a>
</div>

<!-- WEEK 1 -->
<section id="week1">
    <h1>Week 1</h1>
    <div class="day">

        <div class="card">
            <h3>Day 1</h3>
            <p>Learned about the company, culture, and tools used by the team.</p>
        </div>

        <div class="card">
            <h3>Day 2</h3>
            <p>OFF.</p>
        </div>

        <div class="card">
            <h3>Day 3</h3>
            <p>traffic light system</p>
        </div>

        <div class="card">
            <h3>Day 4</h3>
            <p>This code builds a smart system that measures distance with an ultrasonic sensor, displays it on an LCD, and automatically turns on an LED and buzzer when an object is within 50 cm.</p>
        </div>

        <div class="card">
            <h3>Day 5</h3>
            <p>Reviewed progr</p>
        </div>

    </div>
</section>

<!-- WEEK 2 -->
<section id="week2">
    <h1>Week 2</h1>
    <div class="day">

        <div class="card">
            <h3>Day 1</h3>
            <p>smart door security system</p>
        </div>

        <div class="card">
            <h3>Day 2</h3>
<img src="c:\Users\User\Downloads\WhatsApp Image 2026-04-15 at 8.35.37 PM.jpeg">

            <p>smart irrigation system with dashboard.</p>
        </div>

        <div class="card">
            <h3>Day 3</h3>
            <img src="c:\Users\Christian\Downloads\WhatsApp Image 2026-04-15 at 8.47.34 AM.jpeg" alt="image" width="100" height="100"   >
            <p>Learned new tools and applied them in practice.</p>
        </div>

        <div class="card">
            <h3>Day 4</h3>
            <p>Collaborated with team members on tasks.</p>
        </div>

        <div class="card">
            <h3>Day 5</h3>
            <p>Completed weekly tasks and reflected on progress.</p>
        </div>

    </div>
</section>

<!-- WEEK 3 -->
<section id="week3">
    <h1>Week 3</h1>
    <div class="day">

        <div class="card">
            <h3>Day 1</h3>
            <p>Started on how to create a simple website using html.</p>
        </div>

        <div class="card">
            <h3>Day 2</h3>
            <p>We continued and went on by creating a profile card</p>
        </div>

        <div class="card">
            <h3>Day 3</h3>
            <p>We worked on how to combine css to html</p>
        </div>

        <div class="card">
            <h3>Day 4</h3>
            <p>Representation</p>
        </div>

        <div class="card">
            <h3>Day 5</h3>
            <p>Completed weekly tasks and reflected on progress.</p>
        </div>

    </div>
</section>
</body>
</html>\

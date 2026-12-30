
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>HAYSS | Welcome</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Georgia, serif;
    background: #f5f0e5;
    color: #314b3b;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
}

.container {
    text-align: center;
    padding: 30px;
    max-width: 600px;
}

.logo {
    font-size: 55px;
    letter-spacing: 12px;
    font-weight: bold;
    margin-bottom: 15px;
}

.line {
    width: 70px;
    height: 2px;
    background: #71866d;
    margin: 25px auto;
}

h2 {
    font-size: 27px;
    margin-bottom: 15px;
}

p {
    font-family: Arial, sans-serif;
    font-size: 14px;
    line-height: 1.8;
    color: #777;
}

button {
    margin-top: 30px;
    padding: 15px 35px;
    background: #314b3b;
    color: white;
    border: none;
    cursor: pointer;
    letter-spacing: 2px;
    transition: 0.3s;
}

button:hover {
    background: #71866d;
}

footer {
    margin-top: 65px;
    font-size: 11px;
    letter-spacing: 3px;
    color: #999;
}
</style>
</head>

<body>

<div class="container">

    <div class="logo">HAYSS</div>

    <div class="line"></div>

    <h2>Welcome to HAYSS</h2>

    <p>
        A little space for something special.
        <br>
        Discover simplicity, elegance,
        and things you'll love.
    </p>

    <button onclick="welcome()">
        EXPLORE NOW
    </button>

    <footer>
        SIMPLE · ELEGANT · TIMELESS
    </footer>

</div>

<script>
function welcome() {
    alert("Welcome to HAYSS! Thank you for visiting us.");
}
</script>

</body>
</html>

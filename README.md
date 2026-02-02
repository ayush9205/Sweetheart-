<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Sweetheart ❤️</title>

<style>
body {
    margin: 0;
    padding: 0;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #ff9a9e, #fad0c4);
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}

.card {
    background: white;
    padding: 25px;
    max-width: 420px;
    border-radius: 20px;
    text-align: center;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
}

h1 {
    color: #e63946;
    margin-bottom: 10px;
}

p {
    color: #444;
    line-height: 1.6;
    font-size: 16px;
}

.heart {
    font-size: 40px;
    animation: beat 1.2s infinite;
}

@keyframes beat {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.2); }
}

button {
    margin-top: 20px;
    padding: 12px 25px;
    font-size: 16px;
    border: none;
    border-radius: 25px;
    background: #e63946;
    color: white;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background: #d62828;
}

#response {
    margin-top: 20px;
    font-size: 18px;
    color: #e63946;
    display: none;
}
</style>
</head>

<body>

<div class="card">
    <div class="heart">❤️</div>
    <h1>My Sweetheart</h1>

    <p>
        Kajal… I’ve always called you <b>Sweetheart</b>,  
        not because it sounds cute,  
        but because that’s exactly what you are to me.
    </p>

    <p>
        I don’t promise perfection,  
        but I promise honesty, care, respect,  
        and a heart that chooses you every single day.
    </p>

    <p>
        With all my feelings,  
        and a heart full of hope…
    </p>

    <h2>Will you be mine, forever? 💍</h2>

    <button onclick="yesClicked()">Yes ❤️</button>

    <div id="response">
        You just made my world complete, Sweetheart 🥹💖
    </div>
</div>

<script>
function yesClicked() {
    document.getElementById("response").style.display = "block";
}
</script>

</body>
</html>

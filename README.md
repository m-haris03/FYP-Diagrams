<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AR Anatomy - Auth System</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: Arial, sans-serif;
}

body{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background: linear-gradient(135deg,#1e3c72,#2a5298);
}

.container{
    background:#fff;
    width:380px;
    padding:40px;
    border-radius:15px;
    box-shadow:0 10px 25px rgba(0,0,0,0.2);
}

h2{
    text-align:center;
    margin-bottom:25px;
    color:#1e3c72;
}

.input-group{
    margin-bottom:18px;
}

.input-group label{
    font-size:14px;
    font-weight:bold;
    display:block;
    margin-bottom:5px;
}

.input-group input{
    width:100%;
    padding:10px;
    border-radius:8px;
    border:1px solid #ccc;
}

button{
    width:100%;
    padding:12px;
    border:none;
    border-radius:8px;
    background:#1e3c72;
    color:white;
    font-size:16px;
    cursor:pointer;
}

button:hover{
    background:#2a5298;
}

.switch{
    text-align:center;
    margin-top:15px;
    font-size:14px;
}

.switch a{
    color:#1e3c72;
    cursor:pointer;
    font-weight:bold;
}

.error{
    color:red;
    font-size:13px;
    margin-top:10px;
    text-align:center;
}

.success{
    color:green;
    font-size:13px;
    margin-top:10px;
    text-align:center;
}

.hidden{
    display:none;
}
</style>
</head>

<body>

<div class="container">

<!-- LOGIN FORM -->
<div id="loginForm">
    <h2>AR Anatomy Login</h2>

    <div class="input-group">
        <label>Email</label>
        <input type="email" id="loginEmail">
    </div>

    <div class="input-group">
        <label>Password</label>
        <input type="password" id="loginPassword">
    </div>

    <button onclick="login()">Login</button>

    <div id="loginMessage"></div>

    <div class="switch">
        Don't have account? 
        <a onclick="showRegister()">Register</a>
    </div>
</div>

<!-- REGISTER FORM -->
<div id="registerForm" class="hidden">
    <h2>Create Account</h2>

    <div class="input-group">
        <label>Full Name</label>
        <input type="text" id="regName">
    </div>

    <div class="input-group">
        <label>Email</label>
        <input type="email" id="regEmail">
    </div>

    <div class="input-group">
        <label>Password</label>
        <input type="password" id="regPassword">
    </div>

    <button onclick="register()">Register</button>

    <div id="registerMessage"></div>

    <div class="switch">
        Already have account? 
        <a onclick="showLogin()">Login</a>
    </div>
</div>

</div>

<script>

function showRegister(){
    document.getElementById("loginForm").classList.add("hidden");
    document.getElementById("registerForm").classList.remove("hidden");
}

function showLogin(){
    document.getElementById("registerForm").classList.add("hidden");
    document.getElementById("loginForm").classList.remove("hidden");
}

function register(){
    let name = document.getElementById("regName").value;
    let email = document.getElementById("regEmail").value;
    let password = document.getElementById("regPassword").value;
    let message = document.getElementById("registerMessage");

    if(name === "" || email === "" || password === ""){
        message.innerHTML = "<div class='error'>All fields required!</div>";
        return;
    }

    if(password.length < 6){
        message.innerHTML = "<div class='error'>Password must be at least 6 characters!</div>";
        return;
    }

    let user = {
        name: name,
        email: email,
        password: password
    };

    localStorage.setItem(email, JSON.stringify(user));

    message.innerHTML = "<div class='success'>Registration Successful! You can login now.</div>";

    setTimeout(() => {
        showLogin();
    }, 1500);
}

function login(){
    let email = document.getElementById("loginEmail").value;
    let password = document.getElementById("loginPassword").value;
    let message = document.getElementById("loginMessage");

    let storedUser = localStorage.getItem(email);

    if(storedUser === null){
        message.innerHTML = "<div class='error'>User not found!</div>";
        return;
    }

    let user = JSON.parse(storedUser);

    if(user.password !== password){
        message.innerHTML = "<div class='error'>Incorrect password!</div>";
        return;
    }

    message.innerHTML = "<div class='success'>Login Successful! Welcome " + user.name + "</div>";
}

</script>

</body>
</html>

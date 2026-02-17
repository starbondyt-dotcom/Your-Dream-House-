<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Your Dream House</title>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: url('https://images.unsplash.com/photo-1568605114967-8130f3a36994') no-repeat center center/cover;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

/* Overlay */
.overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.8);
  display: flex;
  justify-content: center;
  align-items: center;
}

/* Popup Box */
.popup {
  background: #111;
  padding: 25px;
  border-radius: 15px;
  width: 90%;
  max-width: 350px;
  text-align: center;
  color: white;
}

input {
  width: 90%;
  padding: 10px;
  margin: 8px 0;
  border-radius: 5px;
  border: none;
}

button {
  background: #00c853;
  color: white;
  padding: 10px;
  width: 95%;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  margin-top: 10px;
}

button:hover {
  background: #009624;
}

.success {
  color: #00ff95;
  margin-top: 10px;
  font-weight: bold;
}

.hidden {
  display: none;
}
</style>
</head>

<body>

<!-- Step 1: Name + Phone -->
<div class="overlay" id="step1">
  <div class="popup">
    <h2>Enter Details</h2>
    <input type="text" id="name" placeholder="Enter Your Name">
    <input type="number" id="phone" placeholder="Enter Mobile Number">
    <button onclick="goToStep2()">Continue</button>
  </div>
</div>

<!-- Step 2: Payment -->
<div class="overlay hidden" id="step2">
  <div class="popup">
    <h2>Scan & Pay</h2>
    <img src="https://i.ibb.co/mrmx9Dmz/Account-QRCode-State-Bank-of-India-2888-LIGHT-THEME.png" width="200" style="border-radius:10px;">
    <p>Upload Payment Screenshot</p>
    <input type="file" id="screenshot" accept="image/*">
    <button onclick="finishRegistration()">Submit</button>
  </div>
</div>

<!-- Step 3: Success -->
<div class="overlay hidden" id="step3">
  <div class="popup">
    <h2>🎉 Registration Successful</h2>
    <div class="success" id="finalMessage"></div>
  </div>
</div>

<script>
let ticketNumber = localStorage.getItem("ticket") || 0;

function goToStep2() {
  let name = document.getElementById("name").value;
  let phone = document.getElementById("phone").value;

  if(name === "" || phone === "") {
    alert("Please fill all details");
    return;
  }

  document.getElementById("step1").classList.add("hidden");
  document.getElementById("step2").classList.remove("hidden");
}

function finishRegistration() {
  let screenshot = document.getElementById("screenshot").files[0];

  if(!screenshot) {
    alert("Please upload payment screenshot");
    return;
  }

  ticketNumber++;
  localStorage.setItem("ticket", ticketNumber);

  document.getElementById("step2").classList.add("hidden");
  document.getElementById("step3").classList.remove("hidden");

  document.getElementById("finalMessage").innerHTML =
    "Your ticket number is <br><h1>" + ticketNumber + "</h1>" +
    "Please take a screenshot.";
}
</script>

</body>
</html>

# Keep-argenitna-in
We need to keep argentina its not about refs or this winking theories thhy are all lies lets kepp Argentina In
<!DOCTYPE html>
<html>
<head>
<title>Keep Argentina In</title>

<style>
body {
  background: linear-gradient(#75AADB, white);
  text-align: center;
  font-family: Arial;
  padding-top: 50px;
}

h1 {
  color: white;
  font-size: 45px;
}

p {
  font-size: 25px;
}

#counter {
  font-size: 50px;
  font-weight: bold;
  color: #000;
}

button {
  padding: 15px 30px;
  font-size: 22px;
  border: none;
  border-radius: 15px;
  cursor: pointer;
  background: white;
}

button:hover {
  transform: scale(1.1);
}
</style>

</head>

<body>

<h1>🇦🇷 KEEP ARGENTINA IN 🇦🇷</h1>

<p>Fans supporting Argentina:</p>

<div id="counter">0</div>

<button onclick="addSupport()">KEEP ARGENTINA IN</button>

<script>
let supporters = 0;

function addSupport() {
  supporters++;
  document.getElementById("counter").innerHTML = supporters.toLocaleString();
}
</script>

</body>
</html>

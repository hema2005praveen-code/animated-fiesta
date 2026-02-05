<!DOCTYPE html>
<html>
<head>
  <title>Location Tracking</title>
</head>
<body>

<h2>My Location</h2>
<button onclick="getLocation()">Get Location</button>

<p id="output"></p>

<script>
function getLocation() {
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(showPosition, showError);
  } else {
    document.getElementById("output").innerHTML =
      "Geolocation not supported";
  }
}

function showPosition(position) {
  document.getElementById("output").innerHTML =
    "Latitude: " + position.coords.latitude +
    "<br>Longitude: " + position.coords.longitude;
}

function showError(error) {
  document.getElementById("output").innerHTML =
    "Location permission denied";
}
</script>

</body>
</html>

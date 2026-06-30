# Index.html <!DOCTYPE html>
<html>
<head>
  <title>AC Tool</title>
  <style>
    body {
      font-family: Arial;
      text-align: center;
      background: #000;
      color: #fff;
    }
    .box {
      margin-top: 100px;
    }
    input {
      padding: 10px;
      width: 250px;
      border-radius: 5px;
      border: none;
    }
    button {
      padding: 10px 20px;
      background: green;
      color: white;
      border: none;
      border-radius: 5px;
    }
  </style>
</head>

<body>
  <div class="box">
    <h1>AC Website</h1>
    <input type="text" placeholder="Enter something">
    <br><br>
    <button onclick="show()">Submit</button>
    <p id="result"></p>
  </div>

<script>
function show() {
  document.getElementById("result").innerText = "Successfully Done!";
}
</script>

</body>
</html>

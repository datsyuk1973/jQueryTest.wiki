# PixelArt Udacity project

<!DOCTYPE html>
<html>
<head>
    <title>Pixel Art Maker!</title>
    <link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Monoton">
    <link rel="stylesheet" href="styles.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
    <SCRIPT src="designs.js" type="text/javascript">
     //document.write("<p><b>Hello World!<\/b>")
    </SCRIPT>
    <style type="text/css">
        form{height: 200px;}
    </style>
</head>
<body>
    <h1>Lab: Pixel Art Maker</h1>

    <h2>Choose Grid Size</h2>
            <button onclick="makeGrid()">Try it</button>

    <form id="sizePicker">
        Grid Height:
        <input type="number" id="inputHeight" name="height" min="1" value="1">
        Grid Width:
        <input type="number" id="inputWeight" name="width" min="1" value="1">
        <input type="submit" onclick="makeGrid()">
    </form> 

    <h2>Pick A Color</h2>
    <input type="color" id="colorPicker">

    <h2>Design Canvas</h2>
    <table id="pixelCanvas"></table>
        <script src="designs.js">$console.log((document).ready(start()))</script>


</body>
</html>

'
function makeGrid() {

$( "#pixelCanvas" ).find("tr").remove(); // reset table

const rows = $('#inputHeight').val();
const cols = $('#inputWeight').val();

for (var n = 0; n < rows; n++) {
  var tr = $( '<tr/>' );
  for (var m = 0; m < cols; m++) {
    $('<td/>').appendTo(tr);
  }
  tr.appendTo( "#pixelCanvas" );
}
}

// call makeGrid() when form is submitted
$(document).submit("#sizePicker", function() {
  makeGrid();
  return false;
})

// apply selected color to td element
$(document).on( 'click', 'td', function() {
  const selectedColor = $( '#colorPicker' ).val();
  $(this).css('background-color', selectedColor);
})'
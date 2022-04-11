# Checking if updates were made to a site

This is a hack way of checking if updates have been made if the server has been refreshed by displaying the latest time via html. 
Add the following to any of your html pages:

```html
<!DOCTYPE html>
<html>
<head>
</head>
<body>


<p>Current Date and Time is <span id='date-time'></span>.</p>

<script>
var dt = new Date();
document.getElementById('date-time').innerHTML=dt;
</script>

</body>
</html>
```
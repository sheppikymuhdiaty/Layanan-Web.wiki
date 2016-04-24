<?php
	$hostname  = "localhost";
	$username  = "root";
	$password  = "";
	$dbname    = "kopisunda";
	$db = new PDO('mysql:dbname='.$dbname.';host='.$hostname, $username, $password);
?>
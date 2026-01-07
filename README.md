<?php
$name = $_POST['name'];
$email = $_POST['email'];
$course = $_POST['corse'];

$xml = new DOMDocument();
$xml->load('trainees.xml');

$root = $xml->getElementsByTagName('trainees')->item(0);

$trainer = $xml->createElement('trainee');
$trainer->appendChild($xml->createElement('name', $name));
$trainer->appendChild($xml->createElement('email', $email));
$trainer->appendChild($xml->createElement('corse', $course));

$root->appendChild($trainer);
$xml->save('trainees.xml');
?>

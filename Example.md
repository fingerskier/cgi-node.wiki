#Example

Code:
```
<html>
    <body>
<?
    var helloWorld = 'Hello World!'; 
    write(helloWorld + '<br/>'); 
?>
        <?= helloWorld ?>
    <br/>
    <b>I can count to 10: </b>

<?
    for (var index= 0; index <= 10; index++) write(index + ' ');  ?>
    <br/>
 <b>Or even this: </b>
<?  
    for (var index= 0; index <= 10; index++) { ?>

        <?= index ?> 
<? } ?>

    </body>
</html>
```

Results:
```
Hello World!
Hello World! 
I can count to 10: 0 1 2 3 4 5 6 7 8 9 10 
Or even this: 0 1 2 3 4 5 6 7 8 9 10
```
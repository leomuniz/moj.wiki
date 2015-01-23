## Passing variables from controller to view  
Just use $this->variables array before calling $this->renderView();  
    
controller.php

    $this->variables["var1"] = "test";`   
    $this->variables["var2"] = "another test";`  
    $this->variables["intVar"] = 3;   
    $this->renderView();

To use variables inside your view file

view.php

     <p>This is a <?=$var1?></p>  
     <div>This is an <?=$var2?></div>  
     <? 
         $newVar =  $intVar * 2; 
         echo "Your int var * 2 = ".$newVar;
     ?>
     

## Static files
### Javascript Files
1. Insert a file with the same name of the controller 
2. Use commom.js file inside controller's folder
3. Use $this->variables["jsFiles"] to insert specific JS files   

`     $this->variables["jsFiles"] = array("controllerName/file.js","controllerName/file2.js");`

### CSS Files

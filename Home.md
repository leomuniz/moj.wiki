## Opening a view that not matches method's name

* Same controller
        
        $this->renderView("viewName");

* From another Controller

        $this->renderView("viewName","controllerName");


## Passing variables from controller to view  
Just use $this->variables array before calling $this->renderView();  
    
my-controller.php

    public function my_method() {
        $this->variables["var1"] = "test";`   
        $this->variables["var2"] = "another test";`  
        $this->variables["intVar"] = 3;   
        $this->renderView();
    }
To use variables inside your view file

views/my-controller/my-method.php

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
3. Use $this->variables["jsFiles"] inside controller's method to insert specific JS files   

        $this->variables["jsFiles"] = array();  
        array_push($this->variables["jsFiles"],"my-controller/file.js");  
        array_push($this->variables["jsFiles"],"my-controller/file.js");  


### CSS Files

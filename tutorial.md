# A simple tutorial for running yoink

Yoink is a program for carrying out adaptive QM/MM calculations. 


## Drag and Drop  

Want something simple?
 
Simply drop a cml file onto the uploader space, and yoink will partition the system for you. 



Once the file has been processed, drag the result file back to your local computer.



This means you can try out yoink, with almost zero effort.


## Web service

Do you want more programatic control?

A fully functioning version of yoink will be made available to use as a web service.

Please click on [Download Scripts](https://wallerlab.github.io/yoink/scripts/scripts.tar.gz)

To make the script executable: 

``` chmod +x yoink_ws ``` 

then

 ```./yoink_ws input```

where ```input``` is you CML input file.

### Installation:

Do you want something more performant? then try a local installation of yoink. 

```git clone https://github.com/wallerlab/yoink.git```

```cd yoink```

```./gradlew yoink``` 

### Running 
It takes an input (CML format) and processes this to produce an output (CML format).

```./gradlew yoink input ```

where ```input``` is you CML input file.

this will create an output file. 

  ``` output```

It's just that simple.



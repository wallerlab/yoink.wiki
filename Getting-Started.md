If you want to do adaptive QM/MM calculations you need to have a molecular system of interest.

# Input
Currently, the only file format supported in YOINK is [CML](http://www.xml-cml.org/), this is due to our lack of interest in writing many different file parsers. Luckily for the community, [OpenBabel](http://openbabel.org/) efficient file translation services. 

```babel -ipdb input.pdb -ocml input.cml```

Ok, so now you have your input.

# Process
There are a few ways in which you can process cml files with Yoink.

* A drag and drop uploader will be available shortly at:
 
 [yoink.wallerlab.org](http://yoink.wallerlab.org/) 

* The next way to use Yoink is via the command line interacting with our web service.

  [Download Web Service Scripts](http://yoink.wallerlab.org/scripts/scripts.tar.gz) 

* The most efficent way to use Yoink is via a command line on a local installation.

  ``` git clone https://github.com/wallerlab/yoink.git ```

  and then 

  ```cd yoink ```

  finally,

  ``` ./gradlew yoink ```

# Output
 The output is returned to you as a cml file with the results being placed inside the file. 
 
 We decided to keep the inputs with the output for simplicity. An added bonus might be that, as long as you dont modify the file by had, the inputs should always match the outputs.

This is not always the case with other styles of I/O, for example 

``` ./program input > output``` .

Can, and often does, become decoupled over time. 
 
@TODO - one sanity check could be to do a assert style job, where this is checked, the input matches the output. Would be at least a great trick for regression testing.

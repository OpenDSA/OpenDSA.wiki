If you are just getting started with OpenDSA content creation, we've created a SimpleDemo learning module to help you explore the relationship between the textual content, algorithm visualizations, and interactive exercises in an OpenDSA learning module.   To begin your exploration with the SimpleDemo, once you have cloned the OpenDSA repository, **cd** to the OpenDSA directory and issue the following commands:

    $ git checkout master
    $ git submodule init
    $ make pull

This will ensure that you are: 

* Using the master branch of the repository.   This is the branch to start using when you want to view content you've created locally on your own machine.  At a later time you may want to move this content to the OpenDSA content server.   For the time being we defer a discussion of how to do that.
* Correctly initializing the JSAV algorithm visualization library and Khan Academy exercise infracstructure, which are other open source libraries we rely upon

Assuming that you have installed all other necessary software described at http://opendsa.readthedocs.io/en/latest/GettingStarted.html#tools, you are now ready to compile and view the SimpleDemo learning module.   At your command prompt, issue the command:

    $ make simple_demo

Once the book compiles, start the OpenDSA local content server by typing the following at your command prompt:

    $ ./WebServer 

You should see the message:

    Serving HTTP on 0.0.0.0 port 8000

Next direct your browser to http://localhost:8000/Books/simple_demo/html/index.html to view the content of the SimpleDemo book.   

Then start tinkering with the textual content in the **RST/en/SimpleDemo directory**, the slideshows in the **AV/SimpleDemo** directory, and and the interactive exercises in the **Exercises/SimpleDemo** directory to explore how to turn the SimpleDemo into your own creation.   If you add new sections or subsections to your content, you may have to edit the configuration file in **config/simple_demo.json** to reference those new sections.

Have fun!
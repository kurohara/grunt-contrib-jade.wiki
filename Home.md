## Welcome to the grunt-contrib-jade(Kurohara's fork) wiki!

**_This project is now closing, because of my modification became too large, I'm moving the result of this to new project([jade4php](https://github.com/kurohara/jade4php), [grunt-jade-mod](https://github.com/kurohara/grunt-jade-mod), [jade-mod-cli](https://github.com/kurohara/jade-mod-cli)), please refer to there if interested in._**

***

I am new to jade/grunt/nodejs.  
Recently, I tried to use jade-php and grunt-jade-php for my Wordpress template, then I found I can't use 'include' ability of jade language.  
Though looked for the solution, no good result, so I decided to make solution by myself.  

I have made modification to 'grunt-contrib-jade', not to 'grunt-jade-php' because it seems much easy; and I may not make pull request for this modification because I can not believe this is best solution.  
If someone who think this is useful can recognize this should be merged into origin (or not), Please teach me.  

Regards.  

##How to:  

1. install 'jade-php' into your working directory from my github repository.  

        npm install kurohara/jade-php --save-dev  

2. install 'grunt-contrib-jade' into your working directory from my github repository.

        npm install kuroahra/grunt-contrib-jade --save-dev  

3. modify your Gruntfile.js like  
   (add 'modifiers' property to your 'jade' options, not 'jadephp' options)  

        module.exports = function(grunt) {
          ...
          var path = require('path');  

          grunt.initConfig({
            ...  
            ...  
            jade: {  
              compile: {  
                options: {  
                  modifiers: [ 'jade-php' ],  // setting this option make 'jade-php' attached to jade language.
                  client: false,  
                  pretty: true,  
                  basedir: path.join(path.resolve('.'), 'jade/')  
                },  
                files: [ {  
                  expand: true,  
                  cwd: path.join(path.resolve('.'), 'jade/'),  
                  src: ['*.jade'],  
                  dest: path.resolve('.'),  
                  ext: '.php',  
                } ]  
              }  
            }  
          });  
          ...
          grunt.loadNpmTasks('grunt-contrib-jade');
          ...
        }

  in the example above, my working directory is organized like:   

        top  
         |  
         +-Gruntfile.js  
         |  
         +-jade/  
            |  
            +-dummy.jade  
            |  
            +-inc/  
               +-mixins.jade  

      
## Emerged problems
* After I committed the changes above, I found this can't work correctly with newer version of jade(1.9.2).  
In concrete, all attributes written in .jade disappeared !.  
I'm now trying to fix this problem by modifying jade-php module, see https://github.com/kurohara/jade-php.  
Currently, my fork is barely working,,,I think...  

## My sample(Using [my fork of jade-php](https://github.com/kurohara/jade-php))
jade/inc/mixin.jade  

        mixin phtml(attr)
          <html <?php language_attributes(); ?>>
        
        mixin pbody(attr)
          <body <?php body_class(); ?>>
        
        mixin chtml()
          </html>

        mixin cbody()
          </body>

jade/dummy.jade  

        include inc/mixin.jade
        
        doctype html
        +phtml
        +pbody
        - foreach ($this->list as $list):
          li
            != $list
            div(list!=$list)
        - endforeach
        +cbody
        +chtml

above code produces:  

        <!DOCTYPE html><html <?php language_attributes(); ?>><body <?php body_class(); ?>>
        <?php foreach ($this->list as $list): ?>
        <li>
          <?php echo $list; ?>
          <div list="<?php echo $list; ?>"></div>
        </li>  
        <?php endforeach ?></body></html>


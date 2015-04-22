## Welcome to the grunt-contrib-jade(Kurohara's fork) wiki!

I am new to jade/grunt/nodejs.  
Recently, I tried to use jade-php and grunt-jade-php for my Wordpress template, then I found I can't use 'include' ability of jade language.  
Though looked for the solution, no good result, so I decided to make solution by myself.  

I have made modification to 'grunt-contrib-jade', not to 'grunt-jade-php' because it seems much easy; and I may not make pull request for this modification because I can not believe this is best solution.  
If someone who think this is useful can recognize this should be merged into origin (or not), Please teach me.  

Regards.  

##How to:  

1. install 'jade-php' into your working directory.  

        npm install jade-php --save-dev

2. checkout this repository under your 'node_modules' directory.  

        git clone https://github.com/kurohara/grunt-contrib-jade.git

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
* With using https://github.com/kurohara/jade-php, mixin works, include works, relative path works, but using mixins with php scripting seems doesn't work.

        include inc/mixin.jade
        
        doctype html
        +phtml
        +pbody
          - foreach ($this->list as $list):
            li!= $list
              div($list)
          - endforeach
        +cbody
        +chtml

This doesn't work, produces:

        
        <!--/*-->
        <!-- *-->
        <!-- */--><!DOCTYPE html><html <?php language_attributes(); ?>><body <?php body_class(); ?>></body></html>

but the following works:

        html(language='en')
          body
            - foreach ($this->list as $list):
              li!= $list
                div($list)
            - endforeach
            div(pair="test")
              | testtest
            div("test")
              | testtest
            div(_pair=$test)
              | testtest
            div(class=$test)
              | testtest

above source produces:


        <html language="en">
          <body><?php foreach ($this->list as $list): ?>
            <li><?php echo $list; ?>
              <div $list="$list"></div></li><?php endforeach ?>
            <div pair="test">testtest</div>
            <div test="test">testtest</div>
            <div _pair="<?php echo htmlspecialchars($test, ENT_QUOTES, 'UTF-8'); ?>">testtest </div>
            <div class="<?php echo htmlspecialchars($test, ENT_QUOTES, 'UTF-8'); ?>">testtest </div>
          </body>
        </html>

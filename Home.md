## Welcome to the grunt-contrib-jade(Kurohara's fork) wiki!

I am new to jade/grunt/nodejs.  
I tried to use jade-php and grunt-jade-php as Wordpress template, then I found I can't use 'include' ability of jade language.  
Though looked for the solution, no good result, so I decided to make solution by myself.

##How to:  

1. install 'jade-php' into your working directory.  

        npm install jade-php --save-dev

2. checkout this repository under your 'node_modules' directory.  

        git clone https://github.com/kurohara/grunt-contrib-jade.git

3. modify your Gruntfile.js like  
   (add 'languageaddon' property to your 'jade' options, not 'jadephp' options)  

<pre>
      var path = require('path');  
      ...  
      ...  
      jade: {  
        compile: {  
          options: {  
            languageaddon: [ 'jade-php' ],  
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
</pre>

  in the example above, my workind directory is organized like:   
<pre>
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
</pre>

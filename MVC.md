For your development work, it's very important to know where your Vagrant installation from Week 1 is located. The directory should contain at least these two files:  
- Vagrantfile #file  
- boostrap.sh #file  
- myproject #directory  

In Week 1, I suggested using a PHP Framework. I will be using the [Slim Framework](http://www.slimframework.com/). I have some example code that sets up the MVC structure for you. You can download my [week2.tgz](https://drive.google.com/open?id=0B4cMDMV646U0NS12SkVnUldIbmc) for the [Slimvc](https://github.com/zacao/slimvc) example. Extract the file into the same directory as the _Vagrantfile_ mentioned above.

To get the code to work, you'll have to configure some things on your Linux box. So, you'll need to do _vagrant ssh_ for this. Basically, you will just need to make a new Apache configuration file.

## Apache Configuration ##
cd /etc/apache2/sites-available  
sudo cp 000-default.conf 020-week2.conf  
cd ../sites-enabled  
sudo rm 000-default.conf  
sudo ln -s /etc/apache2/sites-available/020-week2.conf 020-week2.conf  
sudo vi 020-week2.conf

Your file should look like this:  
`<VirtualHost *:80>`  
    `  DocumentRoot "/var/www/html/week2/public/sample"`  
    `  <Directory "/var/www/html/week2/public/sample">`  
        `  AllowOverride All`  
        `  Require all granted`  
    `  </Directory>`  
`</VirtualHost>`   

sudo apachectl graceful

go to [http://192.168.33.22](http://192.168.33.22), and you should get a page that says:  
    It works!  
    Mike put this here  

    Have fun with Slim framework in MVC way!

## Database Setup ##
mysqladmin -uroot -p create sample  
mysql -uroot -p sample < /var/www/html/week2/apps/sample/sql/sample.sql

## Test ##
[http://192.168.33.22/v1/programmers](http://192.168.33.22/v1/programmers)  
[http://192.168.33.22/v1/programmers/0000000004](http://192.168.33.22/v1/programmers/0000000004)  
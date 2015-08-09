Welcome to the BAMP wiki!

# Deploying sites to Tomcat

1 add the item in config file 
```
sudo nano  /opt/tomcat/conf/server.xml
```
2 inside the Engine element, add the following

```
<Host name="mysite.dev"  appBase="mysite/"
            unpackWARs="true" autoDeploy="true"></Host>
```

replace the mysite.dev with the actual hostname you want. Then replace mysite with the folder name of the application.

3 create the application folder

```
mkdir /opt/tomcat/mysite
```

4 Deploy your application

```
cp /vagrant/sites/mysite/target/your_site.war  /opt/tomcat/mysite/ROOT.war
```

5 restart Tomcat

```
sudo /opt/tomcat/bin/shutdown.sh
sudo /opt/tomcat/bin/startup.sh
```
6 add domain to your hosts file

```
192.168.33.60 mysite.dev
```
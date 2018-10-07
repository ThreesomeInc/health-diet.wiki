# Install list

## Basic yum install
* MySQL 5.7 
* Java 1.8.0_171
* Nginx 1.14.0 : check and copy the config under folder /etc/nginx/conf.d/* after installation
* Docker 18.06.0-ce
* Docker Registry: docker run -d -p 127.0.0.1:5000:5000 --restart=always --name registry registry:latest


## Package deploy
### health-diet
* Jar is deployed in /opt/HealthDiet/, it could be started up with jar by calling start_health_diet.sh and stopped by stop_health_diet.sh
* Log path /data/weblog/health_diet, could change in logback config
* The start up script would automatically create equivalent docker instance to balance the server load

### Static Images
Current path: /data/health/images/
Current repo: https://github.com/ThreesomeInc/static-data
* Could git clone the static-data project anywhere and then create softlink from above path.
* If change path, nginx config should be updated and reloaded as well
* Remark: not suggest to deploy different set of static for different env. As Wechat MiniApp does not support env specify param, if static change URL, config such as global data need to be change. And you could feel free to create as deep as you like sub-folders under the images folder to make them separate clearly, and then add the corresponding prefix to the uri which is absolutely ok, i.e., if your photo is under /data/health/images/foodType/1.jpg, the the uri would be /images/foodType/1.jpg, so is the recipe/food photos which accordingly lies under /data/health/images/recipe and /data/health/images/food with the format of &lt;recipeId&gt;.jpg/&lt;foodId&gt;.jpg 

### Deployment service
* Current location: /data/health_deploy
* When Jar deploy path change, the config should also update in config.yaml, in which one instance is mapping to only but one Jitpack repo
* Just call start.sh to bring it up, then follow [CD base on Jitpack](https://github.com/ThreesomeInc/health-diet/wiki/CI-and-CD-for-health-diet) to deploy the JAR

## Other odds
Buy/apply for your domain certificate or renew the free let's encrypt cert once it comes to expire according to the [official](https://letsencrypt.org/getting-started/) or [third party site](https://blog.csdn.net/shasharoman/article/details/80915222) guideline, you can check it out in the nginx configuration for their current locations
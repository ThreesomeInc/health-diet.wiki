# Install list

## Basic yum install
* MySQL 5.7 
* Jave1.8.0_171
* Nginx 1.10.3 : Then copy the config after install: /etc/nginx/conf.d/default.conf
* Docker 18.06.0-ce
* Docker Registry: docker run -d -p 127.0.0.1:5000:5000 --restart=always --name registry registry:latest


## Package deploy
### health-diet
* Jar is deployed in /opt/HealthDiet/, it could be start up with jar by calling start_health_diet.sh
* Log path /data/weblog/health_diet, could change in logback config
* If with docker (as no private place to keep docker image, so not generate separately)
```
sudo docker run -d -p 127.0.0.1:8082:8080 -v /opt/HealthDiet/:/opt/HealthDiet/ mlaccetti/docker-oracle-java8-ubuntu-16.04:latest /bin/bash -c '/opt/HealthDiet/start_health_diet.sh --server.addr=0.0.0.0;while true; do sleep 2; df -h; done'
```

### Static Images
Current path: /data/health/images/
* Could git clone the static-data project anywhere and then create softlink from above path.
* If change path, nginx config should be update as well
* Remark: not suggest to deploy different set of static for different env. As Wechat MiniApp does not support env specify param, if static change URL, config such as global data need to be change.

### Deployment service
* Current deploy path: /data/health_deploy
* When Jar deploy path change, the config should also update in config.yaml
* Just call start.sh to bring it up, then follow [CD base on Jitpack](https://github.com/ThreesomeInc/health-diet/wiki/CI-and-CD-for-health-diet) to deploy the JAR

